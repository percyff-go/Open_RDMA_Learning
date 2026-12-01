# 01. 顶层硬件架构、时钟域与互联总线

> **对应核心源码**：  
> - `fpga/common/rtl/mqnic_core_pcie_us.v`（Xilinx UltraScale/US+ 封装，另有 Intel S10/P-Tile 封装）  
> - `fpga/common/rtl/mqnic_core_pcie.v`（通用 PCIe DMA 与 AXI-Lite/MSI-X 封装）  
> - `fpga/common/rtl/mqnic_core.v`（NIC 核心逻辑：PTP、统计、App Block、多 Interface 聚合）  
> - `fpga/common/rtl/mqnic_interface.v`（单个 OS 网络接口：队列管理、TX/RX 引擎、调度器、FIFO）  
> - `fpga/common/rtl/mqnic_port.v`（物理端口级异步 FIFO 与 L2 流控）

---

## 1. 架构分层总览

Corundum 采用**高度参数化、严格分层解耦**的模块化硬件设计。从主机 PCIe 到物理以太网口（QSFP28/SFP28），整个 FPGA 内部自顶向下分为 **5 个核心层级**：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    subgraph HOST["Host 主机侧"]
        DRV["Linux mqnic 驱动 / 用户态工具"]
        MEM["Host DRAM (Descriptor/CQ/EQ Rings + Packet Buffers)"]
    end

    subgraph FPGA_TOP["FPGA 顶层 (如 fpga/mqnic/Alveo/fpga_100g/rtl/fpga_au200.v)"]
        PCIE_HIP["PCIe Hard IP (Gen3 x16 / Gen4 x8)"]
        MAC_PHY["Ethernet MAC + PHY (CMAC 100G / 10G-25G verilog-ethernet)"]

        subgraph CORE_PCIE["mqnic_core_pcie_us / mqnic_core_pcie"]
            AXIL_M["pcie_axil_master<br/>(BAR0 控制面 / BAR2 App 控制面)"]
            DMA_IF["dma_if_pcie<br/>(Segmented RAM DMA 读写引擎)"]
            MSIX["pcie_msix<br/>(MSI-X 中断发送器)"]

            subgraph CORE["mqnic_core (250 MHz Core Clock Domain)"]
                CTRL_XBAR["AXI-Lite Control Crossbar<br/>(Register Block 链表空间)"]
                DMA_MUX["dma_if_mux<br/>(Ctrl DMA + Data DMA 多路复用)"]
                PTP["mqnic_ptp<br/>(96-bit PHC + Perout)"]
                STATS["stats_collect + stats_counter"]
                APP["mqnic_app_block<br/>(可插拔应用/在网计算/卸载模块)"]

                subgraph IF0["mqnic_interface [0..IF_COUNT-1] (对应 OS eth0...)"]
                    QM["Queue Managers<br/>TXQ / RXQ / CQ / EQ<br/>(BRAM/URAM 状态存储)"]
                    DF_CW["desc_fetch / cpl_write"]
                    SCHED["mqnic_tx_scheduler_block<br/>(RR / RR+TDMA)"]
                    TX_ENG["mqnic_interface_tx<br/>(tx_engine + TX Scratchpad RAM + tx_checksum)"]
                    RX_ENG["mqnic_interface_rx<br/>(rx_engine + RX Scratchpad RAM + rx_hash/csum)"]
                    IF_FIFO["tx_fifo / rx_fifo<br/>(按 Port / TC 拆分与聚合)"]
                    PORT["mqnic_port [0..PORTS_PER_IF-1]<br/>(异步时钟域转换 + mqnic_l2_egress/ingress PFC/LFC)"]
                end
            end
        end
    end

    DRV -- "MMIO (AXI-Lite)" --> PCIE_HIP --> AXIL_M --> CTRL_XBAR
    MEM <-- "PCIe TLP Read/Write" --> PCIE_HIP <-- "TLP" --> DMA_IF <-- "Segmented RAM" --> DMA_MUX
    DMA_MUX <--> IF0
    DMA_MUX <--> APP
    IF0 <--> APP
    IF0 -- "IRQ Req" --> MSIX --> PCIE_HIP
    PORT <--> MAC_PHY
