# 08. 全双工 100G RoCEv2 协议栈源码精讲（ETH Zurich `fpga-network-stack`）

> **参考源码仓库**：[`fpgasystems/fpga-network-stack`](https://github.com/fpgasystems/fpga-network-stack)  
> **上游仓库**：`https://github.com/fpgasystems/fpga-network-stack`（ETH Zurich Systems Group）  
> **核心价值**：工业界与学术界最经典的**全双工 100G RoCEv2 硬件协议栈**（可与 NVIDIA/Mellanox ConnectX 商用 RNIC 直接互通），代码注释直接对应 InfiniBand Architecture Specification 页码，是理解 RoCEv2 状态机、PSN 校验、ICRC 掩码与 Go-Back-N 重传的最佳教材。

---

## 1. 顶层协议栈分层与数据流

在 `hls/rocev2/rocev2.cpp` 中，整个 RoCEv2 协议栈按标准网络层次拆为 4 个全流水（`#pragma HLS DATAFLOW`、`II=1`）硬件级联模块，默认位宽 `WIDTH = 512 bit`（322 MHz 下轻松跑满 100 Gbps，支持 64/128/256/512 bit 参数化）：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    subgraph NET["网络侧 (MAC / IP 帧)"]
        RX["s_axis_rx_data"]
        TX["m_axis_tx_data"]
    end

    subgraph L_CRC["1. ICRC 引擎 (hls/crc/crc.cpp)"]
        ECRC["RX: extract_icrc<br/>mask_header_fields<br/>compute_crc32 / drop_invalid_crc"]
        ACRC["TX: mask_header_fields<br/>compute_crc32<br/>append_icrc"]
    end

    subgraph L_IPUDP["2. IP & UDP 层"]
        IP["ipv4 / ipv6"]
        UDP["udp (固定端口 4791 / 0x12B7)"]
    end

    subgraph L_IB["3. IB 传输层 (hls/ib_transport_protocol/)"]
        IB["ib_transport_protocol<br/>BTH / RETH / AETH / ImmDt<br/>State / MSN / Conn / Retrans / Timer"]
    end

    subgraph HOST["主机/用户侧接口"]
        SQ["s_axis_sq_meta (txMeta WQE)"]
        ACKM["m_axis_rx_ack_meta (完成通知)"]
        MEM["m_axis_mem_write/read_cmd<br/>m_axis_mem_write_data / s_axis_mem_read_data"]
        QPI["s_axis_qp_interface / s_axis_qp_conn_interface"]
    end

    RX --> ECRC --> IP --> UDP --> IB
    IB --> UDP --> IP --> ACRC --> TX
    SQ --> IB
    QPI --> IB
    IB --> ACKM
    IB <--> MEM
```

### 1.1 关键接口数据结构（`ib_transport_protocol.hpp`）

- **`qpContext`**（171 bit，通过 `s_axis_qp_interface` 下发）：配置 QP 状态（`RESET/INIT/READY_RECV/READY_SEND/SQ_ERROR/ERROR`）、`qp_num (24b)`、`remote_psn (24b)`、`local_psn (24b)`、`virtual_address (48b)`、`r_key (32b)`。
- **`ifConnReq`**（通过 `s_axis_qp_conn_interface` 下发）：配置本端 `qpn (16b)` 到对端 `remote_qpn (24b)`、`remote_ip_address (128b)`、`remote_udp_port (16b)` 的连接映射。
- **`txMeta`**（发送请求 WQE 描述）：包含 `op_code`（支持 `RC_SEND_*`、`RC_RDMA_WRITE_*`、`RC_RDMA_READ_REQUEST` 等 18 种 RC 操作码）、`qpn (10b)`、`host (1b)` 及 `params (192b)`（封装 `laddr[63:0]`、`raddr[127:64]`、`length[159:128]`）。
- **`memCmd`**（对接 DMA/内存子系统）：包含 `addr (48b)`、`len (28b)`、`ctl`、`strm`、`sync`、`host`、`tdst`、`pid/vfid`（多租户/多进程隔离，支持 ETHZ Coyote 等平台）。

---

## 2. 硬件 ICRC 计算与掩码机制（`hls/crc/crc.cpp`）

RoCEv2 区别于普通 UDP 的第一道硬门槛就是 **ICRC（Invariant CRC，端到端不变校验和）**。因为报文穿越 L3 路由器时，IP TTL、DSCP/ECN、IP Header Checksum 等字段会变化，所以 RoCEv2 规范规定：**计算 ICRC 前必须把这些“可变字段”统一按位或 `1`（掩码为全 `1`），且在包头前隐含拼接 8 字节全 `0xFF`（模拟 InfiniBand 的虚拟 LRH）**。

`hls/crc/crc.cpp` 用极其精巧的硬件方式实现了这一规范：

1. **8 字节虚拟 LRH 预置种子（`crc.cpp:353-354`）**：
   ```cpp
   const unsigned int polynomial = 0xEDB88320; // Ethernet CRC-32 反转多项式 (0x04C11DB7)
   static unsigned int crc = 0xdebb20e3;       // 初始值 0xFFFFFFFF 经过 8 字节 0xFF 计算后的等价初值！
   ```
   > **工程技巧**：不需要真的在数据流最前面多塞 8 字节 `0xFF` 消耗周期和移位逻辑，只需直接把 CRC 寄存器的复位初值设为 `0xdebb20e3`，效果与输入 8 个 `0xFF` 字节完全等价！
2. **可变字段掩码（`mask_header_fields`，`crc.cpp:209-256`）**：
   - 将输入流复制为两路：`dataOut`（原始未修改数据，用于最终发送/上传）和 `maskedDataOut`（与 `one_mask` 按位或后送入 `compute_crc32`）。
   - 对于 IPv6（424 bit 头部范围），将 `traffic class`、`flow label`、`hop_limit (0xFF)`、`UDP checksum (0xFFFF)` 以及 `BTH.Resv8a (0xFF)` 全部置 `1`。
3. **RX 剥离与校验（`extract_icrc` + `drop_invalid_crc`）**：
   - `extract_icrc` 通过单拍缓存 `ei_prevWord` 向前窥视 `currWord.last` 与 `currWord.keep[4]`：
     - 若最后一拍有效字节 $\le 4$ 字节（`keep[4] == 0`），说明这 4 字节恰好是 ICRC，直接剥离并把 `ei_prevWord.last` 置 `1`；
     - 否则进入 `LAST` 状态，按 `keep` 位图精准抠出末尾 4 字节 ICRC 送入 `rx_crcFifo`，并清零对应的 4 个 `keep` 位。
   - `drop_invalid_crc` 对比实收 `act_crc` 与 `~calc_crc`，不匹配时递增 `regCrcDropPkgCount` 并丢弃整包。

---

## 3. IB 传输层四大核心 BRAM 状态表

在 `hls/ib_transport_protocol/` 中，所有活跃 QP 的上下文按功能拆分为 4 张双端口 BRAM 表（支持 `II=1` 流水访问，容量为 `MAX_QPS`）：

| 状态表文件 | 核心结构 | 存储字段 | 主要访问者 |
| :--- | :--- | :--- | :--- |
| **`state_table.hpp`** | `stateTableEntry` | `resp_epsn`（接收期望 PSN）<br/>`resp_old_outstanding`<br/>`req_next_psn`（发送下一 PSN）<br/>`req_old_unack`（最老未确认 PSN）<br/>`req_old_valid`、`retryCounter (3b)` | `rx_ibh_fsm`（查/改 `resp_epsn` 与 `req_old_unack`）<br/>`generate_ibh`（分配并递增 `req_next_psn`）<br/>`qp_interface`（建链初始化） |
| **`msn_table.hpp`** | `dmaState` | `msn (24b)`（消息序号）<br/>`vaddr (64b)`（当前多包写操作跟踪的虚拟地址）<br/>`dma_length (32b)`（剩余 DMA 长度）<br/>`r_key (32b)`、`lst (1b)` | `rx_exh_fsm`（多包 WRITE FIRST→MIDDLE→LAST 续接虚拟地址与剩余长度，更新 MSN）<br/>`generate_exh`（填 AETH.MSN 与 RETH.R_Key） |
| **`conn_table.hpp`** | `connTableEntry` | `remote_qpn (24b)`<br/>`remote_ip_address (128b)`<br/>`remote_udp_port (16b)` | `generate_ibh` / `ipUdpMetaHandler`（发送时将本地 `qpn` 翻译为对端 QPN 与目标 IP/UDP） |
| **`transport_timer.hpp`** | `transportTimerEntry` | `time (32b)`（倒计时滴答）<br/>`retries (4b)`（已重试次数）<br/>`active (1b)` | `generate_ibh`（发包启动定时器）<br/>`rx_ibh_fsm`（收到有效 ACK 重置/停止）<br/>后台每周期轮询 1 个 QP 触发超时重传 |

> **与 Corundum 的对比**：Corundum 的 `queue_manager.v` 只有一张 128-bit 队列指针表（`prod_ptr`/`cons_ptr`/`base_addr`）；而 RoCEv2 RNIC 必须额外维护 **PSN 窗口表、多包消息连续 DMA 状态表（MSN/VAddr/RemainLen）、对端路由表（Conn Table）以及 Per-QP 超时定时器表**。

---

## 4. 端到端 RX 与 TX 协议流水线剖析（`ib_transport_protocol.cpp`）

### 4.1 接收通路（RX Pipeline）：严格保序与单边操作执行

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    IN["UDP Payload<br/>(BTH+ExH+Data)"] --> P_IBH["rx_process_ibh<br/>解析 12B BTH<br/>剥离移位"]
    P_IBH --> P_EXH["rx_process_exh<br/>预解析 RETH/AETH/ImmDt"]
    P_EXH --> IBH_FSM["rx_ibh_fsm<br/>查 state_table<br/>PSN 校验/去重/NAK"]
    IBH_FSM -->|有效/丢弃判决| DROP["drop_ooo_ibh<br/>丢弃失序/非法包"]
    IBH_FSM -->|ACK/NAK 事件| TX_META["meta_merger → TX 发 ACK/NAK"]
    IBH_FSM -->|收到 ACK/READ_RESP| RETRANS_UPD["通知 retransmitter 释放<br/>并清 transport_timer"]
    DROP --> EXH_FSM["rx_exh_fsm<br/>查/改 msn_table<br/>生成 DMA 写命令或读响应事件"]
    EXH_FSM -->|WRITE/READ_RESP| MEM_WR["m_axis_mem_write_cmd<br/>+ m_axis_mem_write_data"]
    EXH_FSM -->|RDMA READ_REQ| RD_HDL["handle_read_requests<br/>拆分为 PMTU 大小的读响应<br/>发 mem_read_cmd + TX 事件"]
```

**核心亮点 — `rx_ibh_fsm`（`ib_transport_protocol.cpp:308-555`）的三种 PSN 判决分支**：
1. **正常按序到达（`meta.psn == qpState.epsn` 或合法窗口内的 `RC_ACK`）**：
   - 向 `state_table` 回写新期望序号 `meta.psn + emeta.numPkg`（注意：`RDMA READ Request` 一条请求可能对应多个响应包，`emeta.numPkg = ceil(dma_length / PMTU)`，因此 `epsn` 一次跳过整个响应包数！）。
   - 若为响应报文（`ACK` / `READ_RESP`），通知 `retransmitter` 推进窗口释放已确认表项；若 `meta.psn == qpState.max_forward`（所有在途请求均已确认），通知 `transport_timer` 停止计时。
2. **重复包检测（`oldest_outstanding_psn <= meta.psn < epsn`，处理 24-bit PSN 回绕）**：
   - 若为重复 `RC_RDMA_READ_REQUEST`：不丢弃，直接放行重新执行读取并返回响应（满足 IB 规范幂等读重传要求）。
   - 若为重复 `RC_RDMA_WRITE_*`：丢弃数据（不重复写内存，防止覆盖后续数据），但向 `ibhEventFifo` 写入一个 **ACK 事件**（告诉发送方“我已经收到了，别再重传了”）。
3. **失序/未来包（`meta.psn > epsn`）**：
   - 丢弃当前包，递增 `regInvalidPsnDropCount`。
   - **防止 NAK 风暴（IB Spec p.313）**：检查 `qpState.retryCounter == 0x7`，仅对**第一个**失序包发送携带 `epsn` 的 `PSN Sequence Error NAK`，随后递减 `retryCounter`；在重新收到合法按序包之前不再重复发 NAK！

**单边 RDMA READ 响应拆分（`handle_read_requests`，`ib_transport_protocol.cpp:1031`）**：
- 当远端发来一条 `RC_RDMA_READ_REQUEST`（含 `vaddr` 和 `dma_length`）时，完全**无需本端 CPU 介入**：
  - `rx_exh_fsm` 将其推入 `rx_readRequestFifo`；
  - `handle_read_requests` 按 `PMTU` 自动将其切分为 `READ_RESP_ONLY` 或 `FIRST → MIDDLE* → LAST` 序列，一方面向 `mem_cmd_merger` 发起本地内存读命令，另一方面向发送侧 `meta_merger` 注入响应事件，等数据从内存读出后自动封装 `BTH + AETH` 发回对端。

### 4.2 发送通路（TX Pipeline）：三源仲裁与报头拼装

发送通路通过 `meta_merger` 与 `tx_pkg_arbiter` 统一调度三类数据源：
1. **本端应用/重传请求（`local_req_handler`）**：
   - **重传优先**：`if (!retransEventFifo.empty())` 优先于新请求 `s_axis_sq_meta`！
   - 对 `WRITE`/`SEND` 同时生成元数据事件与本地内存读命令；对 `READ_REQUEST` 只发包头元数据（无 Payload）。
2. **远端 READ 请求触发的响应（`rx_readEvenFifo`）**：携带之前分配好的固定 PSN（`validPSN = true`），不消耗本端发送方的 `req_next_psn`。
3. **协议控制响应（`rx_ackEventFifo`）**：ACK / NAK 纯控制包。

随后流水线依次执行：
- **`generate_ibh`**：查 `state_table` 分配 `req_next_psn`（仅新请求递增），查 `conn_table` 填入 `remote_qpn` 与对端 IP/UDP，组装 12 字节 BTH，并置位 `AckReq`、启动 `transport_timer`、将请求记录插入 `retransmitter`。
- **`generate_exh`**：按操作码生成 16 字节 `RETH`、4 字节 `AETH`（带 `msn_table` 的 MSN 与 ACK/NAK Syndrome）或 4 字节 `ImmDt`。
- **`append_payload` + `prepend_ibh_header`**：将 `ExH`、内存读出的 `Payload`（若长度不是 4 字节对齐则自动补齐 0~3 字节 Pad 并填 `BTH.PadCnt`）与 `BTH` 拼接成完整 AXI-Stream，送入 `udp → ipv4 → crc (append ICRC)`。

---

## 5. 硬件 Go-Back-N 重传与退避定时器（`retransmitter/` & `transport_timer.hpp`）

`fpga-network-stack` 展示了经典的**零拷贝、纯元数据重传架构**（不把发送过的 Payload 缓存在昂贵的片上 BRAM 中，而是只缓存元数据，重传时重新通过 `localAddr` 从主机/HBM 内存读取数据）：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    TX["generate_ibh + local_req_handler"] -->|INSERT: qpn, psn, op, laddr, raddr, len| PTR["retrans_pointer_table<br/>(每 QP 维护链表 head/tail + QP 写锁)"]
    RX["rx_ibh_fsm (收到有效 ACK)"] -->|RELEASE: 释放 <= acked_psn 节点| PTR
    NAK["rx_exh_fsm (收到 NAK)"] -->|RX_RETRANS: 携带 nak_psn| PTR
    TMR["transport_timer<br/>(4级退避: 1ms→5ms→12ms→64ms)"] -->|TIMER_RETRANS: 携带 qpn| PTR
    PTR <--> META["retrans_meta_table<br/>(2000 项 BRAM 链表节点<br/>含 next 指针与 freelist)"]
    META -->|遍历链表逐个重发| RE["retransEventFifo → local_req_handler"]
```

- **每 QP 单向链表设计（`retransmitter.hpp`）**：
  - 所有 QP 共享一块 `META_TABLE_SIZE = 2000` 项的 `retrans_meta_table` 资源池（配有空闲索引 FIFO），每个 QP 在 `retrans_pointer_table` 中仅占 `{head, tail, valid}` 一项，避免为闲置 QP 静态浪费大量 BRAM。
  - **并发写锁机制（`pt_isLocked` / `pt_lockedQP`）**：因为 `INSERT`、`RELEASE`、`RETRANS` 都需要“读-改-写”链表头尾指针，表内自带单 QP 粒度锁，防止流水线冒险破坏链表。
- **四级指数退避定时器（`transport_timer.hpp`）**：
  - 每次发包启动或延长定时器；收到 ACK 时重置计时并清零 `retries`，若无在途包则置 `active = false`。
  - 后台空闲周期按 `tt_currPosition` 轮询扫描所有 `MAX_QPS`，超时阈值按重试次数分 4 档递增：`TIME_1ms` → `TIME_5ms` → `TIME_12ms` → `TIME_64ms`（由周期换算为 `us / 0.0064 / MAX_QPS`），达到 `RETRANS_RETRY_CNT = 12` 停止。

---

## 6. 核心源码导读索引

| 源码文件（`fpga-network-stack/hls/` 下） | 核心内容 |
| :--- | :--- |
| `rocev2/rocev2.cpp` | RoCEv2 顶层连接：`crc` + `ipv4/ipv6` + `udp(4791)` + `ib_transport_protocol` |
| `crc/crc.cpp` | ICRC 硬件掩码（`mask_header_fields`）、`0xdebb20e3` 预置初值、并行 CRC32 与 `extract_icrc` |
| `ib_transport_protocol/ib_transport_protocol.hpp` | 18 种 RC OpCode、BTH/RETH/AETH 常量、`qpContext` / `txMeta` / `memCmd` 定义 |
| `ib_transport_protocol/ib_transport_protocol.cpp` | `rx_ibh_fsm`、`rx_exh_fsm`、`handle_read_requests`、`local_req_handler`、`generate_ibh/exh` |
| `ib_transport_protocol/state_table.hpp` | Per-QP PSN 窗口与 `retryCounter` BRAM 状态表 |
| `ib_transport_protocol/msn_table.hpp` | Per-QP 多包消息虚拟地址、剩余长度、R_Key 与 MSN 表 |
| `ib_transport_protocol/conn_table.hpp` | Local QPN → Remote QPN / IP / UDP 端口路由表 |
| `ib_transport_protocol/transport_timer.hpp` | 轮询式 Per-QP 超时定时器与 4 级退避实现 |
| `ib_transport_protocol/retransmitter/retransmitter.hpp` | 基于共享节点池与 QP 链表的零拷贝 Go-Back-N 重传引擎 |
