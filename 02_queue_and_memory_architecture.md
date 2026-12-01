# 02. 多队列引擎、BRAM/URAM 存储与三指针流水线

> **对应核心源码**：  
> - `fpga/common/rtl/queue_manager.v`（TX/RX 描述符队列管理器）  
> - `fpga/common/rtl/cpl_queue_manager.v`（CQ 完成队列与 EQ 事件队列管理器）  
> - `modules/mqnic/mqnic_hw.h`（软件与硬件共享的描述符、完成记录、事件记录结构体）

在现代高性能 NIC 与 **RDMA 网卡（RNIC）** 中，支持成千上万条并发队列（TXQ/RXQ 或 RDMA QP/CQ/EQ）是核心挑战之一。如果把每个队列的状态全部放在触发器（Flip-Flop）里，FPGA 资源会迅速耗尽；如果全放在片外 DRAM，延迟又无法满足线速要求。

Corundum 给出了一个极其优雅的教科书级设计：**片上 BRAM/URAM 存全量队列状态 + 分布式 RAM 存少量在途操作（Operation Table）+ 流水线冒险检测**。

---

## 1. 四类队列拓扑关系

Corundum 每个 `mqnic_interface` 内部实例化了 **4 个队列管理器实例**（底层只复用 2 个 RTL 模块：`queue_manager` 和 `cpl_queue_manager`）：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    subgraph H2D["Host → Device (queue_manager)"]
        TXQ["TX Queue Manager<br/>(默认 8,192 队列)"]
        RXQ["RX Queue Manager<br/>(默认 256 队列)"]
    end

    subgraph D2H["Device → Host (cpl_queue_manager)"]
        CQ["Completion Queue Manager<br/>(默认 16,384 队列<br/>TX/RX 共享 CQ 池)"]
        EQ["Event Queue Manager<br/>(默认 32 队列)"]
    end

    IRQ["MSI-X Interrupt<br/>(pcie_msix)"]

    TXQ -- "每个 TXQ 绑定 1 个 CQN" --> CQ
    RXQ -- "每个 RXQ 绑定 1 个 CQN" --> CQ
    CQ -- "Armed 时触发 Event<br/>每个 CQ 绑定 1 个 EQN" --> EQ
    EQ -- "Armed 时触发 IRQ<br/>每个 EQ 绑定 1 个 IRQN" --> IRQ
