# 04. Linux 驱动架构、Register Block 自发现与仿真验证

> **对应核心源码**：  
> - `modules/mqnic/`（全部 Linux 内核驱动 C 源码）  
> - `lib/mqnic/` 与 `utils/`（用户态库与工具集）  
> - `fpga/common/tb/mqnic.py` 与 `fpga/common/tb/mqnic_core_pcie_us/`（Cocotb 全系统仿真）

---

## 1. Register Block（RB）自描述发现协议

Corundum 一份完全相同的 Linux 驱动代码，无需任何板级硬编码宏，就能驱动 25+ 款 Xilinx/Intel FPGA 板卡以及不同队列数、端口数、功能开关的综合镜像。秘诀在于其**类似 PCIe Capability List 的 Register Block 链表架构**：

```mermaid
%%{init: {"theme": "base", "themeVariables": {"darkMode": true, "background": "#0d1117", "primaryColor": "#1e293b", "primaryTextColor": "#f8fafc", "primaryBorderColor": "#38bdf8", "secondaryColor": "#1e3a5f", "secondaryTextColor": "#f8fafc", "secondaryBorderColor": "#60a5fa", "tertiaryColor": "#0f172a", "tertiaryTextColor": "#e2e8f0", "tertiaryBorderColor": "#64748b", "lineColor": "#38bdf8", "textColor": "#f8fafc", "edgeLabelBackground": "#1e293b", "clusterBkg": "#0f172a", "clusterBorder": "#475569"}}}%%
flowchart LR
    B0["BAR0 + 0x0000<br/>FW_ID RB (0xFFFFFFFF)<br/>fpga_id / fw_ver / git_hash"] -- "NEXT_PTR" --> B1["CLK_INFO RB (0xC008)<br/>核心时钟频率与周期"]
    B1 -- "NEXT_PTR" --> B2["PHC RB (0xC080)<br/>PTP 硬件时钟寄存器"]
    B2 -- "NEXT_PTR" --> B3["STATS RB (0xC006)<br/>硬件统计计数器数组"]
    B3 -- "NEXT_PTR" --> B4["APP_INFO RB (0xC005)<br/>app_id (若 APP_ENABLE)"]
    B4 -- "NEXT_PTR" --> B5["IF RB (0xC000)<br/>if_count / if_offset / if_stride"]
    B5 -- "NEXT_PTR = 0" --> END["链表结束"]

    B5 -. "指向每个 Interface 的子链表" .-> IF_RB["IF_CTRL (0xC001) → EQM (0xC010) → CQM (0xC020)<br/>→ TX_QM (0xC030) → RX_QM (0xC031)<br/>→ RX_QUEUE_MAP (0xC090) → PORT (0xC002) → SCHED_BLOCK (0xC004)"]
```

每个 Register Block 前 12 字节格式严格统一（见 `modules/mqnic/mqnic_hw.h:61-63`）：
- `+0x00`：`MQNIC_RB_REG_TYPE`（32-bit 块类型 ID，如 `0x0000C030` 代表 TX Queue Manager）
- `+0x04`：`MQNIC_RB_REG_VER`（32-bit 版本号，驱动据此做向后兼容）
- `+0x08`：`MQNIC_RB_REG_NEXT_PTR`（指向下一个 RB 的字节偏移，为 `0` 表示链表尾）

驱动在 `mqnic_reg_block.c` 的 `mqnic_enumerate_reg_block_list()` 中沿链表遍历一次，即可动态发现硬件全部能力（是否支持 RSS、PTP、CSUM、PFC/LFC、App Block ID、各队列资源数量与 BAR 偏移）。

---

## 2. Linux 驱动核心对象树与文件职责

查看 `modules/mqnic/mqnic.h` 与各 `.c` 文件，驱动按清晰的面向对象层次组织：

