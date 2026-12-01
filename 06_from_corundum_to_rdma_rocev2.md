# 06. 核心专题：从 Corundum 以太网 NIC 演进到完整 RoCEv2 / RDMA 网卡架构

本篇是整个知识库的**核心桥梁**。我们在前 5 篇已经把 Corundum 100G FPGA 以太网 NIC 拆解透彻；现在以 Corundum 为基准坐标系，系统回答两个核心问题：
1. **RDMA / RoCEv2 网卡（RNIC）的完整硬件与软件架构究竟长什么样？**
2. **相比于 Corundum，实现一张真正的 RoCEv2 RNIC 哪些模块可以直接复用，还必须补齐哪 7 大核心子系统？**

---

## 1. 传统 NIC（Corundum）vs RDMA RNIC 的本质差异

| 维度 | 传统以太网 NIC（如原版 Corundum） | RDMA / RoCEv2 RNIC（如 ConnectX / Open-RDMA） |
| :--- | :--- | :--- |
| **协议栈位置** | 网卡只管 L2（+ 校验和/RSS 卸载）；IP/TCP/UDP 协议栈在 **OS 内核** CPU 运行 | **L2 + IP + UDP + IB 传输层（BTH/RETH/AETH/ICRC/可靠重传）全硬件卸载** |
| **数据路径** | 应用 → 系统调用 → 内核 `sk_buff` 拷贝 → NIC DMA（**内核介入 + 多次拷贝**） | **Kernel Bypass + Zero-Copy**：用户态直接写 WQE 并敲 UAR 门铃，NIC 直接 DMA 读写用户态已注册内存（MR） |
| **通信语义** | 双边流/包语义（收端 CPU 必须提前感知并接收） | 支持双边 `SEND/RECV`，更核心的是**单边语义 `RDMA WRITE` / `RDMA READ` / `ATOMIC`**（远端 CPU 零参与！） |
| **队列抽象** | 独立的 `TXQ`、`RXQ`（无连接状态、无序号） | 成对的 **QP（Queue Pair = SQ + RQ）**，强绑定连接状态、PSN 序列号、保护域 PD、重传窗口 |
| **内存寻址** | 驱动在内核逐包 `dma_map_single` 给出物理 DMA 地址 | 用户态下发的是**虚拟地址（VA）+ LKey/RKey**；网卡硬件内置 **MPT/MTT 地址转换与权限校验引擎** |
| **可靠性与流控** | 依赖上层内核 TCP 超时重传与拥塞控制 | 硬件实现 **RC（Reliable Connection）PSN 校验 + ACK/NAK + Go-Back-N 重传 + PFC + ECN/DCQCN** |

---

## 2. Corundum 到 RoCEv2 RNIC 的能力复用矩阵

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    subgraph REUSE["✅ Corundum 已原生具备的底层基座"]
        R1["PCIe Gen3/4 DMA 引擎<br/>(dma_if_pcie + Segmented RAM)"]
        R2["大规模 BRAM/URAM 多队列存储模型<br/>(queue_manager / cpl_queue_manager)"]
        R3["四级通知模型<br/>Doorbell → CQ(Armed/Phase) → EQ → MSI-X"]
        R4["L2 无损以太网流控基座<br/>(mqnic_l2_egress/ingress IEEE 802.1Qbb PFC)"]
        R5["PTP 96-bit 硬件时钟与调度门控框架<br/>(mqnic_ptp + tx_scheduler_ctrl)"]
        R6["插件式硬件与驱动解耦机制<br/>(mqnic_app_block + Linux auxiliary_bus)"]
    end

    subgraph MISSING["❌ 升级为 RoCEv2 RNIC 必须新增的 7 大核心子系统"]
        M1["1. QP 上下文管理<br/>(QPC Cache + 状态机)"]
        M2["2. WQE 解析与多包分段器<br/>(Packetizer / PMTU 切片)"]
        M3["3. 内存保护与地址转换<br/>(MR / PD / MPT / MTT)"]
        M4["4. RoCEv2 报头封装/解析与 ICRC<br/>(Eth/IP/UDP 4791/BTH/RETH/AETH/ICRC)"]
        M5["5. RC 可靠传输引擎<br/>(PSN 校验 / ACK-NAK / 重传定时器 / Read Responder)"]
        M6["6. 无损拥塞控制闭环<br/>(IP ECN 检测 / CNP 生成 / DCQCN 每流限速)"]
        M7["7. 内核旁路软件栈<br/>(ib_device / UAR mmap / rdma-core libibverbs)"]
    end

    REUSE ==> MISSING
