# 07. 核心术语表、寄存器速查与源码导读索引

本篇作为日常查表手册，汇总了阅读 Corundum 源码与学习 RDMA / RoCEv2 架构时的所有高频缩写、核心寄存器与源码文件地图。

---

## 1. NIC 与 RDMA / RoCEv2 核心术语速查表

### 1.1 通用高性能 NIC 与 PCIe 术语（Corundum 源码高频）

| 缩写 | 英文全称 | 中文解释与架构作用 |
| :--- | :--- | :--- |
| **NIC / RNIC** | Network Interface Card / RDMA NIC | 以太网网卡 / 支持 RDMA 硬件协议卸载的网卡。 |
| **TXQ / RXQ** | Transmit / Receive Queue | 发送/接收描述符队列（Host→NIC 方向）。 |
| **CQ / CQE** | Completion Queue / Entry | 完成队列及完成记录（NIC→Host 方向，32B `mqnic_cpl`）。 |
| **EQ / EQE** | Event Queue / Entry | 事件队列，将成千上万个 CQ 的完成通知聚合到少量 MSI-X 中断向量。 |
| **Doorbell** | Doorbell Register | 门铃寄存器：驱动写完 Ring 描述符后，通过一次 MMIO 写 Producer Pointer 唤醒硬件。 |
| **Phase Bit** | Ownership / Phase Flip Bit | 完成队列的翻转位，用于驱动在本地 Cache 无锁无 MMIO 轮询新条目。 |
| **Armed / Disarmed** | CQ/EQ Armed State | 武装状态：仅在 Armed 时触发一次事件/中断并自动 Disarm，防止中断风暴。 |
| **SG / SGE** | Scatter-Gather (Element) | 分散/聚集 DMA，允许单个数据包或 RDMA 消息由多块不连续物理内存拼接而成。 |
| **TLP** | Transaction Layer Packet | PCIe 事务层报文（MRd 读请求、MWr 写请求、CplD 读完成数据）。 |
| **MPS / MRRS** | Max Payload Size / Max Read Request Size | PCIe 单次写 TLP 最大载荷（通常 256/512B）与单次读请求最大长度（通常 512~4096B）。 |
| **PSDP RAM** | Partitioned / Segmented Simple Dual-Port RAM | Corundum 自研分段伪双口 RAM，用于吸收 PCIe 乱序完成并实现单拍非对齐读写。 |
| **RSS** | Receive Side Scaling | 接收端扩展：对包五元组做 Toeplitz 哈希，查间接表将流打散到多个 RXQ/CPU 核。 |
| **PHC / PTP** | PTP Hardware Clock / IEEE 1588 | 网卡硬件高精度时钟（96-bit），提供纳秒级收发包时间戳与 TDMA 时间基准。 |
| **TDMA** | Time-Division Multiple Access | 时分多址发送调度，按 PTP 时间周期精确开关各队列的发送时隙。 |
| **LFC / PFC** | Link Flow Control (802.3x) / Priority Flow Control (802.1Qbb) | 链路级暂停帧 / 8 优先级独立暂停帧（RoCEv2 无损以太网的链路层基础）。 |
| **NAPI** | New API (Linux Netdev Polling) | Linux 驱动中断+软中断轮询混合机制，高负载下屏蔽中断转为批量轮询。 |
| **RB** | Register Block | Corundum 自描述链表寄存器块协议（`TYPE` / `VER` / `NEXT_PTR`）。 |

### 1.2 RDMA / RoCEv2 专属术语（RNIC 架构核心）

