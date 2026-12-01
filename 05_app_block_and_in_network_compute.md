# 05. Application Block 扩展接口与在网计算/协议卸载底座

> **对应核心源码**：  
> - `docs/source/modules/mqnic_app_block.rst`  
> - `fpga/app/template/rtl/mqnic_app_block.v`  
> - `fpga/app/dma_bench/`（演示如何在 App Block 中独立发起高速 PCIe DMA 读写）  
> - `fpga/common/rtl/mqnic_core.v`

Corundum 不仅是一张标准以太网网卡，还被设计为**在网计算（In-Network Compute）与硬件协议卸载平台**。其核心扩展点就是实例化在 `mqnic_core` 中的可插拔模块 **`mqnic_app_block`**（通过 `APP_ENABLE=1` 启用）。这也是学术界和工业界在 Corundum 之上外挂 **RoCEv2/RDMA 引擎、硬件 TLS/IPsec、在网聚合（AllReduce）或 KV Cache** 的标准入口。

---

## 1. `mqnic_app_block` 的九大接口全景

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart TB
    HOST["Host 驱动 / Auxiliary Driver"] -- "BAR2: s_axil_app_ctrl" --> APP["mqnic_app_block<br/>(用户自定义卸载/RDMA逻辑)"]
    APP -- "m_axil_ctrl<br/>(访问 NIC 内部寄存器)" --> NIC_CTRL["mqnic_core 控制空间"]

    APP <-- "独立 Ctrl/Data DMA 描述符 + Segmented RAM" --> DMA["dma_if_mux → dma_if_pcie<br/>(直读/直写 Host 内存!)"]
    APP <-- "AXI4 DDR / HBM 接口" --> DRAM["板载 DDR4 / HBM2"]
    PTP["mqnic_ptp"] -- "96-bit PHC 时间戳" --> APP
    APP -- "m_axis_stat" --> STATS["stats_collect"]

    subgraph STREAM_HOOKS["三级网络数据面流式钩子 (TX / RX / TX_CPL)"]
        H1["Level 3: *_axis_if_*<br/>接口聚合级 (Core 250MHz, 含 tid/tdest 队列信息)"]
        H2["Level 2: *_axis_sync_*<br/>每端口同步级 (Core 250MHz, 在 IF FIFO 之后)"]
        H3["Level 1: *_axis_direct_*<br/>MAC 直连级 (MAC 时钟域, 最低延迟)"]
    end

    APP <--> H1
    APP <--> H2
    APP <--> H3
```

| 接口类别 | 信号前缀 | 开关参数 | 关键能力与用途 |
| :--- | :--- | :--- | :--- |
| **1. 专用主机控制 BAR** | `s_axil_app_ctrl_*` | 始终开启（默认 BAR2） | 供主机侧专属驱动（或用户态 mmap）直接读写 App 内部寄存器、配置表项、敲写自定义 Doorbell。 |
| **2. 反向控制 NIC** | `m_axil_ctrl_*` | `APP_CTRL_ENABLE` | 允许 App 硬件主动读写 NIC 自身寄存器（如动态调整调度器、队列映射）。 |
| **3. 独立高速 DMA 通道** | `*_axis_ctrl/data_dma_*` + `*_dma_ram_*` | `APP_DMA_ENABLE` | App 可以**绕过标准 Linux netdev 队列**，直接向 `dma_if_pcie` 发起任意主机物理地址的 DMA Read/Write——这是实现 **RDMA 单边 WRITE/READ 零拷贝直写/直读主机内存**的物理前提！ |
| **4. 板上大容量内存** | `m_axi_ddr_*` / `m_axi_hbm_*` | `DDR_ENABLE` / `HBM_ENABLE` | 访问数 GB~数十 GB 的片外 DDR4/HBM2，用于存放大型状态表（如海量 QP Context、页表 MTT、重传缓存）。 |
| **5. 接口级流钩子** | `s/m_axis_if_tx/rx/tx_cpl_*` | `APP_AXIS_IF_ENABLE` | 位于 `mqnic_interface` 与 `tx_fifo/rx_fifo` 之间，Core 250 MHz 同步，携带 `tid`/`tdest`（可见 TXQ 号、并可改写 RX 目标队列号做硬件分流）。 |
| **6. 端口同步级流钩子** | `s/m_axis_sync_tx/rx/tx_cpl_*` | `APP_AXIS_SYNC_ENABLE` | 位于 `tx_fifo/rx_fifo` 与跨时钟域 Async FIFO 之间，Core 250 MHz 同步，按物理端口拆分，支持流注入与剥离。 |
| **7. MAC 直连级流钩子** | `s/m_axis_direct_tx/rx/tx_cpl_*` | `APP_AXIS_DIRECT_ENABLE` | 位于 Async FIFO 与 `mqnic_l2_egress/ingress` 之间，跑在 **MAC 原生时钟域**，延迟最低（纳秒级直通），适合超低延迟金融/硬件流表过滤。 |
| **8. PTP 精准时间** | `ptp_ts_*` | `PTP_TS_ENABLE` | 获取全局 96-bit 纳秒时间，支撑超时重传定时器、拥塞控制（如 DCQCN/TIMELY RTT 测量）。 |
| **9. 统计/GPIO/JTAG** | `m_axis_stat_*`, `gpio_*` | `APP_STAT_ENABLE` | 将自定义事件计数接入统一硬件统计框架。 |

---

## 2. 三级数据流钩子如何选型？

数据包从 Host 发出到 MAC 离开，以及从 MAC 收到进入 Host，按顺序穿过全部三级钩子（未启用的层级由综合工具自动短路直连，零开销）：

```text
[TX 方向]
Host DMA → mqnic_interface_tx → tx_checksum → [if_tx] → tx_fifo(按Port/TC) → [sync_tx] → Async FIFO → [direct_tx] → mqnic_l2_egress(PFC) → MAC