```

---

## 3. RoCEv2 报文线速格式全景

理解硬件流水线之前，必须先把在线路上传输的 **RoCEv2（RDMA over Converged Ethernet v2）** 报文格式烂熟于心：

```text
+-------------+------------+-----------+-----------+--------------+---------+---------+------+
| Ethernet    | IPv4 / IPv6| UDP       | IB BTH    | Extended Hdr | Payload | ICRC    | Eth  |
| Header      | Header     | DstPort = | (12 B)    | RETH (16 B)  | (0 ~    | (4 B)   | FCS  |
| (14/18 B)   | (20/40 B)  | 4791 (8B) |           | / AETH (4 B) |  PMTU)  | CRC-32  | (4B) |
|             |含 DSCP/ECN |           |           | / ImmDt (4B) |         |         |      |
+-------------+------------+-----------+-----------+--------------+---------+---------+------+
```

### 关键报头字段（硬件解析引擎最关心的部分）
1. **UDP 头部（8 字节）**：
   - `Dst Port = 4791 (0x12B7)`：RoCEv2 协议固定识别标识；硬件 RX Parser 据此将 RoCEv2 流量从普通以太网流量中剥离。
   - `Src Port`：通常由 QP 信息哈希生成，用于网络交换机做 **ECMP 多路径负载均衡**。
   - `UDP Checksum`：RoCEv2 允许填 `0`（因为尾部已有更强的端到端 **ICRC** 校验）。
2. **IB BTH（Base Transport Header，12 字节）**：
   - `Opcode (8 bit)`：决定传输类型（RC/UC/UD）与操作类型，例如：
     - `0x04`: `RC SEND Only`
     - `0x06 / 0x07 / 0x08 / 0x0A`: `RC RDMA WRITE First / Middle / Last / Only`
     - `0x0C`: `RC RDMA READ Request`
     - `0x0D / 0x0E / 0x0F / 0x10`: `RC RDMA READ Response First / Middle / Last / Only`
     - `0x11`: `RC Acknowledge (ACK / NAK)`
     - `0x81`: `CNP (Congestion Notification Packet)`
   - `PadCnt (2 bit)`：载荷末尾为满足 4 字节对齐填充的字节数（0~3）。
   - `P_Key (16 bit)`：分区键（隔离多租户，默认 `0xFFFF`）。
   - `DestQP (24 bit)`：目标队列对编号（RX 端核心查找索引！）。
   - `AckReq (1 bit)`：请求对端立即回复 ACK。
   - `PSN (24 bit)`：包序列号（Packet Sequence Number），用于 RC 顺序检查、丢包检测与确认。
3. **扩展头（按 Opcode 条件出现）**：
   - **RETH（RDMA Extended Transport Header，16 字节）**：出现在 `RDMA WRITE First/Only` 和 `RDMA READ Request` 中，包含：
     - `VA (64 bit)`：远端目标内存**虚拟地址**
     - `R_Key (32 bit)`：远端内存区域访问密钥
     - `DMA Length (32 bit)`：整个 RDMA 消息总字节数（最大可达 **2 GB**！）
   - **AETH（ACK Extended Transport Header，4 字节）**：出现在 `ACK` 和 `RDMA READ Response First/Last/Only` 中，包含：
     - `Syndrome (8 bit)`：区分正常 `ACK`（含 Receive Credit）、`RNR NAK`（接收方没挂 RQ 描述符，携带退避等待时间）、`PSN Sequence Error NAK`（丢包乱序）、`Invalid Request / Remote Access Error NAK`（R_Key 越权等）。
     - `MSN (24 bit)`：Message Sequence Number。
4. **ICRC（Invariant CRC，4 字节）**：
   - 覆盖从 IP 头到 Payload 的端到端 CRC-32 校验，但在计算前将路由途中可能被交换机修改的**可变字段（TTL、IP Checksum、DSCP/ECN、UDP Checksum、BTH Reserved）全部掩码置 `1`**。

---

## 4. 补齐 RoCEv2 RNIC 所需的 7 大核心子系统架构图

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    subgraph SW["Host 软件侧 (Kernel Bypass)"]
        APP_SW["用户态应用 (MPI / NCCL / 存储引擎)"]
        VERBS["rdma-core / libibverbs<br/>(直接写 SQ/RQ WQE, 轮询 CQ, mmap 敲 UAR 门铃)"]
        IB_DRV["Linux RDMA 驱动 (ib_device + Auxiliary Driver)<br/>仅处理控制面: create_qp / reg_mr / modify_qp"]
        APP_SW --> VERBS
        VERBS -. "控制面 ioctl/uverbs" .-> IB_DRV
    end

    subgraph RNIC["RoCEv2 RNIC 硬件架构"]
        UAR["UAR Doorbell 解析器<br/>(AXI-Lite BAR)"]

        subgraph CTX["片上/片外上下文与内存保护"]
            QPC["① QP Context Table / Cache<br/>(State / SQ_PSN / ePSN / MTU / AV / RKey / Timer)"]
            MR["③ MR / PD / MPT / MTT 引擎<br/>(LKey/RKey 权限校验 + VA→PA 页表转换 + TLB)"]
        end

        subgraph TX_PIPE["发送侧 (Requester + Responder TX)"]
            TX_SCHED["QP 调度器 + ⑥ DCQCN Rate Limiter"]
            WQE_PARSE["② WQE/SGE 解析器 + PMTU 多包切片器"]
            READ_RESP["⑤ Read Responder 队列<br/>(处理远端发来的 RDMA READ Req)"]
            TX_PKT["④ RoCEv2 封装引擎<br/>(Eth/IP/UDP/BTH/RETH/AETH + ICRC 生成)"]
        end

        subgraph RX_PIPE["接收侧 (Responder + Requester RX)"]
            RX_PARSE["④ RoCEv2 解析引擎 + ICRC 校验 + ⑥ ECN 提取"]
            PSN_CHK["⑤ RC 传输层状态机<br/>(ePSN 校验 / 乱序 NAK / ACK 处理 / 重传触发)"]
            RX_EXEC["执行引擎:<br/>WRITE→查 RKey/MTT 直写 Host DMA<br/>SEND→取 RQ WQE 写 Host DMA<br/>READ Req→压入 Read Responder<br/>READ Resp→查本地未完成 Read 写 Host DMA"]
        end

        DMA_ENG["高速 PCIe DMA 引擎 (复用 Corundum dma_if_pcie)"]
        CQE_EQ["CQ / EQ / MSI-X (复用 Corundum cpl_queue_manager)"]
        MAC_PFC["MAC + L2 PFC 流控 (复用 Corundum mqnic_l2)"]
    end

    VERBS -- "MMIO UAR Doorbell" --> UAR --> TX_SCHED
    TX_SCHED --> WQE_PARSE <--> QPC
    WQE_PARSE <--> MR
    WQE_PARSE --> DMA_ENG
    DMA_ENG --> TX_PKT
    READ_RESP --> TX_PKT
    TX_PKT --> MAC_PFC

    MAC_PFC --> RX_PARSE --> PSN_CHK <--> QPC
    PSN_CHK -- "发 ACK / NAK / CNP" --> TX_PKT
    PSN_CHK --> RX_EXEC <--> MR
    RX_EXEC -- "RDMA WRITE/SEND/READ Resp" --> DMA_ENG
    RX_EXEC -- "RDMA READ Req" --> READ_RESP
    PSN_CHK --> CQE_EQ
    RX_EXEC --> CQE_EQ
```