| 缩写 | 英文全称 | 中文解释与架构作用 |
| :--- | :--- | :--- |
| **RoCEv2** | RDMA over Converged Ethernet v2 | 承载在 IP + UDP（目的端口 4791）之上的可路由以太网 RDMA 协议（IBTA Annex A17）。 |
| **QP / QPN / QPC** | Queue Pair / QP Number / QP Context | 队列对（1 个 SQ + 1 个 RQ）、24-bit 编号、硬件维护的完整连接上下文。 |
| **SQ / RQ** | Send Queue / Receive Queue | 发送工作队列（提交 SEND/WRITE/READ/ATOMIC）/ 接收工作队列（仅用于接收 SEND 及带 ImmDt 的 WRITE）。 |
| **WQE** | Work Queue Element | 工作队列元素（RDMA 层的描述符，描述操作码、SGE 列表、远端 VA/RKey 等）。 |
| **MR / PD** | Memory Region / Protection Domain | 已向内核 Pin 住并注册给网卡的内存区域 / 隔离不同进程或资源的保护域。 |
| **LKey / RKey** | Local Key / Remote Key | 访问本地 MR 的密钥 / 授权给对端通过单边 RDMA WRITE/READ 访问本机 MR 的密钥。 |
| **MPT / MTT** | Memory Protection Table / Memory Translation Table | 网卡硬件内存保护表（查 Key/PD/权限/边界）与地址转换表（虚拟页 VA → 物理页 PA）。 |
| **BTH** | Base Transport Header | InfiniBand 基础传输头（12 字节，含 Opcode、P_Key、DestQP、AckReq、PSN）。 |
| **RETH** | RDMA Extended Transport Header | RDMA 扩展头（16 字节，含 64-bit 远端 VA、32-bit R_Key、32-bit DMA Length）。 |
| **AETH** | ACK Extended Transport Header | 确认扩展头（4 字节，含 Syndrome 指示 ACK/RNR NAK/PSN NAK 与 24-bit MSN）。 |
| **ICRC** | Invariant Cyclic Redundancy Check | 4 字节端到端不变 CRC-32 校验（屏蔽 IP/UDP 途中可变字段后计算）。 |
| **PSN / ePSN** | Packet Sequence Number / Expected PSN | 24-bit 包序列号，RC 可靠传输防丢包、防乱序的核心计数器。 |
| **RC / UC / UD** | Reliable Connection / Unreliable Connection / Unreliable Datagram | RDMA 三种核心传输服务类型；绝大多数 AI 训练与分布式存储使用 **RC**。 |
| **ECN / CNP / DCQCN** | Explicit Congestion Notification / Congestion Notification Packet / Data Center QCN | RoCEv2 标准端到端拥塞控制闭环：交换机标 ECN → 收端回发 CNP（Opcode `0x81`）→ 发端硬件降速。 |
| **UAR** | User Access Region | 映射到用户态虚拟地址空间的 MMIO 门铃页，实现零系统调用敲门铃（Kernel Bypass）。 |
| **RNR / RNR Timer** | Receiver Not Ready | 对端 RQ 无可用接收 WQE 时回发的 AETH 负确认（`Syndrome[6:5]=2'b01`），附带 5-bit 等待时间编码（0.01ms~655.36ms）。 |
| **GBN / SACK** | Go-Back-N / Selective ACK | 传统 RoCEv2 丢包回退整个窗口（GBN）；新一代 RNIC（如 OpenRDMA）引入位图乱序接收与选择性重传（SACK）。 |
| **EV / ECMP** | Entropy Value / Equal-Cost Multi-Path | 将熵值写入 UDP 源端口，驱动网络交换机做多路径等价负载均衡；配合探针状态机实现故障路径硬件秒级绕行。 |
| **PGT** | Page Table (OpenRDMA MTT) | OpenRDMA 中对应传统 MTT 的多级页表实现，将连续虚拟地址 VA 经页大小翻译为分散物理地址 PA。 |
| **Ordered Flag** | Ordered Flag / Barrier | 乱序接收架构中标记消息末包的同步栅栏，确保该消息所有乱序分片全部 DMA 落盘后才上报有序完成事件。 |
| **Replay Buffer** | Retransmission / Replay Store | 存放已发送但尚未收到 ACK 的报文副本（可用片上 BRAM/URAM 或 HBM，或零拷贝从 Host 内存重读）。 |
| **CM** | Connection Manager | 建链管理模块，负责在通信双方交换 QPN、初始 PSN、IP/MAC、R_Key、VA 等参数以推进 QP 状态至 RTS。 |

---

## 2. Corundum 源码文件导读索引

### 2.1 FPGA 核心 RTL（`corundum-RDMA-/fpga/common/rtl/`）

