# Pipeline 执行与提交

## 职责与范围

pipeline 是共享指令语义之上的单发射、顺序退休、最小乱序执行 backend，包含 rename、ROB、LSQ 与分支预测。它负责调度和推测，不拥有第二套 ISA 解释器。

## 结构与数据流

decode 分配 rename / ROB；可以先执行的指令 materialize 结果，随后在 ROB head 提交。RAM load/store 进入 LSQ，flush / rollback 裁剪 younger 状态。

predictor 对 `jal` 静态 taken，条件分支使用 2-bit bimodal counter 与 target 记忆；`jalr` 不预测。mispredict 走 flush / redirect。

## 对外契约

### 推测与架构状态

| 可提前准备 | 必须在架构提交边界生效 |
|---|---|
| ALU / branch 结果、RAM load 结果 | GPR / CSR 最终写入 |
| store 地址 / 数据、CSR 待写值 | RAM store、MMIO load/store 的设备副作用 |
| non-memory vector ALU materialized result | 向量状态、halt、mret/sret |
| younger 暂存状态 | satp / sfence.vma 的地址空间与 TLB 效果 |

older fault 之前，younger 指令不得留下副作用；interrupt 在架构提交边界递送。squash 同时取消异常、CSR 写、store、MMIO 与向量效果，取消的指令不得出现在 retire trace。

### LSQ 与回滚

暂停 GPR 调试修改通过 `synchronize_debug_gpr_write` 组合 `flush(core.pc())` 与 `rollback_to_committed_state(core)`：清空流水线槽位、ROB、LSQ，重建提交的物理寄存器值，不重建整个 backend。计数器、设备、已提交效果、退休历史、累计 profile 与序列号分配器保持；后续序列号继续递增。失败请求和 x0 写入不清空在途工作。推测 cache/TLB/A 位效果不承诺逆转。

本地未发布修复：代码 `999832c`，V2 的 rename/commit/speculation/profile 与暂停修改回归通过；组合验收见主仓库 `docs/reviews/system-software-trust-fixes.md`。本 Wiki 已拉取最新远端，修改尚未发布。

- `BlockedByUnresolvedStore`：older store 地址未知，无法判断冲突。
- `BlockedByOverlappingStore`：已知 older store 与 load 重叠。
- `ReplayRequired`：已放行 load 后发现需要重放。
- decode 的全局 store 阻塞只针对 unknown-address older store；已知地址且不重叠的 younger load 不因 store data 未 ready 一律阻塞。
- store 提交前不写 RAM；MMIO 不作普通可自由推测请求。replay 使用保守 rollback + flush，没有 selective replay 支持声明。

### 向量与浮点

non-memory vector ALU 可 materialize 后供直接依赖使用，最终状态仍顺序提交；`vsetcfg/vle.v/vse.v` 保持 serializing。未就绪来源与 pending serializing vector 阻塞 younger vector。

FPR 消费者必须尊重 older 尚未提交的 FP 写；三源 FMA 的 rs3 与 int-to-float 的 GPR 来源必须正确分类，不能读到 stale FPR 或误取 x0。现有保守 hazard 不等价于完整 FPR rename / forwarding。

### 观察面

sequence id、retire trace、stall reason、ROB/LSQ 摘要、predictor 与 trap/rollback 必须反映真实状态；snapshot 不得把 squash 结果当作已提交事实。

## 关键设计取舍

共享语义、顺序退休和 non-speculative MMIO 用于维护 precise fault 与可调试性。现有结构不意味着 superscalar、复杂 disambiguation 或更激进 speculation 已实现；旧阶段优先级不再约束开发。

## 实现与验证入口

- [Pipeline backend](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/pipeline_backend.h)
- [execute](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/pipeline_backend_execute.cpp)
- [frontend / hazard](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/pipeline_backend_frontend.cpp)
- [提交边界回归](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/tests/host/pipeline_speculation_contracts_smoke.cpp)

```sh
cd myCPU
make test-host-predictor_smoke test-host-pipeline_rename_commit_smoke
make test-host-pipeline_speculation_contracts_smoke test-host-backend_differential_smoke
make test-host-vector_pipeline_smoke
```