```text
struct mqnic_dev  (mqnic_main.c / mqnic_dev.c)   ← 对应整张 FPGA PCIe 设备
 ├── BAR0: hw_addr        (核心控制寄存器)
 ├── BAR2: app_hw_addr    (mqnic_app_block 专用控制空间!)
 ├── BAR4: ram_hw_addr    (板上 RAM 映射空间)
 ├── struct mqnic_irq[]   (mqnic_irq.c)          ← MSI-X 中断向量 + atomic_notifier_head
 ├── struct ptp_clock     (mqnic_ptp.c)          ← Linux PTP PHC 字符设备 (/dev/ptpX)
 ├── struct miscdevice    (mqnic_dev.c)          ← /dev/mqnicX (供用户态工具 mmap BAR 访问)
 ├── struct mqnic_adev    (CONFIG_AUXILIARY_BUS) ← ★ Linux Auxiliary Bus 子设备 (可挂独立 App/RDMA 驱动!)
 └── struct mqnic_if[]    (mqnic_if.c)           ← 对应硬件 mqnic_interface
      ├── struct mqnic_res *txq_res / rxq_res / cq_res / eq_res  (mqnic_res.c 位图分配器)
      ├── struct mqnic_eq[]          (mqnic_eq.c)       ← 事件队列 (内含 radix_tree 映射 CQN→CQ)
      ├── struct mqnic_port[]        (mqnic_port.c)     ← 物理端口控制与 PFC/LFC 配置
      ├── struct mqnic_sched_block[] (mqnic_sched_block.c / mqnic_scheduler.c)
      └── struct net_device (priv)   (mqnic_netdev.c)   ← 标准 Linux 网卡接口 (ethX)
           ├── struct mqnic_ring *txq[] (mqnic_tx.c)    ← TX Ring + mqnic_tx_info[] + 绑定 CQ/NAPI
           └── struct mqnic_ring *rxq[] (mqnic_rx.c)    ← RX Ring + mqnic_rx_info[] + 绑定 CQ/NAPI
```

### 特别值得关注的 Linux Auxiliary Bus 机制
在 `mqnic.h:99-105` 中，Corundum 已经实现了基于 Linux 内核 **`auxiliary_bus`** 的 `mqnic_adev`（当硬件暴露了 `APP_INFO` Register Block 时创建）：
- 这正是现代 **Mellanox `mlx5_core` + `mlx5_ib`（RDMA 驱动）** 或 **Intel `ice` + `irdma`** 在 Linux 内核中的标准解耦架构！
- 基础以太网驱动 `mqnic` 负责管理 PCIe 设备、BAR、中断与以太网 `netdev`；独立的 **RDMA/加速器驱动**可以作为 Auxiliary Driver 挂载到 `mqnic_adev` 上，直接获取 `app_hw_addr`（BAR2）、共享中断和硬件资源，无需把 RDMA 代码硬塞进以太网驱动里。

---

## 3. 命令式 MMIO 控制（Command-based Queue Control）

在 `mqnic_hw.h:335-380` 和 `mqnic_tx.c:76-94` 中，队列配置与门铃操作采用了一种**避免 Read-Modify-Write（RMW）竞态的命令编码方式**：

```c
// mqnic_tx.c 中初始化队列示例：全部写入同一个 MQNIC_QUEUE_CTRL_STATUS_REG，高 16 位为命令码！
iowrite32(MQNIC_QUEUE_CMD_SET_ENABLE | 0,               hw_addr + MQNIC_QUEUE_CTRL_STATUS_REG);
iowrite32(MQNIC_QUEUE_CMD_SET_SIZE | ilog2(size) | ..., hw_addr + MQNIC_QUEUE_CTRL_STATUS_REG);
iowrite32(MQNIC_QUEUE_CMD_SET_CQN | cq->cqn,            hw_addr + MQNIC_QUEUE_CTRL_STATUS_REG);
iowrite32(MQNIC_QUEUE_CMD_SET_PROD_PTR | (prod & 0xFFFF), hw_addr + MQNIC_QUEUE_CTRL_STATUS_REG);
```

