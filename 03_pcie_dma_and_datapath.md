# 03. PCIe DMA 引擎、Segmented RAM 与端到端收发数据通路

> **对应核心源码**：  
> - `fpga/lib/pcie/rtl/dma_if_pcie.v`、`dma_if_pcie_rd.v`、`dma_if_pcie_wr.v`、`dma_psdpram.v`  
> - `fpga/common/rtl/desc_fetch.v`、`cpl_write.v`、`tx_engine.v`、`rx_engine.v`  
> - `fpga/common/rtl/mqnic_interface_tx.v`、`mqnic_interface_rx.v`、`tx_scheduler_rr.v`、`tdma_scheduler.v`  
> - `fpga/common/rtl/tx_checksum.v`、`rx_hash.v`、`rx_checksum.v`、`mqnic_l2_egress.v`、`mqnic_l2_ingress.v`  
> - `docs/source/operations.rst`

---

## 1. Corundum 自研 PCIe DMA 与 Segmented RAM 架构

很多新手会疑惑：为什么 Corundum 不直接用 Xilinx XDMA / QDMA，而是自己写了一套 `dma_if_pcie` + **分段伪双口 RAM（Segmented PSDP RAM）**？

### 1.1 传统 AXI-Stream DMA 的痛点
在 PCIe Gen3 x16 / Gen4 x8（100 Gbps）下：
1. **PCIe Read Completion（CplD）天然乱序**：主机 Root Complex 返回多个读请求（不同 Tag）的数据包顺序不可预测，甚至同一笔读请求的多个 RCB 分片也会与其他请求交织。若直接输出为 AXI-Stream，硬件需要庞大的重排序缓冲（Reorder Buffer）。
2. **非对齐字节偏移**：主机侧 `sk_buff` 的每个 Scatter-Gather 分片可能从任意字节地址开始（非 64B 对齐），需要复杂的移位拼接（Barrel Shifter）。

### 1.2 Segmented PSDP RAM 的巧妙解法
Corundum 把 DMA 交互抽象为**“描述符流 + 共享分段片上 Scratchpad RAM”**：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    subgraph PCIE_DMA["dma_if_pcie (PCIe 侧)"]
        RD["dma_if_pcie_rd<br/>拆 MRRS 发 MRd TLP<br/>收乱序 CplD 直接按地址写入 RAM"]
        WR["dma_if_pcie_wr<br/>从 RAM 读出数据<br/>拆 MPS 发 MWr TLP"]
    end

    subgraph SRAM["Segmented PSDP RAM (如 2~4 段 × 256-bit)"]
        SEG0["Bank 0 (BRAM/URAM)"]
        SEG1["Bank 1 (BRAM/URAM)"]
    end

    subgraph CLIENT["NIC 客户端 (tx_engine / rx_engine / desc_fetch / cpl_write)"]
        SRC["dma_client_axis_source<br/>从 RAM 连续读出 → AXI-Stream"]
        SINK["dma_client_axis_sink<br/>从 AXI-Stream 写入 → RAM"]
    end

    RD -- "分段写 (addr + byte_enable)" --> SRAM
    SRAM -- "分段读 (addr)" --> WR
    SRAM <--> CLIENT