```

> **与 RDMA 队列模型的高度一致性**：  
> 熟悉 IB/RoCEv2 的读者会立刻发现，这套 `TXQ/RXQ → CQ → EQ → MSI-X` 四级模型，与 Mellanox/NVIDIA ConnectX 系列 RNIC 的 **`SQ/RQ (QP) → CQ → EQ → MSI-X`** 几乎一模一样！差异主要在于：RDMA 还将 SQ 与 RQ 成对封装为 QP 并维护复杂的连接/重传上下文（详见第 06 篇）。

---

## 2. 128-bit 队列状态 RAM 精确位域布局

Corundum 将单条队列的全部元数据压缩在 **128 bit（16 字节）** 内。在 Xilinx UltraScale+ FPGA 上，一块 URAM 是 `72 bit × 4096`，因此 **仅需 2 块 URAM 就能存下 4,096 条队列状态**，扩展到 32,768 条队列也只需 16 块 URAM！

### 2.1 `queue_manager.v`（TXQ / RXQ）128-bit 状态字布局
提取自 `fpga/common/rtl/queue_manager.v:217-224`：

| Bit 范围 | 位宽 | 字段名 | 含义说明 |
| :--- | :--- | :--- | :--- |
| `[15:0]` | 16 | `prod_ptr` | **生产者指针**（由 Host 驱动通过 Doorbell MMIO 更新） |
| `[31:16]` | 16 | `cons_ptr` | **Host 可见消费者指针**（仅在 DMA 读取描述符完成后提交更新） |
| `[47:32]` | 16 | `cpl_queue` | 绑定的完成队列号（CQN） |
| `[51:48]` | 4 | `log_queue_size` | 队列深度对数（`size = 2^log_queue_size`，最大支持 32K~64K 条目） |
| `[53:52]` | 2 | `log_block_size` | **描述符块大小对数**（`1 / 2 / 4 / 8` 个 16B 描述符组成一个 SG 块） |
| `[54]` | 1 | *reserved* | 保留位 |
| `[55]` | 1 | `enable` | 队列使能位（置 0 时拒绝出队请求） |
| `[63:56]` | 8 | `op_index` | 指向 Operation Table 中该队列**最近一次在途操作**的索引 |
| `[75:64]` | 12 | *VF / rsvd* | VF ID 或保留位（因为基地址要求 4KB 对齐，低 12 位恒为 0） |
| `[127:76]` | 52 | `base_addr[63:12]` | 队列 Ring Buffer 在主机内存中的 64-bit DMA 基地址（4KB 页对齐） |

### 2.2 `cpl_queue_manager.v`（CQ / EQ）128-bit 状态字布局
提取自 `fpga/common/rtl/cpl_queue_manager.v:212-220`：

| Bit 范围 | 位宽 | 字段名 | 含义说明 |
| :--- | :--- | :--- | :--- |
| `[15:0]` | 16 | `prod_ptr` | **生产者指针**（由 NIC 硬件在 DMA 写完完成记录后提交更新） |
| `[31:16]` | 16 | `cons_ptr` | **消费者指针**（由 Host 驱动消费完 CQE/EQE 后通过 MMIO 更新） |
| `[47:32]` | 16 | `event` | 对于 CQ 是绑定的 **EQN**；对于 EQ 是绑定的 **IRQN** |
| `[51:48]` | 4 | `log_size` | 队列深度对数 |
| `[52]` | 1 | *reserved* | 保留位 |
| `[53]` | 1 | `continuous` | 连续事件模式标志 |
| `[54]` | 1 | `armed` | **中断/事件武装位（Arm）**：仅当 `armed=1` 时触发一次事件并自动清零（Disarm） |
| `[55]` | 1 | `enable` | 队列使能位 |
| `[63:56]` | 8 | `op_index` | 指向 Operation Table 中最近一次在途入队操作的索引 |
| `[127:76]` | 52 | `base_addr[63:12]` | 4KB 对齐的 Host DMA 基地址 |

---

## 3. 核心难题与精妙解法：三指针 + Operation Table

### 3.1 为什么两指针不够用？
为了跑满 100G PCIe 带宽，NIC 不能“读完 1 个描述符 → 等 PCIe RTT（约 1~2 μs）返回 → 再读下一个”，必须**同时发出多笔并发的 DMA 读请求（In-flight Operations）**。
- 如果在刚发出 DMA Read 时就递增 Host 可见的 `cons_ptr`，驱动可能以为硬件已经读走了该槽位，于是立刻覆盖写入新描述符，造成**数据踩踏**！
- 如果一直等到 DMA Read 返回才推进指针，那么同一条队列在 1 个 PCIe RTT 内就只能发 1 个包，单队列吞吐会暴跌。

### 3.2 Corundum 的三指针 + Operation Table 机制
Corundum 引入了**影子指针（Shadow Pointer）**概念，通过一个小巧的 **Operation Table**（默认 32 项，存放在分布式 RAM/LUTRAM 中，仅跟踪在途操作）实现**乱序完成、顺序提交**：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e3a5f", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "lineColor": "#38bdf8", "textColor": "#f8fafc", "actorBkg": "#1e3a5f", "actorBorder": "#38bdf8", "actorTextColor": "#f8fafc", "actorLineColor": "#60a5fa", "signalColor": "#38bdf8", "signalTextColor": "#f8fafc", "labelBoxBkgColor": "#1e293b", "labelBoxBorderColor": "#38bdf8", "labelTextColor": "#f8fafc", "loopTextColor": "#f8fafc", "noteBkgColor": "#312e81", "noteBorderColor": "#818cf8", "noteTextColor": "#f8fafc"}}}%%
sequenceDiagram
    participant DRV as Host 驱动
    participant QM as queue_manager (BRAM + OpTable)
    participant DF as desc_fetch + PCIe DMA

    DRV->>QM: 1. 写描述符到 Ring[P], MMIO 更新 prod_ptr = P+1 (Doorbell)
    QM-->>QM: 发出 m_axis_doorbell_queue 给调度器
    DF->>QM: 2. Dequeue Request (queue = Q)
    QM->>QM: 查 BRAM + OpTable: 计算 shadow_cons_ptr<br/>若该队列已有在途操作，从 OpTable[op_index].ptr + 1 继续！
    QM->>QM: 在 OpTable[op_tag] 登记: active=1, commit=0, queue=Q, next_ptr=shadow+1<br/>更新 BRAM 中该队列的 op_index = op_tag
    QM->>DF: 3. Dequeue Response (dma_addr, ptr, phase, op_tag)
    Note over QM: 此时 Host 可见 cons_ptr 仍未变化！
    DF->>DF: 4. 发起 PCIe DMA Read 读取 Ring[ptr] 描述符
    DF->>QM: 5. DMA Read 完成后发 Dequeue Commit (op_tag)
    QM->>QM: 置位 OpTable[op_tag].commit = 1 (支持任意乱序 Commit!)
    QM->>QM: 后台 finish 指针按顺序扫描 OpTable:<br/>只有当队头条目 active==1 && commit==1 时才按序退休，<br/>将 next_ptr 写回 BRAM 的 Host 可见 cons_ptr，并清 active=0
```