下面逐一深度拆解这 **7 大核心子系统** 的工程逻辑：

### 子系统 1：QP 上下文管理（QPC Table & Cache）
Corundum 的 `queue_manager` 每条队列只有 128 bit；但一条 RC QP 的状态通常需要 **128~256 字节**（比 Corundum 大 8~16 倍），包含：
- **基础状态**：QP State（`RESET → INIT → RTR → RTS → SQD → ERR`）、Service Type（RC/UC/UD）、PD（Protection Domain）、P_Key、PMTU（256B~4096B）、绑定 SCQ / RCQ。
- **地址向量（AV）**：远端 MAC、远端 IP、远端 QPN、DSCP/Traffic Class、VLAN。
- **发送端（Requester）状态**：`sq_prod_ptr`、`sq_cons_ptr`、`next_psn`（下一个发送 PSN）、`unacked_psn`（最早未确认 PSN）、重传计时器与重试次数（`retry_cnt` / `rnr_retry_cnt`）。
- **接收端（Responder）状态**：`ePSN`（期望接收的下一个 PSN）、`MSN`、当前正在进行的多包消息上下文（用于 `WRITE/SEND Middle/Last` 续写当前目标 VA 与剩余字节数！）、允许最大并发 Read 数量。
- **硬件存储策略**：几百条 QP 可直接放 FPGA URAM；若支持数万~数十万 QP，则主表放板载 DDR/HBM 或 Host 内存，片上做 **QPC Cache**（类似 CPU L1 Cache）。