[RX 方向]
MAC → mqnic_l2_ingress(PFC) → [direct_rx] → Async FIFO → [sync_rx] → rx_fifo → [if_rx] → rx_hash/csum → mqnic_interface_rx → Host DMA
```

**选型经验法则**：
- **做 RoCEv2 / RDMA 协议卸载引擎**：优先挂在 **`sync`（或 `if`）层级**！
  - 原因 1：运行在统一的 **250 MHz Core 时钟域**，与 App 侧的 PCIe DMA 接口、AXI-Lite 控制面同频同源，**无需再做复杂的跨时钟域（CDC）**。
  - 原因 2：位于 `mqnic_l2_egress/ingress`（PFC）内侧，可以无缝复用 Corundum 原生的 **L2 PFC 暂停帧与多 TC 队列反压**。
  - 原因 3：RX 侧可以在 `sync_rx` 识别出 `EtherType=IPv4/IPv6 + UDP dst_port=4791 (RoCEv2)` 的报文直接**劫持分流**到 RDMA 硬件引擎（通过独立 `APP_DMA` 通道直写主机内存），而把普通 TCP/ARP/ICMP/控制报文原样放行给原有 Linux `netdev` 协议栈——实现完美的 **Ethernet + RoCEv2 双模共存**！
- **做超低延迟 L1/L2 转发、触发器或硬件过滤**：优先挂在 **`direct` 层级**，跳过 Async FIFO 和 Interface FIFO 的排队延迟。
- **做与 Linux 队列强绑定的分流（Flow Steering）**：优先挂在 **`if` 层级**，可直接读取/修改 `tdest` 指定报文落入哪个内核 RX 队列。

---

## 3. 软件侧如何对接 `mqnic_app_block`？

Corundum 在硬件和 Linux 驱动两侧已经铺平了软件对接路径：
1. **硬件声明**：在 `mqnic_core` 中配置非零 `APP_ID`（如 `32'h12340001`），Register Block 链表自动挂载 `MQNIC_RB_APP_INFO_TYPE (0x0000C005)`。
2. **驱动暴露**：`modules/mqnic/mqnic_main.c` 检测到有效 `APP_ID` 后：
   - 将 PCIe **BAR2** 映射为 `mdev->app_hw_addr`。
   - 通过 Linux **`auxiliary_bus`** 注册一个名为 `mqnic.app_<id>` 的子设备。
3. **独立驱动加载**：开发者只需编写一个独立的内核模块（如 `mqnic_rdma.ko`），注册 `auxiliary_driver` 匹配该子设备，即可接管 BAR2 控制面、分配用户态 UAR 门铃页，并与标准 `netdev` 共存于同一张 PCIe 物理网卡上。