```

- **天然吸收乱序**：`dma_if_pcie_rd` 收到任何一个乱序的 CplD 时，直接根据其 Tag 查出目标 `ram_addr + offset`，原地写入对应的 Scratchpad RAM 槽位，**零重排序开销**！等所有 CplD 收齐后，向客户端吐出一个 `dma_read_desc_status` 完成脉冲即可。
- **任意非对齐零停顿拼接**：RAM 被横向切分为 `RAM_SEG_COUNT` 个独立寻址的 Bank（如 2 段或 4 段），每个 Bank 拥有独立地址线和字节使能（`be`）。因此哪怕一次读写跨越了宽总线边界，只需对不同 Bank 给出 `addr` 和 `addr+1`，**单拍即可完成任意字节对齐的读写**！
- **控制/数据通道分离**：每个 `mqnic_interface` 有独立的 **Control DMA**（服务 `desc_fetch` 与 `cpl_write`）和 **Data DMA**（服务 TX/RX 报文载荷），避免大数据包长时间阻塞高优先级的描述符/完成队列访问。

---

## 2. 发送（TX）端到端完整数据通路

对照 `docs/source/operations.rst` 与 `tx_engine.v` / `mqnic_tx.c`，一笔数据包从 Linux 内核到网线发出再回收的完整生命周期共经历 **7 个阶段**：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e3a5f", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "lineColor": "#38bdf8", "textColor": "#f8fafc", "actorBkg": "#1e3a5f", "actorBorder": "#38bdf8", "actorTextColor": "#f8fafc", "actorLineColor": "#60a5fa", "signalColor": "#38bdf8", "signalTextColor": "#f8fafc", "labelBoxBkgColor": "#1e293b", "labelBoxBorderColor": "#38bdf8", "labelTextColor": "#f8fafc", "loopTextColor": "#f8fafc", "noteBkgColor": "#312e81", "noteBorderColor": "#818cf8", "noteTextColor": "#f8fafc"}}}%%
sequenceDiagram
    participant OS as Linux 内核 / mqnic_tx.c
    participant QM as TX queue_manager
    participant SCH as tx_scheduler_rr
    participant TXE as tx_engine + desc_fetch
    participant DMA as dma_if_pcie + TX RAM
    participant PIPE as TX Datapath + App + MAC
    participant CQM as CQ / EQ / MSI-X

    OS->>OS: 1. mqnic_start_xmit() 映射 skb SG 分片<br/>写入 Ring 描述符块 (1~8 个 mqnic_desc)
    OS->>QM: 2. MMIO 写 prod_ptr (Doorbell)
    QM->>SCH: 3. 触发 Doorbell 事件 (queue_idx)
    SCH->>TXE: 4. 轮询/TDMA 调度，发出 tx_req (queue, tag, dest=port+TC)
    TXE->>QM: 5. 经 desc_fetch 发起 dequeue_req，拿到描述符 DMA 地址 + op_tag
    TXE->>DMA: 6. Control DMA Read 读描述符块 → 完成后 commit 更新 TXQ cons_ptr
    TXE->>DMA: 7. 按 SG 分片逐一发 Data DMA Read，将载荷搬入 TX Scratchpad RAM
    TXE->>PIPE: 8. 载荷全部就绪后，dma_client_axis_source 读出成 AXI-Stream<br/>同时下发 tx_csum_cmd
    PIPE->>PIPE: 9. tx_checksum → App(if) → tx_fifo(按 Port/TC) → App(sync)<br/>→ Async FIFO → App(direct) → mqnic_l2_egress(PFC) → MAC 发出并打 PTP 时间戳
    PIPE->>TXE: 10. MAC 回传 tx_cpl (TX_TAG + 96-bit PTP TS)
    TXE->>CQM: 11. 构造 32B mqnic_cpl → cpl_write → Control DMA Write 写 Host CQ
    CQM->>CQM: 12. 若 CQ armed → 写 Event 到 Host EQ → 若 EQ armed → 发 MSI-X 中断
    CQM->>OS: 13. mqnic_irq_handler → EQ → NAPI mqnic_poll_tx_cq()<br/>unmap & 释放 skb，更新 CQ cons_ptr，重新 Arm CQ/EQ
```

### `tx_engine.v` 内部流水线表（Descriptor Table）揭秘
查看 `fpga/common/rtl/tx_engine.v:294-350`，`tx_engine` 内部维护了一张容量为 `DESC_TABLE_SIZE`（默认 32）的环形操作表，用多个独立推进指针并行驱动 6 个流水阶段：
1. **`desc_table_start_ptr`**：接收调度器的 `tx_req`，分配表项，发 `desc_req` 给 `desc_fetch`。
2. **Dequeue & Fetch 阶段**：收到 `desc_req_status`（获取 `queue_ptr`, `cpl_queue`）以及流式到达的 SG 描述符；分配 TX Scratchpad RAM 空间（`buf_wr_ptr`），为每个非零长度的 SG 分片发起 `m_axis_dma_read_desc`，并用 `read_count_start / read_count_finish` 计数追踪多片 DMA 完成。
3. **`desc_table_tx_start_ptr`**：当所有 SG 分片的数据都已落入 TX RAM（`data_fetched=1`），立即向 `dma_client_axis_source` 发出 `m_axis_tx_desc`，并向 `tx_checksum` 发出 `m_axis_tx_csum_cmd`。
4. **TX DMA 完成 & MAC 发送完成**：分两个异步确认——`tx_dma_finish`（数据已从 Scratchpad RAM 读完，可立刻释放 RAM 空间 `buf_rd_ptr`！）与 `tx_finish`（MAC 返回 `s_axis_tx_cpl_ts` 硬件发送时间戳）。
5. **`desc_table_cpl_enqueue_start_ptr`**：向 `cpl_write` 提交 32B 完成记录（含时间戳、`queue`、`queue_ptr`、`len`）。
6. **`desc_table_finish_ptr`**：等待 `cpl_write` 完成，释放该表项。

---

## 3. 接收（RX）端到端完整数据通路

