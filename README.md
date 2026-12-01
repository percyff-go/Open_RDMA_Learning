# Corundum-RDMA 与 RoCEv2 网卡架构详尽知识库

> **参考源码仓库**：[`LOVEFUNDREAM/corundum-RDMA-`](https://github.com/LOVEFUNDREAM/corundum-RDMA-) · [`fpgasystems/fpga-network-stack`](https://github.com/fpgasystems/fpga-network-stack) · [`Gabriele-bot/100G-verilog-RoCEv2-lite`](https://github.com/Gabriele-bot/100G-verilog-RoCEv2-lite) · [`open-rdma/open-rdma-rtl`](https://github.com/open-rdma/open-rdma-rtl)  
> **来源**：`https://github.com/LOVEFUNDREAM/corundum-RDMA-`（commit `1ca0151`）

---

## 0. 重要源码查证说明（必读）

在深入学习之前，首先明确一个通过对源码与 Git 历史核验得到的**关键事实**：

| 检查项 | 查证结果 |
| :--- | :--- |
| **仓库性质** | `LOVEFUNDREAM/corundum-RDMA-` 是 `corundum/corundum` 的 **Fork**（截至 `1ca0151` 节点，与上游 `ahead_by: 0`，无额外提交）。 |
| **实际功能定位** | **原版 Corundum 100G 开源 FPGA 以太网 NIC 与在网计算平台**（支持 10G/25G/100G Ethernet、PCIe Gen3/4 DMA、数千硬件队列、PTP 硬件时钟、TDMA 调度、LFC/PFC 流控、Linux `mqnic` 驱动）。 |
| **是否内置 RoCEv2/RDMA 协议栈** | **否**。仓库中不含 BTH/RETH/AETH/ICRC 协议解析、QP 状态机、MR/MPT/MTT 内存保护与地址转换、`rdma-core`/Verbs 驱动实现。 |
| **学习 RDMA 架构的价值** | **极高**。Corundum 完整实现了现代 RDMA 网卡（RNIC）最核心的**底层通用硬件基座**：大规模 BRAM/URAM 多队列管理（SQ/RQ/CQ/EQ）、Doorbell 机制、高性能分段 RAM PCIe DMA 引擎、无损以太网基础（IEEE 802.1Qbb PFC）、以及专门用于协议卸载的 **`mqnic_app_block` 插件架构**。很多开源/学术 FPGA RoCEv2 网卡（如 `verilog-roce` 集成方案、RecoNIC 等）正是以 Corundum 或同类架构作为底座演进而来。 |

因此，本知识库采取 **“双轨深度剖析”** 策略：
1. **源码级精讲 Corundum NIC 架构**（第 01~05 篇）：100% 立足于本仓库真实 RTL、Linux 驱动与测试代码，彻底吃透高性能 100G FPGA 网卡的数据面、控制面、多队列与 DMA 机制。
2. **体系化映射 RDMA / RoCEv2 网卡架构**（第 06~07 篇）：以 Corundum 为基准坐标系，逐一拆解**从普通以太网 NIC 演进为完整 RoCEv2 RNIC 所需的 7 大核心硬件与软件子系统**，并提供真实的开源 FPGA RDMA 项目对照索引。

---

## 1. 知识库文档导航

| 文档 | 主题 | 核心内容与学习收获 |
| :--- | :--- | :--- |
| [01_overall_architecture.md](./01_overall_architecture.md) | **顶层硬件架构、时钟域与互联总线** | 完整模块层次树、四大互联平面（AXI-Lite / AXI-Stream / Segmented RAM / MSI-X）、多 Interface/Port 解耦拓扑、时钟域与 CDC 设计。 |
| [02_queue_and_memory_architecture.md](./02_queue_and_memory_architecture.md) | **多队列引擎、BRAM/URAM 存储与三指针流水线** | 128-bit Queue State 位域拆解、三指针（Prod/Cons/Shadow）+ Operation Table 乱序提交机制、Scatter-Gather 描述符块、CQ Armed 与 Phase 翻转无锁轮询。 |
| [03_pcie_dma_and_datapath.md](./03_pcie_dma_and_datapath.md) | **PCIe DMA 引擎与端到端收发数据通路** | Segmented PSDP RAM DMA 架构、TX 端到端全链路（软件→Doorbell→调度器→取描述符→DMA 读→发包→打标→CQ/EQ/NAPI）、RX 端到端全链路（收包→RSS 哈希→写盘→CQ/EQ）、RR 与 TDMA 调度器。 |
| [04_linux_driver_and_control_plane.md](./04_linux_driver_and_control_plane.md) | **Linux 驱动、Register Block 自发现与仿真验证** | Register Block 链表自描述协议、驱动对象模型、命令式 MMIO 防 RMW 竞争、中断与 NAPI、Auxiliary Bus 扩展机制、Cocotb 全系统仿真架构。 |
| [05_app_block_and_in_network_compute.md](./05_app_block_and_in_network_compute.md) | **Application Block 扩展接口与在网计算底座** | `mqnic_app_block` 九大接口全景、三级流式钩子（`direct`/`sync`/`if`）延迟对比、独立 DMA/BAR/DDR/HBM 访问，如何在 Corundum 上外挂硬件卸载引擎。 |
| [06_from_corundum_to_rdma_rocev2.md](./06_from_corundum_to_rdma_rocev2.md) | **核心专题：从 Corundum 演进到完整 RoCEv2/RDMA 网卡** | 传统 NIC vs RNIC 本质差异、Corundum 能力复用矩阵、RoCEv2 报头格式、缺失的 7 大核心子系统（QPC/WQE/MR-MPT-MTT/BTH-ICRC/RC 重传/DCQCN-PFC/Kernel Bypass）、两条改造路线与开源 FPGA RDMA 项目导航。 |
| [07_glossary_and_source_index.md](./07_glossary_and_source_index.md) | **核心术语表、寄存器速查与源码导读索引** | NIC + RoCEv2 完整术语中英对照表、四大开源仓库核心源码文件逐一索引、关键参数与寄存器偏移速查。 |
| [08_rocev2_rtl_protocol_stack_fpga_network_stack.md](./08_rocev2_rtl_protocol_stack_fpga_network_stack.md) | **全双工 100G RoCEv2 协议栈源码精讲（ETHZ `fpga-network-stack`）** | 实仓精讲双向 100G RoCEv2 硬件流水线：ICRC `0xdebb20e3` 预置初值、四大 BRAM 表（`state_table`/`msn_table`/`conn_table`/`transport_timer`）、`rx_ibh_fsm` 失序/去重、RDMA READ 自动拆分与零拷贝链表 Go-Back-N 重传。 |
| [09_rocev2_systemverilog_icrc_dcqcn_cm.md](./09_rocev2_systemverilog_icrc_dcqcn_cm.md) | **纯 SystemVerilog 100G/400G RoCEv2 硬件实现（`100G-verilog-RoCEv2-lite`）** | 实仓精讲对接商用 `mlx5` 网卡的纯 SV RTL：IPv4 264-bit ICRC 掩码与双路对齐插入、10-bit 定点硬件 **DCQCN** 拥塞控制电路、32 档 RNR 定时器、URAM/HBM 重传缓存、UDP 硬件 CM 及挂载入 Corundum 方案。 |
| [10_open_rdma_modern_rnic_architecture.md](./10_open_rdma_modern_rnic_architecture.md) | **新一代多路径/乱序开源 RNIC 架构精讲（`open-rdma-rtl`）** | 实仓精讲 M0–M11 模块化现代 RNIC：`MrTable`/`PgtTable`（MTT）跨页地址翻译、`EvPathManager` 多路径 ECMP 绕行、M6 **16-bit 乱序 SACK 位图**、M8 有序退休水位线与 Ordered Flag、M9–M11 软硬协同选择重传 + 四仓横向终极对比。 |

---

## 2. 推荐学习路线

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    A["01 顶层硬件架构<br/>建立全局视图"] --> B["02 多队列引擎<br/>理解 SQ/RQ/CQ/EQ 底座"]
    B --> C["03 PCIe DMA 与数据通路<br/>打通 TX/RX 全链路"]
    C --> D["04 Linux 驱动与控制面<br/>理解软硬件契约"]
    D --> E["05 App Block 扩展架构<br/>看懂卸载引擎挂载点"]
    E --> F["06 演进到 RoCEv2/RDMA<br/>补齐 7 大 RNIC 核心模块"]
    F --> H["08 全双工 RoCEv2 协议栈<br/>fpga-network-stack 源码"]
    H --> I["09 纯 SV ICRC 与 DCQCN<br/>100G-verilog-RoCEv2-lite 源码"]
    I --> J["10 新一代多路径乱序 RNIC<br/>open-rdma-rtl 源码"]
    J --> G["07 术语表与源码索引<br/>随时查阅对照"]
```

- **如果你是初次接触 RDMA 与高性能网卡**：建议按 `01 → 02 → 03 → 06` 的顺序精读，先建立“队列 + DMA + 数据流”直觉，再对照第 06 篇看 RDMA 如何通过单边语义、内核旁路和硬件协议卸载彻底改变这套链路。
- **如果你是 FPGA / RTL 工程师**：重点精读 `01 → 02 → 03 → 05 → 06`，特别是 `queue_manager.v` 的流水线冲突处理、`tx_engine.v`/`rx_engine.v` 的在途操作表（Descriptor Table）、以及 `dma_psdpram` 分段内存模型。
- **如果你是 Linux 驱动 / 系统软件工程师**：重点精读 `02 → 04 → 06`，对照 `modules/mqnic/` 源码理解 Register Block 发现、Doorbell/Phase 位无锁交互，再对比 `rdma-core` / `ib_uverbs` 的 UAR 门铃直通机制。

---

## 3. 四大开源参考仓库目录速查

```text
Open_RDMA/
├── corundum-RDMA-/               # ★ 原版 Corundum 100G NIC 底座（Verilog + Linux 驱动 + Cocotb）
│   ├── fpga/common/rtl/          # 核心 NIC RTL（mqnic_core, queue_manager, tx/rx_engine 等）
│   ├── fpga/lib/pcie/ & eth/     # Segmented RAM DMA、10G/25G/100G MAC、LFC/PFC
│   ├── fpga/app/template/        # mqnic_app_block 插件开发模板
│   └── modules/mqnic/            # Linux 内核驱动
├── fpga-network-stack\           # ★ ETHZ 全双工 100G RoCEv2 硬件协议栈（C++/HLS）
│   ├── hls/rocev2/ & crc/        # 顶层 RoCEv2 + ICRC 掩码/校验引擎
│   └── hls/ib_transport_protocol/# BTH/RETH/AETH FSM、state/msn/conn 表、Go-Back-N 重传与定时器
├── 100G-verilog-RoCEv2-lite\     # ★ CERN 纯 SystemVerilog 100G/400G RoCEv2（实测互通 mlx5）
│   ├── rtl/icrc_insert/          # IPv4+UDP+BTH 264-bit ICRC 掩码与双路流水插入
│   ├── rtl/utils/RoCE_dcqcn.sv   # 10-bit 定点硬件 DCQCN 拥塞控制电路
│   └── rtl/tx_engine/ & rx_engine/ & qp_state/ & connection_manager/
├── open-rdma-rtl\                # ★ OpenRDMA-flow 新一代多路径/乱序 RNIC（BSV + Cocotb）
│   ├── m0_doorbell_analysis/     # Doorbell、Slot/MR 权限校验与 PGT(MTT) 页表翻译
│   ├── m1_~m3_/                  # DMA Compactor、PMTU 切片、EV 多路径 ECMP 调度器
│   ├── m4_~m8_/                  # 4-Lane RX、16-bit 乱序 SACK 位图、有序退休与 Ordered Flag
│   └── m9_~m11_/ & retx_runtime/ # 软硬件协同选择重传（Scoreboard / Report / Retry）
└── knowledge_base\               # 本知识库（README + 01~10 共 11 篇专题文档）
```