### 子系统 2：WQE 解析与多包分段器（Packetizer）
- 在 Corundum 中，1 条描述符块 = 1 个以太网帧（最大 MTU 9KB）。
- 在 RDMA 中，用户提交 **1 条 WQE（Work Queue Element）** 就可以要求 `RDMA WRITE 1 GB` 数据！
- 硬件必须实现 **WQE 上下文切分（Segmentation / Packetization）**：
  1. 根据 QP 的 PMTU（例如 4096 字节），将大消息自动拆成 `FIRST`（带 RETH）→ 多个 `MIDDLE` → `LAST`；若总长 $\le$ PMTU 则发 `ONLY`。
  2. 为每个子包自动递增 `PSN`，并支持跨多个 SGE（Scatter-Gather Element）无缝拼接。
  3. **多 QP 交织调度（Packet-level Interleaving）**：绝不能等一个 QP 发完 1 GB 才切下一个 QP！必须在每个 PMTU 数据包边界保存断点（剩余字节、当前 SGE 索引与偏移、当前远端 VA），把调度权交回 QP 调度器，实现微秒级公平复用。

### 子系统 3：内存保护与地址转换（MR / PD / MPT / MTT）
这是 RDMA 实现 **安全的用户态零拷贝** 的灵魂（硬件版 MMU）：
1. **注册阶段（控制面）**：应用调用 `ibv_reg_mr(pd, va, length, access_flags)`，内核驱动将这块用户态虚拟内存 **Pin 住（禁止换出物理页）**，获取其离散的物理页帧地址列表（Page List），写入网卡的 **MTT（Memory Translation Table）**，并在 **MPT（Memory Protection Table）** 中登记表项返回 `LKey` 和 `RKey`。
2. **运行时查表（数据面，全硬件线速）**：
   - 无论本地 `WQE` 里的 `(VA, Len, LKey)` 还是远端报文 `RETH` 里的 `(VA, Len, RKey)`，硬件都先用 Key 索引 **MPT**，检查：
     - MR 是否有效？
     - `MR.PD == QP.PD`（防止跨进程越权访问）？
     - 访问权限位（Local Write / Remote Write / Remote Read）是否允许？
     - `[VA, VA + Len)` 是否在 `[MR.start_va, MR.start_va + MR.len)` 范围内？
   - 校验通过后，计算页号偏移，查 **MTT** 把虚拟页翻译成 **64-bit 主机物理 DMA 地址**，遇到跨 4KB/2MB 页边界时自动拆分 PCIe DMA 请求。

### 子系统 4：RoCEv2 协议封装/解析与 ICRC 引擎
- **TX 封装器**：在载荷数据流前端动态拼接 `Eth + IPv4/v6 + UDP(4791) + BTH + [RETH / AETH / ImmDt]`，并在末尾流式计算 32-bit **ICRC** 附加在帧尾（然后交由 MAC 附加以太网 FCS）。
- **RX 解析器**：
  - 识别 `UDP DstPort == 4791`，提取 `BTH.DestQP`、`Opcode`、`PSN`、`RETH/AETH`，同时流式验证 ICRC（ICRC 错误直接静默丢包，由对端超时重传恢复）。
  - **单边操作的核心奇迹**：
    - 收到 **`RDMA WRITE`** 时，**根本不需要读取本地 RQ（Receive Queue）**！直接用 `RETH.R_Key` 和 `RETH.VA` 走 MR/MTT 查表，通过 PCIe DMA Write 将载荷直接写入目标进程的用户态内存，完成后仅回复一个硬件 ACK（除非带 `Immediate Data` 才消耗一条 RQ 产生 CQE）。
    - 收到 **`RDMA READ Request`** 时，**远端 CPU 全程零感知**！硬件把 `(DestQP, PSN, RETH.VA, RETH.R_Key, Len)` 压入 **Read Responder 队列**，由硬件主动查本地 MTT 发起 PCIe DMA Read 读出主机内存，自动按 PMTU 切片封装为 `RDMA READ Response First/Middle/Last/Only` 发回请求方！