```

---

## 2. 关键层次职责解析

### 2.1 板卡顶层与 PCIe 适配层（`fpga.v` → `mqnic_core_pcie_us.v` → `mqnic_core_pcie.v`）
- **硬件抽象隔离**：不同厂商的 PCIe Hard IP（Xilinx UltraScale/US+ RQ/RC/CQ/CC 接口、Intel Stratix 10/Agilex P-Tile Avalon-ST 接口）在 `mqnic_core_pcie_*` 这一层被统一转换为 Corundum 内部的**通用 TLP 接口（`tlp_data/hdr/valid/ready`）**。
- **三大核心功能块**（在 `mqnic_core_pcie.v` 中实例化）：
  1. **`pcie_axil_master`**：将主机对 BAR0（NIC 控制寄存器）和 BAR2（Application Block 专用控制空间）的 MMIO 读写请求转换为 AXI-Lite 事务。
  2. **`dma_if_pcie`**：核心 PCIe DMA 读写引擎，负责 PCIe TLP 分包（遵循 MPS / MRRS）、Tag 分配与乱序完成重组（`PCIE_TAG_COUNT = 256`）、DMA 完成状态回报。
  3. **`pcie_msix`**：管理 MSI-X 中断表，根据事件队列（EQ）发出的 `irq_index` 生成 PCIe Memory Write TLP 触发主机中断。
- **SoC / 非 PCIe 变体**：仓库中还提供 `mqnic_core_axi.v`，用于 ZynqMP（如 ZCU102/ZCU106/KR260）直接通过 AXI4 主从总线连接 ARM PS 端内存。

### 2.2 核心聚合层（`mqnic_core.v`）
`mqnic_core` 是与 PCIe/AXI 主机总线无关的纯 NIC 核心，内部包含：
- **全局 Register Block 头部**：Firmware ID、Clock Info、Stats、PHC、Interface 列表指针（供驱动自发现）。
- **`mqnic_ptp`（PTP 硬件时钟子系统）**：提供 96-bit（48-bit 秒 + 32-bit 纳秒 + 16-bit 亚纳秒）高精度时间戳，同时驱动物理口打标和 TDMA 调度器。
- **`dma_if_mux`**：将来自各个 `mqnic_interface`（控制 DMA 如描述符/完成记录、数据 DMA 如报文载荷）以及 `mqnic_app_block` 的 DMA 请求统一汇聚到单一的 `dma_if_pcie` 引擎。
- **`irq_rate_limit`**：硬件级中断节流器，防止高吞吐小包场景下产生 MSI-X 中断风暴。
- **`mqnic_app_block`**：通过编译参数 `APP_ENABLE` 启用，作为独立的可插拔扩展槽（详述见 [05_app_block_and_in_network_compute.md](./05_app_block_and_in_network_compute.md)）。
- **板上 DDR / HBM 透传通道**：`mqnic_dram_if.v` 与 AXI4 DDR/HBM 参数（`DDR_ENABLE`, `HBM_ENABLE`）允许向 `mqnic_app_block` 暴露板载大容量内存——这对需要大缓存（如 RDMA 重传缓冲区、大 QP Context 表或片外 MTT 表）的扩展设计极为友好。

### 2.3 多 Interface 与多 Port 解耦拓扑（Corundum 的标志性设计）
传统网卡往往将“一个物理网口”硬绑定到“一套固定队列与 OS 接口”。Corundum 则将 **Interface（逻辑网络接口）** 与 **Port（物理以太网端口）** 解耦：

- 一个 FPGA 可实例化 `IF_COUNT` 个 `mqnic_interface`（每个对应 Linux 里的一个 `net_device`，如 `eth0`, `eth1`）。
- 每个 `mqnic_interface` 下可挂接 `PORTS_PER_IF` 个 `mqnic_port` 和 `SCHED_PER_IF` 个发送调度器。
- **共享队列池**：同一 Interface 下的多个物理端口**共享同一套 TXQ/RXQ/CQ/EQ 队列池**。
  - **TX 侧**：由调度器通过 `m_axis_tx_req_dest` 动态决定某个队列的数据包走哪个物理 Port 与哪个 Traffic Class（TC）。这使流迁移、多路径负载均衡、按流/按端口精细调速无需改动上层驱动。
  - **RX 侧**：多个物理 Port 收到的数据包在 `rx_fifo` 汇聚为单一宽位宽流，经过 RSS 哈希后落入共享 RX 队列池（并在完成记录 `mqnic_cpl.port` 中标记来源端口）。

> **对理解 RDMA 的启示**：现代多口智能网卡/RNIC（如 ConnectX 双口绑定 LAG/ECMP）同样追求**队列资源与物理端口解耦**，以便单个 QP 在多路径/容灾场景下动态切换出端口。

---

## 3. 四大内部互联平面

Corundum 内部严格区分了 4 种总线/平面，各自服务不同带宽与延迟特征的流量：

| 互联平面 | 协议 / 接口形式 | 典型位宽 | 承载内容与设计考量 |
| :--- | :--- | :--- | :--- |
| **1. 控制平面** | **AXI4-Lite** | 地址 16~24 bit<br/>数据 **32 bit** | 驱动对 BAR0/BAR2 的寄存器读写、队列初始化、Doorbell（写 Producer Ptr）、CQ Rearm、PTP 校准。 |
| **2. 包数据平面** | **AXI4-Stream** | 64 / 256 / **512 bit** | NIC 内部报文传输。利用 `tkeep` 指示有效字节，`tid` 携带 TX 队列号或 RX 端口号，`tdest` 携带目标 Port+TC 或 RX 队列号，`tuser` 携带错误标记、TX Tag 或 96-bit PTP 时间戳。 |
| **3. DMA 内存平面** | **Segmented PSDP RAM** + 描述符流 | 2~4 段 × 128/256 bit<br/>总计 **512 bit** | 连接 `dma_if_pcie` 与各客户端的 Scratchpad RAM（`TX_RAM_SIZE=32KB`, `RX_RAM_SIZE=32KB`）。分段设计天然支持**非对齐访问**与**乱序 PCIe Completion 直接按地址落盘**（详述见第 03 篇）。 |
| **4. 通知与事件平面** | **轻量化 AXI-Stream 脉冲** | 仅传 Index/Tag | Doorbell 通知（`queue_manager` → `tx_scheduler`）、CQ 事件（`cpl_queue_manager` → `eq`）、MSI-X 中断请求（`eq` → `irq_rate_limit` → `pcie_msix`）。 |

---

## 4. 时钟域划分与跨时钟域（CDC）策略

100G 网卡要做到既满足线速吞吐，又便于时序收敛，时钟域规划是第一生命线。Corundum 的时钟域划分如下：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    subgraph PCIe_CLK["Core / PCIe Clock Domain (标称 250 MHz)"]
        DMA["PCIe DMA & AXI-Lite"]
        CORE_LOGIC["mqnic_core + mqnic_interface<br/>(QM / Scheduler / TX & RX Engine / IF FIFO)"]
        APP_SYNC["App Block (if / sync 接口)"]
        CORE_LOGIC <--> APP_SYNC
        DMA <--> CORE_LOGIC
    end

    subgraph CDC["mqnic_port 异步边界"]
        ASYNC_TX["Async TX FIFO"]
        ASYNC_RX["Async RX FIFO"]
        ASYNC_CPL["Async TX CPL FIFO"]
        PTP_CDC["ptp_clock_cdc"]
    end

    subgraph MAC_CLK["MAC / PHY Clock Domains (每端口独立)"]
        APP_DIR["App Block (direct 接口)"]
        L2["mqnic_l2_egress / ingress (PFC/LFC)"]
        MAC["10G: 156.25 MHz (64b)<br/>25G: 390.625 MHz (64b)<br/>100G CMAC: 322.265625 MHz (512b)"]
        APP_DIR <--> L2 <--> MAC
    end

    CORE_LOGIC --> ASYNC_TX --> APP_DIR
    APP_DIR --> ASYNC_RX --> CORE_LOGIC
    MAC -- "TX Timestamp + Tag" --> ASYNC_CPL --> CORE_LOGIC
    CORE_LOGIC -- "PHC Time" --> PTP_CDC --> MAC
```