而在完成队列（CQ）处理完时，支持**单次 MMIO 原子同时更新 Consumer Pointer 并重新 Arm CQ**：
- `MQNIC_CQ_CMD_SET_CONS_PTR_ARM` (`0x80910000 | cons_ptr`)

**架构优势**：
1. 硬件 `queue_manager` 在流水线内部对 128-bit BRAM 状态执行精确的字节使能局部更新，主机侧只需**单次 Posted PCIe Memory Write**（Fire-and-forget，零读延迟）。
2. 避免传统“先读寄存器→改某几位→再写回”在多核并发或软硬件同时修改不同字段时产生状态丢失。

---

## 4. 中断分发、NAPI 批处理与用户态工具

### 4.1 三级中断处理链路
1. **硬中断（Hard IRQ）**：`mqnic_irq_handler()` 触发对应 MSI-X 向量上的 `atomic_notifier_call_chain()`。
2. **EQ 处理（`mqnic_eq.c`）**：`mqnic_eq_int()` → `mqnic_process_eq()` 扫描 EQ Ring 中的 `mqnic_event`（通过 `phase` 位判断有效项），用 `event->source`（CQN）在 `eq->cq_table`（Radix Tree）中 $O(\log N)$ 查到对应 `struct mqnic_cq`，调用 `cq->handler()`（即 `mqnic_tx_irq` / `mqnic_rx_irq`），最后更新 EQ `cons_ptr` 并 `mqnic_arm_eq()`。
3. **软中断 NAPI 轮询（SoftIRQ）**：`mqnic_tx_irq` / `mqnic_rx_irq` 仅仅调用 `napi_schedule_irqoff()` 唤醒 NAPI，真正繁重的收发包清理、DMA unmap、构造 `sk_buff` 和补充 RX 页全部在软中断上下文的 `mqnic_poll_tx_cq()` / `mqnic_poll_rx_cq()` 中批量完成；处理完毕后退出 NAPI 并调用 `mqnic_arm_cq()`。

### 4.2 用户态运维与调试工具（`utils/`）
驱动通过 `/dev/mqnic0` 字符设备（`mqnic_dev.c`）允许用户态工具直接读取硬件状态：
- **`mqnic-dump`**：打印所有 Register Block、队列状态、统计计数器与端口状态。
- **`mqnic-config`**：在线配置 TDMA 调度表、端口流控（PFC/LFC）、速率与队列映射。
- **`mqnic-xcvr`**：通过 DRP 接口在线访问 FPGA GTH/GTY 高速收发器（眼图扫描、EQ 调优）。
- **`mqnic-fw` / `mqnic-bmc`**：在线烧录 FPGA SPI/BPI Flash 镜像及读取 Alveo/Gecko 板卡传感器信息。

---

## 5. Cocotb 全系统仿真验证框架

Corundum 的另一大工程亮点是其基于 Python **Cocotb** 的全栈仿真体系（位于 `fpga/common/tb/`）：
- **软件模型（`fpga/common/tb/mqnic.py`）**：用纯 Python 完整复刻了 Linux `mqnic` 驱动的核心行为（Register Block 枚举、分配模拟 Host DRAM、初始化 EQ/CQ/TXQ/RXQ、写 Doorbell、处理 MSI-X 中断与 NAPI 轮询）。
- **外设仿真模型**：
  - 主机侧：`cocotbext-pcie` 模拟真实的 PCIe Root Complex（生成/接收 TLP、模拟乱序 CplD、维护 Host 内存空间）。
  - 网络侧：`cocotbext-eth` 模拟以太网 MAC/PHY 链路，配合 `scapy` 构造任意以太网/IP/UDP/TCP（乃至将来你扩展的 **RoCEv2/BTH**！）测试帧。
- **验证价值**：无需综合上板（单次 Vivado 编译常需 2~4 小时），即可用 Icarus Verilog / Verilator + `pytest` 在几分钟内对整个 NIC（含自定义 `mqnic_app_block` 或未来改造的 RDMA 引擎）完成端到端周期精确（Cycle-accurate）回归仿真！