### 子系统 5：可靠连接传输层（RC Transport / 重传 / Read 追踪）
- **接收端（Responder）状态机**：
  - 比较收到的 `BTH.PSN` 与 `QPC.ePSN`：
    - `PSN == ePSN`：正常按序包！执行数据写入，更新 `ePSN = ePSN + 1`，按需回复 ACK。
    - `PSN > ePSN`：说明中间发生丢包（乱序到达）！经典 RoCEv2（Go-Back-N）会丢弃该包并回复 **`PSN Sequence Error NAK`**（携带当前期望的 `ePSN`），触发发送端回退重传（部分高端 RNIC 也支持 Selective Repeat 乱序接收）。
    - `PSN < ePSN`：重复包（可能是之前 ACK 丢了），不重复执行副作用，直接重发 ACK（若为重复 READ Request 则重发读响应）。
- **发送端（Requester）重传与完成追踪**：
  - 每条未确认的 SQ WQE 在片上/片外 **MSN / Outstanding WQE 表**中保留记录（包括起始 PSN、结束 PSN、WQE 地址、目标本地 VA 用于 `RDMA READ Response` 落盘）。
  - 收到正常 `ACK`（或 `RDMA READ Response Last`）时，推进 `unacked_psn`，将所有 `end_psn <= ack_psn` 的 WQE 标记完成并写入 **SCQ（Send CQ）**！
  - 收到 `NAK` 或 **重传定时器（RTO Timer）超时**：将 `next_psn` 回退到 `unacked_psn`，重新从 Host SQ 读取对应 WQE 再次执行 DMA Read 与重发——**无需在网卡里缓存 GB 级已发数据**（因为数据仍在 Host 已 Pin 住的 MR 内存里，这就是为什么 RDMA 重传不需要海量片上重传缓存！）。

### 子系统 6：无损以太网与拥塞控制（PFC + ECN + DCQCN）
RoCEv2 早期采用 Go-Back-N 重传，丢包对吞吐打击极大，因此依赖**两级联防**：
1. **链路层防丢包（IEEE 802.1Qbb PFC）**：当交换机或网卡接收队列水位超限时，向上游发送针对特定 Priority（如 Priority 3）的 PFC PAUSE 帧暂停发送。——**Corundum 的 `mqnic_l2_egress/ingress` 已原生支持！**
2. **端到端主动降速（DCQCN = ECN + CNP + Rate Limiter）**：
   - 交换机队列轻度拥塞时，把 IP 头的 ECN 字段标记为 **`CE (11)`**。
   - 接收方 RNIC 检测到 `ECN == CE` 时，定时（如每 50 μs）向发送方生成并回发一个 **CNP（Congestion Notification Packet，BTH Opcode `0x81`）**。
   - 发送方 RNIC 收到 CNP 后，**硬件 Rate Limiter** 立即按 DCQCN 算法降低对应 QP 的发送速率（乘性减），随后通过硬件定时器和字节计数器逐步恢复速率（加性增/快速恢复）。

### 子系统 7：内核旁路软件栈（Kernel Bypass & `rdma-core`）
- **控制面走内核（慢路径）**：创建 PD / MR / CQ / QP、修改 QP 状态（交换 QPN / GID / PSN）通过标准 Linux `ib_uverbs` 进入内核驱动，保证内存 Pin 与权限隔离安全。
- **数据面完全旁路内核（快路径）**：
  - 驱动将每个 QP 的 SQ/RQ/CQ 环形缓冲区和网卡 BAR 中的一页 **UAR（User Access Region）Doorbell 寄存器** `mmap` 映射到用户态地址空间。
  - 用户态调用 `ibv_post_send()` 时，直接在用户态填好 WQE，执行一条内存屏障后向 UAR 地址做一次 MMIO 写（敲门铃），**零系统调用、零上下文切换、零内核数据拷贝**，端到端延迟可压到 **1~2 微秒**！

---

## 5. 基于 Corundum 改造出 RoCEv2 RNIC 的两条工程路线

如果你想真正动手基于刚刚下载的 `corundum-RDMA-` 源码做 FPGA RDMA 实验，有两条主流架构路线：