| 文件 | 所属层级 | 核心职责 |
| :--- | :--- | :--- |
| `mqnic_core_pcie_us.v` | PCIe 适配层 | 封装 Xilinx UltraScale/US+ PCIe 硬核与 `mqnic_core_pcie`（Intel 对应 `*_s10.v` / `*_ptile.v`）。 |
| `mqnic_core_pcie.v` | PCIe 封装层 | 实例化 `pcie_axil_master`、`dma_if_pcie`、`pcie_msix` 与 `mqnic_core`。 |
| `mqnic_core.v` | NIC 核心层 | 聚合全局 RB、PTP、Stats、DMA Mux、IRQ 限速、`mqnic_app_block` 与多个 `mqnic_interface`。 |
| `mqnic_interface.v` | 接口层 | 单个 OS 网卡接口：实例化 EQ/CQ/TXQ/RXQ 管理器、`desc_fetch`、`cpl_write`、调度器、TX/RX 路径与端口。 |
| `queue_manager.v` | 队列引擎 | TXQ/RXQ 128-bit BRAM/URAM 状态管理、三指针 + Operation Table、Doorbell 产生。 |
| `cpl_queue_manager.v` | 队列引擎 | CQ/EQ 128-bit 状态管理、Armed/Disarmed 抑制逻辑、事件/中断触发。 |
| `desc_fetch.v` | 描述符通道 | 从 QM 出队并经 Control DMA 读取主机描述符块，完成后 Commit 更新 `cons_ptr`。 |
| `cpl_write.v` | 完成通道 | 将 32B 完成/事件记录通过 Control DMA 写入主机 CQ/EQ，并 Commit 更新 `prod_ptr`。 |
| `tx_engine.v` | TX 引擎 | 32 项在途 Descriptor Table、SG 多片 DMA Read、TX Scratchpad RAM 管理、校验和命令与 TX 完成收集。 |
| `rx_engine.v` | RX 引擎 | 接收包入 RX Scratchpad RAM、查 RSS 间接表取 RX 描述符、Data DMA Write 写盘与完成上报。 |
| `mqnic_interface_tx.v` / `rx.v` | 接口数据面 | 封装 `tx_engine`/`rx_engine` 与分段 Scratchpad RAM（`dma_psdpram`）及流转换器。 |
| `tx_scheduler_rr.v` | 发送调度 | 基于 Doorbell 唤醒的 Round-Robin 发送队列调度器（支持外部 `sched_ctrl` 门控）。 |
| `tdma_scheduler.v` / `tx_scheduler_ctrl_tdma.v` | TDMA 调度 | 绑定 PHC 时钟的高精度微秒级时隙调度器。 |
| `tx_checksum.v` / `rx_checksum.v` / `rx_hash.v` | 协议卸载 | 16-bit 硬件校验和卸载、32-bit Toeplitz RSS 流哈希引擎。 |
| `mqnic_port.v` / `mqnic_l2_egress.v` / `mqnic_l2_ingress.v` | 端口与 L2 | 跨时钟域异步 FIFO、LFC/PFC 暂停帧生成与解析、`direct`/`sync` App 钩子。 |

### 2.2 Linux 内核驱动（`corundum-RDMA-/modules/mqnic/`）

| 文件 | 核心职责 |
| :--- | :--- |
| `mqnic_hw.h` | 全部 Register Block ID、队列命令码、`struct mqnic_desc`（16B）、`mqnic_cpl`（32B）、`mqnic_event`（32B）。 |
| `mqnic.h` | 驱动全部核心结构体（`mqnic_dev`, `mqnic_if`, `mqnic_ring`, `mqnic_cq`, `mqnic_eq`, `mqnic_adev`）。 |
| `mqnic_main.c` | PCIe / Platform 设备探测（`probe`）、BAR 映射、初始化入口与 Auxiliary 设备注册。 |
| `mqnic_reg_block.c` | Register Block 链表枚举与按类型查找。 |
| `mqnic_if.c` / `mqnic_port.c` | Interface 与 Port 资源初始化、PFC/LFC 控制。 |
| `mqnic_tx.c` / `mqnic_rx.c` | TX/RX Ring 管理、`mqnic_start_xmit()`、NAPI `mqnic_poll_tx/rx_cq()`、RX 页补充。 |
| `mqnic_cq.c` / `mqnic_eq.c` / `mqnic_irq.c` | CQ/EQ 初始化与 Arm、Radix Tree 事件分发、MSI-X 中断回调。 |
| `mqnic_ptp.c` / `mqnic_ethtool.c` / `mqnic_devlink.c` | Linux PTP 时钟注册、`ethtool` 统计与参数调节、`devlink` 固件信息。 |

