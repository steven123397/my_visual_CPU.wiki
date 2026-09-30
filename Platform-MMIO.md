# 平台 MMIO

## 职责与范围

本页描述 host / guest 共用的地址、访问宽度和设备接口。常量来源是 `myCPU/include/platform_mmio.h`；设备实现决定支持的读写方向。非法偏移、宽度或未映射访问沿 CPU 路径产生可观察 fault。

## 结构与数据流

CPU 经 AddressSpace 翻译后由 Bus 路由到设备。guest 的 `platform_drivers.inc` / `platform.S` 与 C 平台接口消费同一组常量，测试汇编转发到共享驱动。

| 基地址 | 大小 | 设备 |
|---|---|---|
| `0x80000000` | 128 MiB | RAM |
| `0x10000000` | `0x8` | UART |
| `0x10001000` | `0x400` 或 `0x1000` | SimpleStorage 或 virtio MMIO block，二选一 |
| `0x10002000` | `0x1000` | AI accelerator |
| `0x02000000` | `0x10000` | CLINT |
| `0x0c000000` | `0x300000` | PLIC |

## 对外契约

### UART

仅接受 1 字节访问；读取 `RBR` 会消费 RX FIFO。

| 偏移 | 读 | 写 |
|---|---|---|
| `0` | RBR；DLAB 时 DLL | THR；DLAB 时 DLL |
| `1` | IER；DLAB 时 DLM | IER；DLAB 时 DLM |
| `2` | IIR | FCR，bit 1 清 RX FIFO |
| `3` | LCR | LCR |
| `4` | MCR | MCR |
| `5` | LSR | 不支持 |
| `6` | 固定 CTS / DSR / DCD 的 MSR | 不支持 |

IER 仅保留 RX data available 与 THRE 两位。RX / TX 共用 PLIC source 10，`PLIC_SOURCE_UART_THRE` 是历史名称。IIR 优先报告 RX；读 THRE IIR 会清 TX pending。TX 写入后在设备 tick 恢复 ready。DLAB 保存 divisor latch，不代表真实波特率时序模型。

### CLINT

`MTIMECMP=+0x4000`、`MTIME=+0xBFF8`，寄存器内接受 `1/2/4/8` 字节访问。time CSR 与 MTIME 绑定。驱动读取 MTIME 并设置未来 MTIMECMP；只有单 hart timer 子集，未覆盖 software interrupt。

### PLIC

source 1 为 virtio-blk、9 为 AI、10 为 UART；context 0 为 machine、1 为 supervisor。

| 偏移 | 含义 |
|---|---|
| `4 * source` | priority |
| `0x1000` | pending |
| `0x2000 + 0x80 * context` | enable |
| `0x200000 + 0x1000 * context` | threshold |
| threshold 偏移 `+4` | claim / complete |

接受 4 字节访问。驱动设置非零 priority、enable、threshold，再 claim、处理设备、complete；只有当前 source / context 子集，不承诺完整嵌套或抢占。通用 Linux / xv6 board DTS 的外部设备源是 UART 与 virtio，AI 的 Linux 接线不属于现有 board 支持声明。

### SimpleStorage

同步、512B 单块、内部 data window，无 DMA，无 completion IRQ。镜像写入只更新内存 backing store，不回写宿主文件。

| 偏移 | 寄存器 |
|---|---|
| `0x00 / 0x08` | MAGIC=`0x4d4d424c4b444556` / VERSION=1 |
| `0x10 / 0x18` | BLOCK_SIZE=512 / CAPACITY_BLOCKS |
| `0x20 / 0x28` | STATUS / COMMAND |
| `0x30 / 0x38 / 0x40` | LBA / BLOCK_COUNT / ERROR |
| `0x80` 起 512B | DATA_WINDOW |

控制寄存器接受 8 字节访问；DATA_WINDOW 接受窗口内 `1/2/4/8` 字节访问。STATUS bit 0/1/2 分别为 ATTACHED/READY/ERROR。COMMAND 0 清错误、1 READ、2 WRITE；BLOCK_COUNT 必须为 1。

ERROR 0~5 分别为 NONE、NO_MEDIA、BAD_COMMAND、BAD_BLOCK_COUNT、LBA_RANGE、NOT_READY。读块先设 LBA/count 再提交 READ，检查 ERROR 后读窗口；写块先写窗口再提交 WRITE。`--disk-not-ready` 与 `--disk-bad-magic` 仅适用于该 transport，virtio 拒绝这类注入。

## 关键设计取舍

平台是有限子集而非完整成熟板卡模型。CPU fault、guest 驱动错误和 readiness timeout 必须可区分；不得把未实现寄存器一律当作成功的零值读取。

## 实现与验证入口

- [共享 MMIO 常量](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/include/platform_mmio.h)
- [UART](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/devices/uart16550.cpp)
- [设备目录](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/devices)
- [guest 驱动](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/include/platform_drivers.inc)

```sh
cd myCPU
make test-unit-mmio_contract_matrix test-unit-uart_rx_contract
```

AI 队列合同见 [AI Accelerator](AI-Accelerator)，guest readiness / fault 边界见 [Guest Runtime](Guest-Runtime)。