| 对比维度 | 路线 A：插件式（在 `mqnic_app_block` 内集成 RoCEv2 引擎） | 路线 B：原生融合式（改造 `mqnic_interface` 内部核心） |
| :--- | :--- | :--- |
| **核心思路** | 保持 Corundum 原有以太网数据通路不动；在 `mqnic_app_block` 中实现独立 RDMA 引擎，通过 `sync_tx/rx` 劫持 UDP 4791 流量，通过 `APP_DMA` 直访 Host 内存，通过 BAR2 + Auxiliary Driver 提供 UAR 和控制面。 | 扩展 `queue_manager` 的 128-bit RAM 升级为 QPC 表；将 `tx_engine`/`rx_engine` 改造为同时支持标准以太网与 WQE/BTH 协议的双模引擎。 |
| **工程难度** | **中（推荐入门与科研原型！）**——与 Corundum 主线解耦，易于用 Cocotb 独立验证，可复用原有 `netdev` 处理 ARP/ICMP/建链。 | **高**——需要深度侵入修改 QM、DMA 分配和调度器状态机，但片上资源共享率最高（类似商业双模芯片）。 |
| **典型参考案例** | **AMD RecoNIC**、**ETHZ Coyote**、基于 Corundum App Block 接入 `100G-verilog-RoCEv2-lite` / `fpga-network-stack` 的方案 | 商业双模 RNIC（NVIDIA ConnectX / 华为 Hi1822 / 开源 Open-RDMA 定制内核） |

---

## 6. 真实包含完整 RoCEv2 协议栈的开源项目导航（已下载至本地并配套源码精讲！）

因为 `LOVEFUNDREAM/corundum-RDMA-` 是原版 Corundum（不含 RoCEv2 协议栈），本知识库配套对照了 **3 个业界公认的真实开源 FPGA RoCEv2 仓库**，并编写了第 08~10 篇源码级深度剖析：

1. **`fpgasystems/fpga-network-stack`（ETH Zurich）** — **已下载，详见 [第 08 篇](./08_rocev2_rtl_protocol_stack_fpga_network_stack.md)**：
   - HLS（C++）实现的全双工 100G RoCEv2 协议栈（`hls/rocev2` + `hls/ib_transport_protocol` + `hls/crc`），完整包含 BTH/RETH/AETH/ICRC、双向 SEND/WRITE/READ、四大 BRAM 状态表、零拷贝链表 Go-Back-N 重传与 4 级退避定时器，最适合吃透标准 RoCEv2 状态机全貌。
2. **`Gabriele-bot/100G-verilog-RoCEv2-lite`（CERN）** — **已下载，详见 [第 09 篇](./09_rocev2_systemverilog_icrc_dcqcn_cm.md)**：
   - 与 Corundum 同源 `verilog-ethernet` AXI-Stream 风格的纯 SystemVerilog 100G/400G 实现（实测对接商用 Mellanox `mlx5` 网卡），完整提供 IPv4 ICRC 掩码与插入电路、10-bit 定点硬件 **DCQCN** 拥塞控制、URAM/HBM 重传缓存与 UDP 硬件 CM，极易直接挂入 Corundum `mqnic_app_block`。
3. **`open-rdma/open-rdma-rtl`（OpenRDMA-flow，原 Blue-RDMA 演进主线）** — **已下载，详见 [第 10 篇](./10_open_rdma_modern_rnic_architecture.md)**：
   - Bluespec SystemVerilog（BSV）编写的新一代 12 模块（`M0`–`M11`）现代 RNIC，完整涵盖 **MR/PGT（MTT）跨页地址翻译、EV 多路径 ECMP 绕行、16-bit 乱序 SACK 接收位图、有序 DMA 退休水位线（Ordered Flag）与软硬协同选择重传**（同组织还提供 `open-rdma/open-rdma-driver` 与历史版本 `datenlord/blue-rdma`）。
4. **`Xilinx/RecoNIC`**（AMD/Xilinx 官方开源，延伸参考）：
   - 基于 OpenNIC 壳子实现的 FPGA RDMA 智能网卡，支持在网计算（Compute Logic 协同 RDMA），提供完整的硬件与主机软件示例。
5. **Linux 内核 Soft-RoCE（`drivers/infiniband/sw/rxe/`）**：
   - 纯 C 语言实现的标准 RoCEv2 协议栈，对照着看可以 100% 吃透 IB Spec 中所有 Opcode、状态机转移、AETH Syndrome、ICRC 计算与 `rdma-core` 对接细节。