### 2.3 关键 Queue Manager 寄存器与命令速查（`modules/mqnic/mqnic_hw.h`）

| 寄存器 / 命令 | 偏移 / 编码 | 作用 |
| :--- | :--- | :--- |
| `MQNIC_QUEUE_BASE_ADDR_VF_REG` | `+0x00` (64-bit) | 队列 Ring Buffer 的 4KB 对齐 DMA 基地址（低 12 位可放 VF ID） |
| `MQNIC_QUEUE_CTRL_STATUS_REG` | `+0x08` (32-bit) | 命令式写入控制口 / 状态读取口 |
| `MQNIC_QUEUE_PROD_PTR_REG` / `CONS_PTR_REG` | `+0x10` / `+0x12` | 生产者 / 消费者指针只读镜像 |
| `MQNIC_QUEUE_CMD_SET_PROD_PTR` | `0x80800000 \| ptr` | **TX/RX 门铃（Doorbell）**：写入新 `prod_ptr` 并唤醒调度器 |
| `MQNIC_CQ_CMD_SET_CONS_PTR_ARM` | `0x80910000 \| ptr` | **原子操作**：更新 CQ `cons_ptr` 并重新 Arm 中断 |
| `MQNIC_CQ_CMD_SET_ENABLE` | `0x40000100 \| en` | 使能或关闭 CQ |
| `MQNIC_EQ_CMD_SET_IRQN` | `0xC0000000 \| irqn` | 绑定 EQ 到指定 MSI-X 中断号 |

---

## 3. ETHZ `fpga-network-stack` 源码导读索引（详见 [第 08 篇](./08_rocev2_rtl_protocol_stack_fpga_network_stack.md)）

| 文件（位于 `fpga-network-stack/hls/`） | 核心职责 |
| :--- | :--- |
| `rocev2/rocev2.cpp` | 100G RoCEv2 顶层互连：串联 MAC/IPv4/IPv6、UDP 4791、`ib_transport_protocol` 与 `crc`（ICRC）子系统。 |
| `crc/crc.cpp` | 硬件 ICRC 引擎：IPv4/UDP/BTH 可变字段掩码、`0xdebb20e3` 预置初值、查表 CRC-32 并行计算与去尾校验。 |
| `ib_transport_protocol/ib_transport_protocol.hpp` | BTH / RETH / AETH / ImmDt 报头结构体、`ibOpCode` 枚举与全局流接口定义。 |
| `ib_transport_protocol/ib_transport_protocol.cpp` | 收发全流水：`rx_ibh_fsm`（PSN 校验/去重/丢包 NAK）、`rx_exh_fsm`（RDMA WRITE/READ 落盘）、`handle_read_requests`、`local_req_handler`、ACK 合并与 TX 组包。 |
| `ib_transport_protocol/state_table.hpp` | Per-QP 收发状态表（`resp_epsn`、`req_next_psn`、`req_old_unack`、`retryCounter`、`rnr_timeout`）。 |
| `ib_transport_protocol/msn_table.hpp` | Per-QP 消息序号与 RDMA 内存保护状态表（`msn`、`vaddr`、`dma_length`、`r_key`）。 |
| `ib_transport_protocol/conn_table.hpp` | 本地 QPN → 对端 `remote_qpn`、`remote_ip_address`、`remote_udp_port` 路由映射表。 |
| `ib_transport_protocol/transport_timer.hpp` | 4 级指数退避重传定时器（1ms / 5ms / 12ms / 64ms，最大重试 12 次）。 |
| `ib_transport_protocol/retransmitter/retransmitter.hpp` | 2000 项共享链表式零拷贝 Go-Back-N 重传引擎（按 QP 加锁防并发竞争）。 |

---

## 4. CERN `100G-verilog-RoCEv2-lite` 源码导读索引（详见 [第 09 篇](./09_rocev2_systemverilog_icrc_dcqcn_cm.md)）