### 关键设计要点
1. **核心逻辑统一跑在 PCIe 用户时钟（标称 250 MHz）**：
   - 在 512-bit 内部数据位宽下，250 MHz 提供 `512 bit × 250 MHz = 128 Gbps` 的内部峰值吞吐，留有约 28% 的裕量来吸收包间开销（Inter-packet gap、元数据、气泡）以稳定跑满 **100 Gbps 线速**。
2. **端口侧异步隔离**：
   - 10G（156.25 MHz）、25G（390.625 MHz）、100G CMAC（322.265625 MHz）的收发时钟与核心时钟完全异步。
   - `mqnic_port` 内部通过异步 FIFO 完成 TX 数据、RX 数据以及 **TX 完成时间戳（`tx_cpl`）** 三个方向的 CDC 转换。
3. **PTP 跨时钟域同步**：
   - 为了在 MAC 侧精准打上与核心 PHC 同步的 96-bit 时间戳，Corundum 在 `fpga/lib/eth/rtl/ptp_clock_cdc.v` 与 `ptp_td_phc.v` / `ptp_td_leaf.v` 中实现了时间分发（Time Distribution）机制，消除跨时钟域打标抖动。

---

## 5. 参数化自描述能力

查看 `mqnic_core_pcie.v` 顶部的 Verilog `parameter` 列表可以看到，以下硬件规格均可在综合期配置，并自动写入只读 Register Block：

| 参数名 | 默认值（100G 常见） | 说明 |
| :--- | :--- | :--- |
| `IF_COUNT` / `PORTS_PER_IF` | `1` / `1` | 逻辑接口数与每接口物理端口数 |
| `TX_QUEUE_INDEX_WIDTH` | `13`（支持 **8,192** 条 TXQ） | 发送队列数 `2^N` |
| `RX_QUEUE_INDEX_WIDTH` | `8`（支持 **256** 条 RXQ） | 接收队列数 `2^N` |
| `CQN_WIDTH` | `14`（支持 **16,384** 条 CQ） | 完成队列数 `2^N` |
| `EQN_WIDTH` | `5`（支持 **32** 条 EQ） | 事件队列数 `2^N` |
| `TX_DESC_TABLE_SIZE` / `RX_DESC_TABLE_SIZE` | `32` / `32` | TX/RX 引擎最大并发在途报文数 |
| `TX_RAM_SIZE` / `RX_RAM_SIZE` | `32768`（32 KB） | 接口级 DMA Scratchpad RAM 容量 |
| `PFC_ENABLE` / `LFC_ENABLE` | `1` / `1` | 是否使能优先级流控（802.1Qbb）与链路流控（802.3x） |
| `APP_ENABLE` | `0`（启用扩展时置 `1`） | 是否实例化自定义 `mqnic_app_block` |