**这一设计的三大绝妙之处**：
1. **极低硬件开销**：全量数千队列只占几块 URAM；同时在途的描述符操作只需 32 项 LUTRAM 的 `op_table`，解耦了“总队列规模”与“并发度”。
2. **乱序容忍 + 顺序安全**：PCIe 读完成包（CplD）可能乱序返回，`commit` 允许乱序置位；但只有队列头部的 `op_table_finish_ptr_reg` 顺序提交才会更新 `cons_ptr`，绝对保证驱动不会覆写尚未读完的槽位。
3. **BRAM 多拍读延迟的流水线冒险处理**：
   - BRAM/URAM 读需要 `PIPELINE` 拍（默认 3~4 拍），因此 `queue_manager.v` 内部维护了 4 类流水线操作：`axil_write`、`axil_read`、`req`（出队请求）、`commit`（提交写回）。
   - 如果流水线里正在处理队列 `Q` 的写操作，后续对同一队列 `Q` 的请求会通过 `op_*_pipe_hazard` 比较器自动停顿（Stall）直到写回完成，彻底杜绝 **Read-After-Write (RAW) 数据冒险**。

---

## 4. 内存数据结构与无锁轮询机制

提取自 `modules/mqnic/mqnic_hw.h:395-434`：

### 4.1 描述符与 Scatter-Gather 块（`struct mqnic_desc`，16 字节）
```c
struct mqnic_desc {
    __le16 rsvd0;         // 保留
    __le16 tx_csum_cmd;   // bit15: 使能, bit[14:8]: csum_start, bit[7:0]: csum_offset
    __le32 len;           // 本分片字节长度（若 len==0 表示 SG 提前结束）
    __le64 addr;          // 本分片 64-bit Host 物理/IOVA DMA 地址
};
```
- **Descriptor Block（Scatter-Gather 支持）**：一个 Linux `sk_buff` 可能分散在最多 `MQNIC_MAX_FRAGS = 8` 个不连续内存页中。Corundum 通过 `log_block_size` 将 1/2/4/8 个连续的 `mqnic_desc` 合并为一条 Ring Entry（`stride = 16 * 2^log_block_size` 字节）。
- 一次 `desc_fetch` 即可把整块最多 8 个 SG 描述符一并 DMA 读入，`tx_engine` 自动逐片发起 DMA Read 拼接成完整以太网帧（仅首描述符携带 `tx_csum_cmd`）。

### 4.2 完成记录（`struct mqnic_cpl`，32 字节）
```c
struct mqnic_cpl {
    __le16 queue;         // 产生该完成的源 TXQ / RXQ 编号
    __le16 index;         // 对应描述符在源 Ring 中的索引
    __le16 len;           // 实际发送/接收字节数
    __le16 rsvd0;
    __le32 ts_ns;         // 硬件 PTP 时间戳（纳秒部分）
    __le16 ts_s;          // 硬件 PTP 时间戳（秒的低 16 位）
    __le16 rx_csum;       // RX 载荷 16-bit 校验和卸载结果
    __le32 rx_hash;       // RX 32-bit Toeplitz RSS 流哈希值
    __u8   rx_hash_type;  // 哈希类型（IPv4/IPv6/TCP/UDP）
    __u8   port;          // 接收物理端口号
    __u8   rsvd2, rsvd3;
    __le32 rsvd4;
    __le32 phase;         // ★ Phase 翻转位（Ownership Bit）
};
```

### 4.3 事件记录（`struct mqnic_event`，32 字节）
```c
struct mqnic_event {
    __le16 type;          // 事件类型（如 MQNIC_EVENT_TYPE_CPL = 0x0000）
    __le16 source;        // 触发事件的源 CQN
    __le32 rsvd0..rsvd5;
    __le32 phase;         // ★ Phase 翻转位
};
```

### 4.4 `phase` 翻转位（Phase Bit）与 Armed 机制如何优化性能？
1. **无 MMIO 轮询（Phase Bit）**：
   - 环形缓冲区每绕回（Wrap-around）一圈，期望的 `phase` 位（`0` 或 `1`）翻转一次。
   - 初始化时驱动将 CQ/EQ 内存 `memset(..., 1, ...)`，第 0 圈硬件写入 `phase=0`，第 1 圈写入 `phase=1`。
   - 驱动轮询时只需直接读取本地 CPU Cache 中的 `cpl->phase` 是否等于期望值，**无需通过昂贵的 PCIe MMIO 读取硬件 `prod_ptr`**（这与 NVMe、RDMA CQE 的 Owner Bit 设计完全一致！）。
2. **Armed/Disarmed 防中断风暴**：
   - 当 CQ 的 `armed=1` 且有新完成项提交时，CQM 向 EQ 发送 1 个事件并**自动将 `armed` 清零**；后续在驱动处理期间到达的成百上千个包**不再重复发事件/中断**。
   - 驱动在 NAPI `poll()` 批处理完当前所有 CQE 后，才调用 `mqnic_arm_cq()` 重新武装 CQ，实现极佳的中断合并（Interrupt Coalescing）效果。
