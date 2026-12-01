# 09. 纯 SystemVerilog 100G/400G RoCEv2 硬件实现（`100G-verilog-RoCEv2-lite`）

> **参考源码仓库**：[`Gabriele-bot/100G-verilog-RoCEv2-lite`](https://github.com/Gabriele-bot/100G-verilog-RoCEv2-lite)  
> **上游仓库**：`https://github.com/Gabriele-bot/100G-verilog-RoCEv2-lite`（CERN 团队研发）  
> **核心价值**：与 Corundum **同属 `verilog-ethernet` / Alex Forencich AXI-Stream 接口风格**的纯 SystemVerilog 实现！已在 VCU118（100G）、Versal VPK180 / VHK158（400G）实板验证，可直接与商用 **Mellanox/NVIDIA `mlx5` ConnectX** 网卡互通，并包含极难得的**硬件 ICRC 掩码电路、纯 RTL DCQCN 拥塞控制电路、URAM/HBM 重传缓存与 UDP 硬件建链管理器（CM）**。

---

## 1. 架构定位与模块全景

与 `fpga-network-stack`（HLS 全双工通用 RNIC）不同，本仓库面向高能物理/高速数据采集场景（单向高吞吐流式写入主机或 GPU 显存，即 GPUDirect RDMA），因此设计为 **TX-Only + RX 控制面闭环**的精简高效架构：
- **TX 路径**：支持 `RC_RDMA_WRITE`（含/不含 Immediate）与 `RC_SEND`（含/不含 Immediate），支持最多 16 个活跃 QP（可横向扩展多路 `N_ROCE_TX_ENGINES` 以跑满 400G）。
- **RX 路径**：专门解析对端商用 RNIC 返回的 **ACK / NAK（含 RNR NAK）** 与交换机/对端发回的 **CNP（Congestion Notification Packet，OpCode `0x81`）**，闭环驱动本地重传与 DCQCN 限速。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    subgraph CTRL["控制面"]
        CM["udp_RoCE_connection_manager<br/>UDP 端口 0x4321 硬件建链 FSM"]
        QPS["RoCE_qp_state_module<br/>256-bit QP Context 表<br/>RESET→INIT→RTS"]
    end

    subgraph TX["发送数据面 (rtl/tx_engine/)"]
        FR["axis_packet_framer / RoCE_tx_queue<br/>按 PMTU (256B~4KB) 切片"]
        HP["RoCE_tx_header_producer<br/>生成 BTH + RETH + ImmDt<br/>维护 PSN / ACKReq"]
        RTR["RoCE_retransmission_module<br/>AXI4 URAM/HBM 重传缓存<br/>+ 超时/NAK/RNR 重传"]
        UDP_TX["RoCE_udp_tx + verilog-ethernet<br/>封装 UDP(4791) / IPv4 / Eth"]
        ICRC["eth_icrc_insert<br/>掩码 + 并行 CRC-32 插入"]
    end

    subgraph RX["接收反馈面 (rtl/rx_engine/ & utils/)"]
        UDP_RX["RoCE_udp_rx / RoCE_udp_rx_ack_cnp<br/>解析 BTH + AETH + CNP + ICRC"]
        DCQCN["RoCE_dcqcn<br/>10-bit 定点拥塞控制<br/>输出 rate_lim (0~1024)"]
    end

    CM <--> QPS
    QPS -->|QP Context| HP
    FR --> HP --> RTR --> UDP_TX --> ICRC
    UDP_RX -->|AETH Syndrome / PSN| RTR
    UDP_RX -->|ACKed PSN| QPS
    UDP_RX -->|rx_cnp| DCQCN -->|throttle_qp| RTR
```

---

## 2. 纯 Verilog IPv4 RoCEv2 ICRC 掩码与插入流水线（`rtl/icrc_insert/`）

如果你要在 Corundum 上手写一个能被 Mellanox 网卡识别的 RoCEv2 硬件发送模块，最容易踩坑的地方就是 **IPv4 RoCEv2 的 ICRC 位序和掩码**。本仓库的 `axis_mask_fields_icrc.v` 和 `axis_RoCE_icrc_insert.v` 给出了经过真实商用网卡验证的精确实现。

### 2.1 IPv4 + UDP + BTH 精确掩码常量（`axis_mask_fields_icrc.v:41-48`）

```verilog
localparam [511:0] MASK_FIELDS = {
    {248{1'b0}},
    264'hff_00000000_ffff_000000000000_0000000000000000_ffff_00_ff_000000000000_ff_00
};
```

按小端 AXI-Stream 字节偏移（Byte 0 在最低位 `[7:0]`）逐字节拆解这 **33 字节（264 bit）**：

| 字节偏移 | 所属协议字段 | 掩码值 | 原因（IBTA RoCEv2 规范） |
| :---: | :--- | :---: | :--- |
| Byte 0 | IPv4 Version + IHL | `0x00` | 不变字段，原样参与 ICRC |
| **Byte 1** | **IPv4 DSCP + ECN (ToS)** | **`0xFF`** | 路由器可能修改 ECN 拥塞标记，必须掩为全 1 |
| Byte 2~7 | IPv4 Total Length / ID / Flags / FragOff | `0x00` | 不变字段 |
| **Byte 8** | **IPv4 TTL** | **`0xFF`** | 每一跳路由器减 1，必须掩为全 1 |
| Byte 9 | IPv4 Protocol (`0x11` UDP) | `0x00` | 不变字段 |
| **Byte 10~11** | **IPv4 Header Checksum** | **`0xFFFF`** | 随 TTL/ECN 改变，必须掩为全 1 |
| Byte 12~19 | IPv4 Src IP (4B) + Dst IP (4B) | `0x00` | 不变字段 |
| Byte 20~25 | UDP Src Port + Dst Port (4791) + Len | `0x00` | 不变字段 |
| **Byte 26~27** | **UDP Checksum** | **`0xFFFF`** | RoCEv2 中 UDP 校验和为 0 或可变，必须掩为全 1 |
| Byte 28~31 | BTH OpCode + Flags + P_Key | `0x00` | 不变字段 |
| **Byte 32** | **BTH Resv8a（含 FECN/BECN）** | **`0xFF`** | 传输中可变/保留字段，必须掩为全 1 |

### 2.2 零气泡双路延迟对齐与尾部插入（`axis_RoCE_icrc_insert.v`）

1. **双路并行**：`axis_mask_fields_icrc` 同时输出 `m_axis_masked_tdata`（送入 `CRC_COMP_LATENCY` 拍的并行 CRC-32 流水线 `crc_byteEn.sv`）和 `m_axis_not_masked_tdata`（原始报文进入与 CRC 延迟严格等长的移位寄存器 `s_axis_tdata_shreg[0..CRC_COMP_LATENCY-1]` + `masked_axis_fifo`）。
2. **以太网头同步**：`eth_icrc_insert.sv` 用一条深度为 `CRC_COMP_LATENCY + 1` 的 `eth_hdr_fifo` 同步延迟 14 字节以太网头（Dest MAC / Src MAC / EtherType），确保包头与插入 ICRC 后的 Payload 精确对齐。
3. **尾部无缝拼接（含满拍溢出处理）**：
   - 若末拍 `tkeep` 还有 $\ge 4$ 字节空余，直接通过组合多路器将算出的 32-bit ICRC 拼接进末拍空闲字节通道，**不增加任何拍数**；
   - 若末拍全满（`icrc_s_tkeep == {DATA_WIDTH/32{4'hF}}`），状态机跳入 `STATE_ICRC`，在下一拍单独输出 4 字节 ICRC（`tkeep = 4'hF`, `tlast = 1`）。
4. **旁路控制**：通过 `s_eth_payload_axis_tuser[1]` 标识该帧是否为 RoCEv2 帧；普通 ARP/UDP/CM 帧自动透明旁路，不插入 ICRC。

---

## 3. 纯 RTL 硬件 DCQCN 拥塞控制电路（`rtl/utils/RoCE_dcqcn.sv`）

在绝大多数教科书或论文里，DCQCN 只是一堆浮点公式；而 `RoCE_dcqcn.sv` 仅用不到 200 行 Verilog 就给出了**可直接上板 400G 跑线速的 10-bit 定点数（Q0.10，满速 `RATE_MAX = 11'h400 = 1024`）硬件电路**！

### 3.1 公式到定点数 RTL 的精确映射

| 算法步骤 | DCQCN 原始数学公式 | `RoCE_dcqcn.sv` 定点 RTL 实现（$1.0 \equiv 1024$） |
| :--- | :--- | :--- |
| **① 收到 CNP 更新 $\alpha$** | $\alpha \leftarrow (1 - g)\alpha + g$ | `alpha_pre_add_next = 11'h400 - par_alpha_g;`<br/>`alpha_mult_next = alpha_pre_add_reg * alpha_reg;`<br/>`alpha_next = alpha_mult_reg[20:10] + par_alpha_g;` |
| **② 无 CNP 周期衰减 $\alpha$** | $\alpha \leftarrow (1 - g)\alpha$ | 当 `update_alpha_crt_reg >= par_alpha_update_time`：<br/>`alpha_next = max(par_alpha_min, alpha_mult_reg[20:10])` |
| **③ 收到 CNP 降速** | $R_T \leftarrow R_C$<br/>$R_C \leftarrow R_C (1 - \alpha/2)$ | 利用 **5 拍移位管线 `rx_cnp_pipes[4]`** 等新 $\alpha$ 算完后触发：<br/>`rc_pre_add_next = 11'h400 - (alpha_del >> 1);`<br/>`rc_mult_next = rc_reg * rc_pre_add_reg;`<br/>`rc_next = max(par_rate_min, rc_mult_reg[20:10]);`<br/>`rt_next = rc_reg;` |
| **④ 定时提速（3 阶段）** | **Fast Recovery**：$R_C \leftarrow (R_C + R_T)/2$，$R_T$ 不变<br/>**Active Increase (AI)**：$R_T \leftarrow R_T + R_{AI}$<br/>**Hyper-Active (HAI)**：$R_T \leftarrow R_T + R_{HAI}$ | 通过 `incr_timer_reg` 与 `par_rate_ai_time` / `par_rate_hai_time` 比较自动切换阶段；<br/>`rc_next = (rc_reg + rt_reg) >> 1;`（移位即除以 2，零除法器！） |

> **关键硬件细节**：注意 `rx_cnp_pipes[0]` 触发 $\alpha$ 更新，而 `rx_cnp_pipes[4]` 才触发 $R_C$ 降速！这 4 拍的流水级差恰好跨越了 `alpha_pre_add → alpha_mult → alpha_reg → alpha_del → rc_pre_add → rc_mult` 的 DSP 乘法器流水延迟，避免使用过期的旧 $\alpha$ 计算降速，同时保证关键路径能轻松收敛到 300+ MHz！

---

## 4. QP 上下文表、RNR 定时器与 AXI4 重传缓存

### 4.1 256-bit QP 上下文表与状态机（`rtl/qp_state/RoCE_qp_state_module.sv`）

每个 QP 占用固定 **32 字节（256 bit）** 的 LUTRAM 上下文条目：
```text
[  7:  0] QP State (3b: RESET=0, INIT=1, RTR=2, RTS=3, SQ_DRAIN=4, SQ_ERROR=5, ERROR=6) + Reserved
[ 39:  8] Remote IPv4 Address (32b)
[ 63: 40] Remote QPN (24b)
[ 87: 64] Local QPN (24b)
[111: 88] Remote PSN (24b)
[135:112] Local PSN (24b)
[199:136] Remote Virtual Address (64b)
[231:200] Remote R_Key (32b)
[239:232] Last AETH Syndrome (8b)
[255:240] Reserved
```
状态机包含 `STATE_OPEN_QP`、`STATE_MODIFY_QP_RTS`、`STATE_UPDATE_CONTEXT`、`STATE_READ_CONTEXT`、`STATE_CLOSE_QP`、`STATE_ERROR_QP` 等状态，并独立维护 `qp_rem_acked_psn_mem` 供重传与监控查询。

### 4.2 InfiniBand 规范 32 档 RNR NAK 定时器查表（`rtl/header_files/RoCE_parameters.sv`）

当对端接收方 RQ 暂时无 WQE 时，会回传 **RNR NAK（Receiver Not Ready NAK）**，其 AETH Syndrome 低 5 位编码了 `0~31` 共 32 档等待时间。`RoCE_parameters.sv` 直接把 IBTA Spec Vol 1 Release 1.4 p.354 的完整时间表综合成常量查找表（`655.36 ms, 0.01 ms, 0.02 ms ... 491.52 ms`），并在编译期用 `time2clk(time_values_ms[i], clock_period_ns)` 自动换算为时钟周期数！

### 4.3 URAM / HBM AXI4 重传缓存与 PFC 联动（`rtl/tx_engine/retransmission_module/`）

与 `fpga-network-stack` “重传时回主机内存重读”不同，本仓库面向上游流式数据采集（发完数据上游就不保留了），因此采用 **AXI4 Master 外接 URAM 或 HBM 作为本地重传缓存（Replay Buffer）**：
- `RoCE_rtr_write_module.sv`：将每个发出的 RoCEv2 包头元数据与 Payload 旁路写入 URAM/HBM 环形槽位；
- `RoCE_rtr_read_module.sv`：收到 ACK 时推进尾指针释放槽位；收到 NAK / RNR NAK / 超时时，拉高 `stall_qp` 暂停新包发送，从 URAM/HBM 按 PSN 读出历史包重发；
- **重要细节 — `flow_ctrl_pause` 输入口**：当以太网 L2 PFC（802.1Qbb Pause 帧）暂停了本端发包时，**自动冻结重传超时计数器**！防止因正常的 PFC 反压阻塞误判为丢包而引发灾难性的虚假重传雪崩。

### 4.4 硬件 UDP Connection Manager（`rtl/connection_manager/`）

因为 FPGA 端没有跑 Linux `librdmacm`，本仓库在 RTL 中内置了监听 UDP 端口 `0x4321` 的轻量级硬件连接管理器（`udp_RoCE_connection_manager_rx/tx.sv`），定义了 64 字节（512 bit）大端建链报文，一次性完成：
1. 分配空闲 `loc_qpn` 并交换 `loc_psn` / `rem_qpn` / `rem_psn` / `r_key` / `base_addr` / `ip_addr`；
2. 驱动 `RoCE_qp_state_module` 完成 `RESET → INIT → RTS` 状态迁移；
3. 接收主机侧 `feroce-cli` 控制命令触发测试流或干净关闭 QP（`REQ_CLOSE_QP`）。

---

## 5. 如何将这套 SV RoCEv2 引擎挂载到 Corundum？

由于 `100G-verilog-RoCEv2-lite` 严格沿用 `verilog-ethernet` 的 AXI-Stream 协议接口（`s_eth_hdr_*` / `s_eth_payload_axis_*`、`s_udp_hdr_*`），它与 Corundum `mqnic_app_block`（第 05 篇）具有**天然的接口兼容性**：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    COR_DMA["Corundum mqnic_core<br/>BAR2 控制面 + APP_DMA + DDR/HBM"] --> APP["mqnic_app_block"]
    subgraph APP["mqnic_app_block 内集成 RoCEv2-lite"]
        CTRL["BAR2 AXI-Lite → QP State / DCQCN 配置"]
        ROCE["RoCE_stack_wrapper<br/>(TX Header + URAM/HBM Retrans + DCQCN + RX ACK/CNP)"]
        ICRC["eth_icrc_insert"]
    end
    APP <-->|s/m_axis_sync_tx/rx (250MHz, 512b)| PORT["Corundum mqnic_port<br/>+ 原生 IEEE 802.1Qbb PFC!"]
```

- **发包分流**：在 `mqnic_app_block` 的 `sync` 钩子处，将 `RoCE_stack_wrapper` 产生的 RoCEv2 帧与 Corundum 原生以太网核的普通流量经 `axis_arb_mux` 合并送往 `mqnic_port`；
- **收包分流**：在 `s_axis_sync_rx` 侧按 `UDP Dst Port == 4791` 识别 RoCEv2 的 ACK/NAK/CNP 帧截获进 `RoCE_udp_rx_ack_cnp`，其余 ARP/ICMP/TCP 流量原样放行给 Corundum 原生 Linux 协议栈；
- **无损闭环**：直接把 Corundum `mqnic_l2_egress` 的 PFC Pause 状态信号接到 `RoCE_retransmission_module.flow_ctrl_pause`，即可一站式打通 **PFC（L2）+ DCQCN（L4）+ Go-Back-N（L4）** 三层可靠性防线！

---

## 6. 核心源码导读索引

| 源码文件（`100G-verilog-RoCEv2-lite/rtl/` 下） | 核心内容 |
| :--- | :--- |
| `RoCE_stack_wrapper.sv` | RoCEv2 协议栈顶层封装（多 TX Engine + 多 QP + CM + RX ACK/CNP） |
| `header_files/RoCE_parameters.sv` | BTH/RETH/AETH/ImmDt 打包结构体、OpCode、32 档 IB RNR Timer 查表 |
| `icrc_insert/axis_mask_fields_icrc.v` | IPv4+UDP+BTH 264-bit 精确 ICRC 掩码电路 |
| `icrc_insert/axis_RoCE_icrc_insert.v` & `eth_icrc_insert.sv` | 双路延迟对齐、并行字节使能 CRC-32 计算与末拍插入状态机 |
| `utils/RoCE_dcqcn.sv` | 10-bit 定点数硬件 DCQCN（$\alpha$ 更新、5 拍管线对齐、降速与 FR/AI/HAI 提速） |
| `qp_state/RoCE_qp_state_module.sv` | 256-bit QP 上下文表与状态迁移 FSM |
| `tx_engine/RoCE_tx_header_producer.sv` | FIRST / MIDDLE / LAST / ONLY 报文头与 PSN 生成状态机 |
| `tx_engine/retransmission_module/RoCE_retransmission_module.sv` | 基于 AXI4 URAM/HBM 的重传模块（含 PFC 暂停联动与 DCQCN 限速接口） |
| `rx_engine/RoCE_udp_rx_ack_cnp.sv` | 硬件 ACK / NAK / CNP 解析与 ICRC 校验模块 |
| `connection_manager/udp_RoCE_connection_manager_rx.sv` | 64 字节 UDP 硬件建链报文解析器 |