| 文件（位于 `100G-verilog-RoCEv2-lite/rtl/`） | 核心职责 |
| :--- | :--- |
| `header_files/RoCE_parameters.sv` | 全局协议常量、IB Opcode、RoCEv2 端口 4791、32 档标准 IB RNR 等待时间查找表。 |
| `icrc_insert/eth_icrc_insert.sv` | 以太网帧级 ICRC 插入顶层封装（负责剥离 14B Ethernet 头并对齐数据流）。 |
| `icrc_insert/axis_mask_fields_icrc.v` | 精确 264-bit（33 字节）IPv4+UDP+BTH 掩码模块（屏蔽 ToS、TTL、IP/UDP Checksum、BTH Resv8a）。 |
| `icrc_insert/axis_RoCE_icrc_insert.v` | 双路延迟对齐与 `STATE_ICRC` 4 字节 ICRC 尾部无缝拼接器（支持 64~512-bit 宽位宽）。 |
| `qp_state/RoCE_qp_state_module.sv` | 256-bit QP 上下文存储与 7 态 IB 状态机（RESET → INIT → RTR → RTS → SQD/SQE/ERR）。 |
| `utils/RoCE_dcqcn.sv` | 10-bit 定点硬件 DCQCN 拥塞控制（`rx_cnp_pipes[0..4]` 流水对齐、$\alpha$ 更新、FR/AI/HAI 升速）。 |
| `tx_engine/RoCE_tx_header_producer.sv` | 结合 PMTU 自动拆包生成 FIRST/MIDDLE/LAST/ONLY 的 BTH + RETH 发送报头引擎。 |
| `tx_engine/retransmission_module/RoCE_retransmission_module.sv` | 基于外部 AXI4（URAM/HBM）的包副本缓存、ACK/NACK/RNR 响应与 `flow_ctrl_pause` 流控协调。 |
| `rx_engine/RoCE_udp_rx_ack_cnp.sv` | 接收端 ACK/NACK/RNR 与 CNP（Opcode `0x81`）分流解析模块。 |
| `connection_manager/udp_RoCE_connection_manager_rx.sv` | 轻量级 64B UDP 建链包（`REQ`/`ACK`）硬件解析器，免软件依赖自动建链至 RTS。 |

---

## 5. OpenRDMA `open-rdma-rtl` 源码导读索引（详见 [第 10 篇](./10_open_rdma_modern_rnic_architecture.md)）

| 文件（位于 `open-rdma-rtl/`） | 所属模块 | 核心职责 |
| :--- | :--- | :--- |
| `shared/bsv/common/CommonTypes.bsv` | 公共类型 | 全芯片 QPN、PSN、SGE、PGT、EV、Opcode 等统一数据结构定义。 |
| `shared/bsv/tx/TxTypes.bsv` & `rx/RxTypes.bsv` | 收发类型 | 12 模块流水线间的跨模块元数据结构体与 SACK/Ordered Flag 定义。 |
| `m0_doorbell_analysis/src/TxTables.bsv` | M0 | `SlotTable`、`MrTable`（LKey/PD/权限/越界检查）、`QpTable` 与 `PgtTable`（MTT 页表）。 |
| `m0_doorbell_analysis/src/TxMvp.bsv` | M0 | Doorbell 入口调度、WQE 分片拆解与 VA → PA 跨页地址翻译引擎。 |
| `m3_mrc_tx_scheduler/src/EvPathManager.bsv` | M3 | 4×8 EV 多路径映射、32 条 IPv4 路径 4 态健康机（`GOOD`/`SKIP`/`ASSUMED_BAD`/`DENIED`）与探针。 |
| `m6_rx_rq_bitmap/src/RxRqBitmapManager.bsv` | M6 | 16-bit 乱序接收窗口滑动与 SACK 位图维护、`pending` 冲突重排队列。 |
| `m8_rx_ordered_queue/src/RxOrderedQueueManager.bsv` | M8 | `globalSeq` 全局有序退休队列、`dmaAck` 水位线检查与 **Ordered Flag** 同步栅栏。 |
| `m9_retx_state_manager/src/RetxStateManager.bsv` | M9 | 重传状态计分板（Scoreboard）：跟踪每条 WQE 的分段确认进度与版本演进。 |
| `m10_retx_report_engine/src/RetxReportEngine.bsv` | M10 | 带版本号的重传异常事件上报引擎（去重合并后提交给主机驱动/固件）。 |
| `m11_retx_retry_engine/src/RetxRetryEngine.bsv` | M11 | 带准入控制（Admission Control）的选择性重传执行引擎（软硬协同重发缺失 PSN）。 |