接收方向驱动首先在 `mqnic_open_rx_ring()` → `mqnic_refill_rx_buffers()` 中预先分配好主机内存页（`dev_alloc_pages`）并填满 RX 描述符环，再写 RXQ `prod_ptr` 通知硬件。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e3a5f", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "lineColor": "#38bdf8", "textColor": "#f8fafc", "actorBkg": "#1e3a5f", "actorBorder": "#38bdf8", "actorTextColor": "#f8fafc", "actorLineColor": "#60a5fa", "signalColor": "#38bdf8", "signalTextColor": "#f8fafc", "labelBoxBkgColor": "#1e293b", "labelBoxBorderColor": "#38bdf8", "labelTextColor": "#f8fafc", "loopTextColor": "#f8fafc", "noteBkgColor": "#312e81", "noteBorderColor": "#818cf8", "noteTextColor": "#f8fafc"}}}%%
sequenceDiagram
    participant MAC as Ethernet MAC + PHY
    participant L2 as mqnic_l2_ingress (PFC) + Async FIFO
    participant ING as mqnic_ingress (rx_hash + rx_checksum)
    participant RXE as rx_engine + RX RAM
    participant DF as desc_fetch + RX QM
    participant DMA as dma_if_pcie_wr
    participant OS as Host CQ/EQ/NAPI (mqnic_rx.c)

    MAC->>L2: 1. 收到以太网帧，在 tuser 附带 96-bit PTP 接收时间戳
    L2->>L2: 2. 剥离并响应 IEEE 802.3x LFC / 802.1Qbb PFC 暂停帧<br/>经过 App(direct) → Async FIFO → App(sync) → rx_fifo → App(if)
    L2->>ING: 3. 汇聚进入接口级接收流水线
    ING->>ING: 4. 并行计算:<br/>- rx_hash: 解析 IPv4/IPv6 + TCP/UDP 计算 32-bit Toeplitz 哈希<br/>- rx_checksum: 计算载荷 16-bit 校验和
    ING->>RXE: 5. 报文经 dma_client_axis_sink 写入 RX Scratchpad RAM<br/>同时查 RSS Indirection Table (rx_queue_map) 选定目标 RXQ
    RXE->>DF: 6. 向目标 RXQ 发起 desc_req，DMA Read 取回预分配的 RX 描述符（支持 SG）
    RXE->>DMA: 7. 发起 Data DMA Write，将报文从 RX Scratchpad RAM 写入 Host 内存页
    RXE->>OS: 8. 写 32B mqnic_cpl（含 len, ts, rx_hash, rx_csum, port）到 CQ → EQ → MSI-X
    OS->>OS: 9. NAPI mqnic_poll_rx_cq() 构造 sk_buff 上交内核协议栈<br/>并调用 mqnic_refill_rx_buffers() 补充新页写回 RXQ prod_ptr
```

### RX 关键卸载模块细节
- **流哈希与 RSS 队列映射（`rx_hash.v` + `mqnic_rx_queue_map.v`）**：
  - 支持解析 Ethernet + IPv4/IPv6 + TCP/UDP 五元组/二元组，使用硬件 Toeplitz 算法生成 32-bit `rx_hash`。
  - 通过可编程间接表（Indirection Table，`RX_INDIR_TBL_ADDR_WIDTH`）与 `rss_mask` / `app_mask`，把流量均匀打散到多个 RXQ（对应不同 CPU 核心的 NAPI 实例），甚至允许 `mqnic_app_block` 通过 `tdest` **强制指定包落入特定 RXQ**（流导向/Flow Steering）！
- **L2 硬件流控（`mqnic_l2_egress.v` & `mqnic_l2_ingress.v`）**：
  - 当 `MAC_CTRL_ENABLE` 和 `PFC_ENABLE` 开启时，硬件原生解析 `EtherType = 0x8808`、`Opcode = 0x0101` 的 **IEEE 802.1Qbb PFC 帧**（8 个优先级独立反压 `rx_pfc_req[7:0]`）和 `Opcode = 0x0001` 的 LFC 帧。
  - 这对应 `tx_fifo` 中按 **Port × Traffic Class** 拆分的队列，实现单个优先级反压而不阻塞其他优先级——这正是 **RoCEv2 无损以太网的链路层基石**！

---

## 4. 发送调度子系统（RR 与高精度 TDMA）

Corundum 将“决定什么时候发哪条队列”完全抽离成独立可替换的调度模块：

1. **基础轮询调度器（`tx_scheduler_rr.v`）**：
   - 内部用一块 16-bit 宽的 `queue_ram[QUEUE_COUNT-1:0]` 记录每条队列的 `enable`、`active`（收到 Doorbell 且未空）、`scheduled`（已在就绪 FIFO 中）状态。
   - 当队列收到 Doorbell 时被推入就绪 FIFO；调度器按 Round-Robin 弹出队列号发出 `tx_req`。
   - 如果 `tx_engine` 回报队列已空（`status_len == 0`），清除 `active`；否则重新放回就绪 FIFO 尾部，实现公平轮询。
   - 同样具备 `OP_TABLE_SIZE`（默认 32）并发在途追踪，避免同一队列或流水线发生竞争。
2. **高精度 TDMA 调度器（`mqnic_tx_scheduler_block_rr_tdma.v` + `tdma_scheduler.v` + `tx_scheduler_ctrl_tdma.v`）**：
   - 直接读取 `mqnic_ptp` 的 96-bit 纳秒级时钟，将时间周期划分为若干微秒级时隙（Timeslot）。
   - 每个时隙开始时，硬件自动通过 `s_axis_sched_ctrl_queue / enable` 精确开关特定队列的发送权限，实现**亚微秒级时间门控调度（Time-Aware Shaping / 光交换机同步调度）**。
   - **RDMA 延伸思考**：这套 `s_axis_sched_ctrl` 动态门控接口，稍加改造即可作为 **RoCEv2 DCQCN 的每流/每 QP 速率限制器（Rate Limiter / Pacer）** 使用！
