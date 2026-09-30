# 独立 AI accelerator

## 职责与范围

AI accelerator 是挂在 Bus 的独立 MMIO 设备，CPU 控制 buffer、提交和中断，设备负责 graph、DMA、scratchpad 与 tensor compute。它与 [V-lite](Vector) 并行，不是 CPU 向量指令扩展，也不是 GPU/SIMT 或通用训练 runtime。

## 结构与数据流

```text
host profile / guest driver
  -> RAM graph package + input/output tables + submission ring
  -> MMIO doorbell
  -> queue manager -> parser -> graph scheduler
       -> DMA -> scratchpad/tile -> tensor ops -> DMA store
  -> RAM completion ring + PLIC IRQ + profile summary
```

## 对外契约

### 设备与队列 ABI

MMIO base `0x10002000`、size `0x1000`、PLIC source 9。submission 48B、completion 40B，queue 上限 1024 entries；寄存器和 fault 编码以设备头文件为准。host 与 guest 必须共用编码，不另定义 frontend 队列协议。

| submission 字段 | byte offset / size |
|---|---|
| token | 0 / 8 |
| graph_package_addr | 8 / 8 |
| graph_package_bytes | 16 / 4 |
| flags | 20 / 4 |
| input_table_addr / output_table_addr | 24 / 8，32 / 8 |
| source_tag / runtime_shape_table_offset | 40 / 4，44 / 4 |

| completion 字段 | byte offset / size |
|---|---|
| token | 0 / 8 |
| status / fault_code | 8 / 4，12 / 4 |
| retired_ops / bytes_moved | 16 / 8，24 / 8 |
| source_tag | 32 / 4 |

### Graph、数值与内存

graph package 最大 1 MiB，包含 header、tensor metadata、op/dependency、memory plan 与 scratchpad budget；bounded dynamic 另有 max bounds 与 runtime shape table。提交的实际 dims、byte size、shape/memory-plan 一致性和 scratchpad 上限需先校验，超界失败。

设备区分 system RAM、scratchpad/tile、accumulator/temp。DMA 使用 guest physical RAM 与 Bus initiator/transaction，不接受 host pointer，也不承诺透明 cache coherence、IOMMU 或 scatter-gather。completion 建立结果消费边界。

现有代表性 primitive 包含 GEMM、conv、eltwise/ReLU、pool/reduce、layout 与静态 softmax/attention-like workload。量化 INT8/INT16->INT32、FP16/BF16->FP32 的代表性 golden 路径不意味着所有 op × dtype 全矩阵支持。bounded dynamic 不改变 op list，也不等价于任意动态图。训练、INT4、任意 Transformer/KV-cache 不是现行支持声明。

### Guest lifecycle

默认与 reset 后控制面为 READY、queue empty、无 IRQ/fault/detail；ring base/size/head/tail、计数器与 profile 清零。guest 单 entry demo 配置非零、64B 对齐且不同的 submit/completion base，完成后 size/head/tail 为 1/1/1。guest handler 读并 ack IRQ 后关 mask，因此成功终态不应断言 IRQ 仍 pending。

reset 同时清控制面、counters、scratchpad/engine 状态与 profile，避免上一提交残留。错误码、fault completion 与 timeout 分开解释，详见 [AI Tasks and Profiling](AI-Tasks-and-Profiling)。

### Linux-facing facade

`./mycpu --ai-linux-contract` 输出 `ai_linux_contract_v1`，frontend templates 的 `linuxFacingContract` 为只读摘要。DT compatible `mycpu,ai-accelerator`、reg 和 IRQ，以及 `/dev/mycpu-ai0`、submit/wait/read_profile ioctl 名称是未来包装的预留面。

**Linux kernel driver、devfs 节点、真实 ioctl 和通用 Linux board AI 接线尚未实现。** facade 不建立另一套设备 ABI；未来包装仍须消费同一 descriptor/completion/DMA/profile。

## 关键设计取舍

独立设备分开 CPU ISA 与 tensor 执行。显式 scratchpad/DMA 和受限图保持可解释性；host facade 先固定已有事实，避免把 driver 资产依赖冒充现行集成。

## 实现与验证入口

- [设备与 profile 类型](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/devices/ai_accelerator.h)
- [队列 ABI](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/devices/ai_submission_queue.h)
- [队列编码](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/devices/ai_submission_queue.cpp)
- [guest demo](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/ai_accel_demo/main.c)

```sh
cd myCPU
make test-unit-ai_graph_package test-unit-ai_accelerator_mmio_contract
make test-host-ai_tensor_golden_ops_smoke test-host-ai_accel_guest_smoke
make test-host-ai_accelerator_gemm_smoke test-host-ai_accelerator_cnn_smoke
```
