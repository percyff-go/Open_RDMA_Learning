# 10. 新一代多路径/乱序开源 RNIC 架构精讲（`open-rdma/open-rdma-rtl`）

> **参考源码仓库**：[`open-rdma/open-rdma-rtl`](https://github.com/open-rdma/open-rdma-rtl)  
> **上游仓库**：`https://github.com/open-rdma/open-rdma-rtl`（OpenRDMA-flow，Bluespec SystemVerilog + Cocotb）  
> **核心价值**：如果说第 08、09 篇代表**传统严格保序 + Go-Back-N 的经典 RoCEv2 网卡**，那么 `open-rdma-rtl` 代表的则是面向 **AI 大模型万卡集群的下一代现代 RNIC 架构**——它在 RTL 级完整实现了 **MR/PGT（页表 MTT）地址翻译、ECMP 多路径喷射（EV Path Manager）、接收端乱序接收位图（SACK Bitmap）、严格有序 DMA 退休水位线（Ordered Flag）以及软硬件协同选择重传（Retx M9–M11）**！

---

## 1. 为什么传统 RoCEv2 在 AI 集群遇到瓶颈？

在传统 RoCEv2（第 08/09 篇）中，有三大架构痛点：
1. **严格按序接收 + Go-Back-N 重传**：在 Clos/Fat-Tree 多路径网络中，如果开启包级 ECMP 喷射（Packet Spraying），后发包可能先到，传统 RoCEv2 会直接当成丢包发送 NAK 并丢弃后续所有乱序包，导致链路利用率暴跌。
2. **缺少页表翻译示例**：精简教学版协议栈往往跳过主机虚拟地址到非连续物理页（MPT/MTT）的硬件页表翻译。
3. **重传策略僵化**：纯硬件 Go-Back-N 状态机复杂且难以灵活适配不同拥塞/多路径策略。

`open-rdma-rtl` 用 **12 个高度解耦的流水线模块（`M0`–`M11`）** 完整给出了现代 RNIC 的工程答案：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    subgraph TX["TX 控制、页表翻译与多路径封装 (M0 → M3)"]
        M0["M0: Doorbell & TxMvp<br/>SlotTable → MrTable → QpState(PSN)<br/>→ PgtTable(MTT 页表翻译)"]
        M1["M1: DmaEngine<br/>+ PayloadCompactor"]
        M2["M2: PacketAssembly<br/>按 PMTU 切分 PacketDescriptor"]
        M3["M3: MrcTxScheduler<br/>4 通道调度 + EvPathManager<br/>多路径 ECMP + 报头序列化"]
        M0 --> M1 --> M2 --> M3
    end

    subgraph RX["RX 乱序接收与有序退休 (M4 → M8)"]
        M4["M4: RxPacketBuffer<br/>4-Lane Frame Slot 缓存"]
        M5["M5: RxPacketParser<br/>Eth/IPv4/UDP/BTH/RETH 解析"]
        M6["M6: RxRqBitmapManager<br/>PSN 滑动窗口 + 16-bit 乱序位图<br/>+ ACK / SACK / NAK 生成"]
        M7["M7: RxDmaPlacement<br/>乱序直写主机内存 + Ordered Retire"]
        M8["M8: RxOrderedQueueManager<br/>DMA 水位线(dmaAck) + CQE<br/>+ Ordered Flag 栅栏写入"]
        M4 --> M5 --> M6 --> M7 --> M8
    end

    subgraph RETX["软硬件协同选择重传闭环 (M9 → M11 + CPU Runtime)"]
        RS["Replay Store<br/>(TX Tap 旁路记录)"]
        M9["M9: RetxStateManager<br/>SQ Scoreboard + WQE Record<br/>+ Packet Journal"]
        M10["M10: RetxReportEngine<br/>版本化空洞报告 + Notification"]
        CPU["Host retx_runtime<br/>(软件重传策略决策)"]
        M11["M11: RetxRetryEngine<br/>Admission 核验 + Fetch 重发"]
    end

    M3 -->|4-Lane Wire| M4
    M2 -.->|TX Tap 注册 WQE/Packet| M9
    M2 -.->|旁路写入 Payload| RS
    M6 -.->|RX Feedback: ACK/SACK/NAK| M9
    M9 --> M10 --> CPU --> M11
    M11 <-->|Admission 准入校验| M9
    M11 <-->|按 replayHandle 取回包| RS
    M11 -->|TRAFFIC_RETRY 注入| M3
```

---

## 2. TX 端：从 Doorbell 到 MR/PGT 页表翻译与多路径发送（`M0`–`M3`）

### 2.1 `M0`：完整复现真实 RNIC 的四级表查询（`m0_doorbell_analysis/src/TxMvp.bsv` & `TxTables.bsv`）

当软件向 Doorbell BAR 写入 64-bit 提交令牌（`DecodedGdrpSubmission`：`{debugSeq[63:60], opcode[59:58], slotId[57:40], len[39:8], flags[7:0]}`）后，`M0` 流水线依次查询 4 张硬件表：

1. **`mkSlotTable`（Payload Slot 表）**：由 `slotId` 查出预绑定的 `localLkey`、`localOffset`、`remoteBase`、`remoteKey`、`maxLen` 及 `allowWriteRelaxed` 权限，校验长度不越界且地址无 64-bit 回绕。
2. **`mkMrTable`（MPT 内存区域表）**：用 `localLkey` 索引查出 `MrEntry`，严格执行 **3 项硬件安全检查**：
   - `mr.valid == 1` 且 `mr.keyPart == txLocalLkeyKeyPart(localLkey)`（防伪造 Key）；
   - `mr.allowLocalRead == 1`（权限检查）；
   - `localOffset + len <= mr.length`（越界保护，防进程越权读物理内存）。
3. **`mkQpState`（QPC 状态与 PSN 原子预留）**：根据 `len` 和 `entry.pmtu` 计算所需总包数 `psnCount`，原子返回 `startPsn` 并推进 `nextPsn <= firstPsn + psnCount`。
4. **`mkPgtTable`（PGT / MTT 页表地址翻译，`mkAddressTranslator`）**：
   - 将一段连续的虚拟内存区域按 `pageShift`（如 4KB/2MB）自动切分为多个跨页物理片段（`TranslatedPageFragment`）：
     ```bsv
     Bit#(64) pageOffset       = currentVa & (pageBytes - 1);
     Bit#(64) toPageEnd        = pageBytes - pageOffset;
     Bit#(64) fragmentWide     = min(remaining, toPageEnd);
     Bit#(64) virtualPageIndex = (currentVa >> pageShift) - (mrBaseVa >> pageShift);
     Bit#(64) pteIndex         = zeroExtend(pgtOffset) + virtualPageIndex;
     ```
   - 查 `PgtTable` 获取物理页帧地址后加上 `pageOffset`，生成物理 DMA 读请求送往 `M1 (DmaEngine)`。

> **学习收获**：这段不到 200 行的 BSV 代码，是开源界对商用 RNIC **MPT（MR Table）+ MTT（PGT Table）虚拟地址跨页翻译机制**最清晰、最无冗余的教科书级 RTL 实现！

### 2.2 `M1`–`M2`：DMA 拼包压缩与 PMTU 切片

- **`M1`（`DmaEngine` + `DmaPayloadCompactor`）**：主机虚拟缓冲区首尾往往不按 1024-bit（128B）总线对齐，跨页切换时也会产生非对齐尾巴；`DmaPayloadCompactor` 将离散物理页读回的数据流实时重新压紧（Compact）为连续满宽的 `MessagePayloadBeat`（1024-bit）。
- **`M2`（`PacketAssembly`）**：只负责按 `PMTU`（256B~4096B）将长消息切分为 `PacketDescriptor` + `PacketPayloadBeat`，生成 `FIRST / MIDDLE / LAST / ONLY` 标记与 `PSN`，但不耦合具体网络协议头格式。

### 2.3 `M3`：四通道调度与 EV 多路径拥塞感知（`m3_mrc_tx_scheduler/src/EvPathManager.bsv`）

`M3` 支持两套线缆报文格式（`WIRE_LEGACY_PRIVATE` 私有兼容格式，以及面向下一代多路径 RDMA 的实验格式 `WIRE_MRC_IPV4_ECMP_NO_ICRC`，含 `C6/C7/C8/CA` 操作码、METH 扩展头与每包标准序 RETH），其最大亮点是 **`EvPathManager`（Entropy Value 多路径管理器）**：

- **表结构**：管理 4 个 Profile × 8 个 EV 表项（共 32 项 `MrcEvEntry`）和 32 项 IPv4 路径表（`MrcPathEntry`，包含 `outerDstIp`、`localPort`、`channel`）。发包时将选中的 EV `entropy` 填入 **UDP 源端口**，驱动数据中心交换机 ECMP 哈希将同一 QP 的不同报文喷射到多条等价物理路径上！
- **4 态路径健康状态机**：
  - `EV_GOOD`：健康路径，正常轮询选中；
  - `EV_SKIP`：收到 `EV_FB_ECN` / `EV_FB_TRIMMED` / `EV_FB_SKIP_ONCE` 时暂时跳过该拥塞路径，经过 `skipHoldCycles` 后由后台 `scanEntry` 自动恢复为 `EV_GOOD`；
  - `EV_ASSUMED_BAD`：收到 `EV_FB_TIMEOUT` / `EV_FB_ALWAYS_SKIP` 判定路径故障，不再发送业务包，而是每隔 `probeIntervalCycles` 向边带口发射 `MrcProbeRequest` 探测包，收到 `EV_FB_PROBE_GOOD` 才重新启用；
  - `EV_DENIED`：管理员禁用或端口不可达（`adminPortMask & localReachable & peerReachable`）。
- **两个完成点语义区分**：
  - `TxCommit`：数据包已完整写入 M3 通道缓存（用于释放上游 Request ID）；
  - `TxEgressEvent`：该帧 EOF 真正从出口被取走（携带所用 EV 的 `profile/index/generation/entropy` 供监控与拥塞关联）。

---

## 3. RX 端：乱序接收位图（SACK）与有序 DMA 退休（`M4`–`M8`）

与传统 RoCEv2“一遇乱序就丢包”截然不同，`open-rdma-rtl` 的 RX 管线专为**多路径乱序到达**而设计：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    M4["M4: RxPacketBuffer<br/>4-Lane 槽位+Generation 防重用错乱"] --> M5["M5: RxPacketParser<br/>解析 Eth/IP/UDP/BTH/RETH/ECN"]
    M5 --> M6["M6: RxRqBitmapManager<br/>① 查 QPN/R_Key/窗口<br/>② 乱序写入 receiveBitmap<br/>③ 连续位前滑推进 ackPsn<br/>④ 发射 ACK / SACK / NAK"]
    M6 -->|RxAdmittedPacket<br/>带全局 globalSeq| M7["M7: RxDmaPlacement<br/>按 (remoteAddr+pktOffset)<br/>直接乱序 DMA 写内存"]
    M7 -->|RxDmaRetire<br/>保序退休通知| M8["M8: RxOrderedQueueManager<br/>① 按 expectedRetire 严格递增<br/>② 更新 dmaAck 水位线<br/>③ 发射 CQE 与 Ordered Flag"]
```

### 3.1 `M6`：滑动窗口、16-bit 乱序位图与 Pending 队列（`RxRqBitmapManager.bsv`）

- **每 QP 接收状态（`RxRqState`）**：维护 `ackPsn`（连续已确认最高 PSN）、`receiveBitmap`（16-bit 乱序接收位图）、`oooCount`（窗口内乱序包数）以及当前消息上下文（`startPsn/lastPsn/remoteAddr/rkey/messageBytes`）。
- **乱序直通与窗口合并**：
  - 当某个乱序包（如 `PSN = ackPsn + 3`）落入有效接收窗口内，只要消息上下文已建立且权限/地址校验通过，M6 直接置位 `receiveBitmap` 对应位，为其分配单调递增的 `globalSeq`，并放行给 `M7` **直接乱序 DMA 写入目标物理地址**（无需在网卡片上缓存巨量乱序 Payload！）；
  - 如果在 `WIRE_LEGACY_PRIVATE` 模式下 `MIDDLE/LAST` 包比携带 `RETH` 的 `FIRST` 包先到达，M6 会将其暂存到 `pendingPackets`（带 `pendingAge` 老化计数），等 `FIRST` 包到达建立消息上下文后自动 `RQ_SCAN_REQUEUE` 重新入队处理！
  - 当空洞补齐后，`receiveBitmap` 低位连续 `1` 的个数（`runReg`）瞬间将 `ackPsn` 向前滑动并右移清空位图。
- **三类反馈生成（`rxFeedbackSnapshot`）**：
  - 位图全 0 → 发 **`RX_ACK`**（累计确认 `ackPsn`）；
  - 位图非 0 → 发 **`RX_SACK`**（同时携带 `ackPsn`、`sackBase = ackPsn + 1`、`sackBitmap` 与 `oooCount`）；
  - 异常/超窗/拒绝 → 发 **`RX_NACK`**。

### 3.2 `M7`–`M8`：乱序写入如何保证应用层看到的“有序语义”？（`RxOrderedQueueManager.bsv`）

这是多路径乱序 RDMA 最核心的系统语义问题：**虽然各个小包被乱序 DMA 写进了主机内存，但应用层轮询完成标记（CQE 或 Flag）时，必须确保该消息之前的所有数据已经真正落盘（DMA Completion 已返回）！**

`M8 (RxOrderedQueueManager)` 通过两重机制严格守住内存一致性：
1. **全局单调退休（`expectedRetire`）**：`M7` 将各 Lane 完成 DMA 写入的包按 `globalSeq` 汇报给 `M8`，`M8` 严格要求 `retired.globalSeq == expectedRetire`，依次推进 `dmaAck[qp]` 水位线；只有当消息所有分片都完成 DMA 退休且 `messageComplete == True` 时，才向软件发射 `RxCompletion (CQE)`。
2. **Ordered Flag 栅栏写入**：针对 AI 通信中常见的“写完数据后写一个远程 Flag 通知对端消费”模式，`M8` 接收带 `barrierPsn` 的 `RxOrderedFlagIngress` 请求，只有当 `dmaAck[qp]` 水位线跨过 `barrierPsn` 后，才允许下发 `RxFlagDmaRequest` 将该 32-bit Flag 写入目标内存，彻底消除乱序写导致“Flag 先可见、数据未落盘”的竞态 Bug！

---

## 4. 软硬件协同选择重传（`M9`–`M11` + `retx_runtime`）

传统硬件重传逻辑高度固化，一旦需要引入选择重传（SACK）、尾包探测（TLP）或自定义拥塞退避算法，改 RTL 成本极高。`open-rdma-rtl` 创新地采用了 **“硬件管状态与快路径执行 + 软件管策略决策”** 的协同重传架构（且通过 `shared/contracts/retx/schema.py` 自动生成 BSV 与 Python 双端二进制一致的 ABI 契约）：

1. **`M9`（`RetxStateManager.bsv`，硬件真相源）**：
   - 维护 4 QP × 16 PSN Scoreboard、64 项 WQE `Rec` 和 64 项包级 `Jnl`（状态机：`0=free → 1=reserved → 2=sent → 3=sacked / 4=cum-acked`）；
   - 收到 `M6` 传回的 ACK/SACK 反馈后，`ackJournal()` 用单周期位运算同时处理累计确认（`psnLE(j.psn, ackPsn)`）与选择确认（`bitmap[psn - sackBase] == 1`），并释放已确认记录。
2. **`M10`（`RetxReportEngine.bsv`，版本化快照上报）**：
   - 将 `M9` 导出的空洞快照封装为带单调递增 `report_generation`、`scoreboard_generation` 与 `nic_session_id` 的结构化 `RetxReportHeader` + 最多 16 项 `RetxHoleEntry`，并向主机发 `RetxNotificationHw`（防陈旧快照误判）。
3. **`retx_runtime`（主机软件策略引擎）**：
   - 读取空洞报告，自主决定哪些 PSN 需要选择重传（只重传真正丢失的洞，跳过已经 SACK 的包！），下发 `RetxRetryEntry` 指令。
4. **`M11`（`RetxRetryEngine.bsv`，安全准入与快路径重放）**：
   - 收到软件重传指令后，**先向 `M9` 发起 `Admission` 准入核验**（防止该包在软件决策期间刚巧被迟到的 ACK 确认，避免无效重复发包）；
   - 准入通过后，按 `replayHandle` 从 `Replay Store` 取回历史 Payload，打上 `TRAFFIC_RETRY` 标签直接从包边界注入 `M3` 发送，并向软件回传 `RetxRetryResultHw` 结果。

---

## 5. 四大开源仓库架构横向终极对比

至此，本知识库深度剖析的 4 个开源硬件仓库恰好构成了**从 L2 以太网 NIC → 经典 RoCEv2 → 400G 商用互通 RTL → 下一代多路径 AI RNIC** 的完整技术演进图谱：

| 对比维度 | `corundum-RDMA-`（原版 Corundum） | `fpga-network-stack`（ETHZ） | `100G-verilog-RoCEv2-lite`（CERN） | `open-rdma-rtl`（OpenRDMA-flow） |
| :--- | :--- | :--- | :--- | :--- |
| **硬件语言** | Verilog | C++ (Vitis HLS) | SystemVerilog / Verilog | Bluespec SystemVerilog (BSV) |
| **核心定位** | 100G 通用以太网 NIC 底座 + 在网计算平台 | 全双工标准 100G RoCEv2 硬件协议栈 | 100G/400G 流式 TX-Only RoCEv2（对接 mlx5） | 新一代多路径/乱序/选择重传现代 RNIC |
| **PCIe DMA / 队列** | ★★★★★ 自研 Segmented RAM DMA + 8192 队列 + 完整 Linux 驱动 | ★☆☆☆☆ 抽象 `memCmd` AXI-Stream 接口 | ★☆☆☆☆ 外部数据流/生成器输入 | ★★★★☆ Doorbell + Slot + DMA + Compactor |
| **MR / MTT 页表翻译** | 无（物理 DMA 地址） | 无（直通虚拟地址） | 仅保存对端 `r_key` + `vaddr` | ★★★★★ 完整 `MrTable` 鉴权 + `PgtTable` 跨页翻译 |
| **RoCEv2 报头 / ICRC** | 无（仅 L2/IP/UDP 库） | ★★★★★ 全双工 BTH/RETH/AETH/ImmDt + ICRC | ★★★★★ 纯 SV IPv4 ICRC 掩码 + 400G 实测互通 | ★★★☆☆ Legacy & 实验 MRC 多路径头（暂未做 ICRC） |
| **支持的操作类型** | L2 以太网帧 | 全功能 RC：SEND / WRITE / READ（双向） | RC WRITE / SEND（含 Imm）+ RX ACK/NAK/CNP | RC/MRC WRITE（支持多路径乱序与 Ordered Flag） |
| **乱序与重传机制** | 无 | 严格保序 + 零拷贝链表 **Go-Back-N** + 4 级超时 | 严格保序 + URAM/HBM **Go-Back-N** + RNR 32 档表 | **乱序接收（SACK 位图）+ 软硬协同选择重传** |
| **流控与拥塞控制** | ★★★★☆ 原生 IEEE 802.1Qbb **PFC** | 无 DCQCN | ★★★★★ 纯 RTL 10-bit 定点 **DCQCN** + PFC 联动 | ★★★★☆ **EV 多路径拥塞绕行**（ECN/Timeout/Probe） |
| **最适合学什么** | 队列管理、Doorbell、Segmented DMA、PFC、Linux 驱动 | 经典 RoCEv2 全双工状态机、RDMA READ 响应、ICRC 原理 | 实战对接 Mellanox 网卡的 SV ICRC、DCQCN、CM、重传缓存 | MR/MTT 页表翻译、SACK 乱序位图、有序退休与多路径演进 |

---

## 6. 核心源码导读索引

| 源码文件（`open-rdma-rtl/` 下） | 核心内容 |
| :--- | :--- |
| `shared/bsv/tx/TxTypes.bsv` & `rx/RxTypes.bsv` | 全栈 TX/RX 契约类型、PMTU 分片计算、`RxFeedback (ACK/SACK/NACK)` |
| `m0_doorbell_analysis/src/TxTables.bsv` & `TxMvp.bsv` | Doorbell 解码、Slot/MR 权限检查、QP PSN 预留、`PgtTable` 跨页地址翻译 |
| `m1_dma_engine/src/DmaEngine.bsv` & `DmaPayloadCompactor.bsv` | 物理页 DMA 读取与非对齐数据压紧 |
| `m2_packet_assembly/src/PacketAssembly.bsv` | 长消息按 PMTU 切片为 `PacketDescriptor` + `PacketPayloadBeat` |
| `m3_mrc_tx_scheduler/src/EvPathManager.bsv` & `MrcTxScheduler.bsv` | EV 4 态健康管理、ECN/超时绕行、Probe 探测与 4 通道 Wire 封装 |
| `m6_rx_rq_bitmap/src/RxRqBitmapManager.bsv` | PSN 滑动窗口、16-bit 乱序位图、Pending 老化与 ACK/SACK/NAK 生成 |
| `m8_rx_ordered_queue/src/RxOrderedQueueManager.bsv` | `globalSeq` 严格有序退休、`dmaAck` 水位线、CQE 与 Ordered Flag 栅栏 |
| `m9_retx_state_manager/src/RetxStateManager.bsv` | SQ Scoreboard、64 项 Record/Journal、累计+SACK 混合确认与准入核验 |
| `m10_retx_report_engine/src/RetxReportEngine.bsv` | 版本化空洞报告（`RetxReportHeader` / `RetxHoleEntry`）与通知生成 |
| `m11_retx_retry_engine/src/RetxRetryEngine.bsv` | 接收软件策略指令、Admission 核验、Replay Store 重放并注入 M3 |
| `integrations/e2e/src/E2eTop.bsv` | M2/M3 + M4–M8 + M9–M11 + Replay Store 端到端完整闭环连线 |
