# JIT / DBT 研究资产

## 职责与范围

当前 JIT / DBT 是显式 opt-in 的 host harness 与研究资产。默认 Machine backend 仍是 functional/pipeline，没有默认 `--backend jit`、persistent code cache 或 workload-level scheduler。

## 结构与数据流

```text
ExecutionProfile candidate -> DbtBlockPlan（共享语义 preflight）
  -> translator -> IR v0 -> IR eval -> backend-neutral lowering
  -> dry-run dispatch / metadata cache
  -> 显式 host harness：x86-64 emitter -> W->RX memory -> executable cache
  -> differential 成功后 commit；否则 helper/reference fallback
```

## 对外契约

### Planning、IR 与 dry-run

hot-path 只给候选证据，不是执行授权。block 输入来自已取指/解码的连续 PC 区间，依共享语义判为 inlineable/helper-required/fallback-required；控制流、system、fault、MMIO、权限或未知编码终止或拒绝。

translator 只消费有效 plan，可重新 decode plan raw，但不重新取指或修改状态。IR v0 覆盖纯直线整数 ALU、logic/shift/set-less-than、LUI/AUIPC 与 word ops/fallthrough。任何不支持项整体 reject，不输出可用前缀 IR/lowering。

typed reject/helper metadata 保留 PC、raw、分类与兼容文字。memory/CSR/atomic/vector helper planning 与 replay contract 大部分为 request/effect 描述，不等于执行。IR eval 只在 host harness 计算 GPR/PC/retire 参考，不读设备或内存、不成为默认 runtime。

JIT engine dry-run 串联 metadata cache、plan/translator/lowering/helper/fallback 决策；debug `jit_dispatch` 和 probe `--jit-dispatch` 只读展示，不申请 executable memory、不执行 guest code。

### 可执行 host harness

host emitter 当前支持 x86-64 SysV，函数形状 `uint64_t (*)(uint64_t* gpr, uint64_t pc)`。只能修改传入 GPR snapshot，返回 fallthrough PC；PC operand 使用对应 guest 指令 PC。它不能直接访问 CPU/Bus/CSR/trap。invalid lowering 或无 fallthrough 整体拒绝。

POSIX executable memory 使用 allocation/write/seal RX/release 生命周期；拒绝 zero-size、越界、seal 后写入和重复 release。host code 真正执行仅发生在显式 harness。

执行后先比较 IR eval 的 GPR、PC、retired count，再提交 CPU state；mismatch 拒绝 host commit。cache miss emit、hit 执行 resident，但 hit 仍重新 plan/translate 并比较，不能因缓存命中跳过 guardrail。

scalar memory helper 在显式 harness 中走 AddressSpace->Bus，维持 load/store commit 与 fault/trap fallback；CSR/atomic/vector helper 未由该路径获得 runtime 执行支持。reference fallback execution 复用 FunctionalBackend::step。

runtime loop 可连续组合 host dispatch、scalar memory helper、reference step 和 invalidation；stats 区分 host/helper/fallback/hit/miss/emit/exec/invalidate/stale-prevented/mismatch，不是完整系统 workload 调度器。

### Invalidation

metadata cache 与 executable resident cache 分开。overlapping guest code store、payload/primary load、reset、satp/sfence.vma 和 region 属性变化触发相应 invalidation；resident executable 同时释放宿主内存。必须区分合同/显式 hook 与默认 Machine 自动接线，不能因存在 helper 名称宣称 persistent lifecycle 已接入。

prototype preflight 失败不能提交任何前缀或推进 PC/instret/cycle；functional fallback replay 从 block start 到 boundary 与直接 reference 对齐。

## 关键设计取舍

严格拒绝与提交前差分让代码生成不会成为私有 ISA 真值。旧“未来 backend candidate”路线已退出，保留研究资产；默认 backend、block stitching、persistent cache、完整 helper、多核/coherence 均未启用。后续是否扩展由新需求决定。

## 实现与验证入口

- [runtime harness](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/dbt_runtime_harness.cpp)
- [host emitter](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/dbt_host_emitter.cpp)
- [executable cache](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/dbt_executable_cache.cpp)
- [研究模块目录](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec)

```sh
cd myCPU
make test-host-dbt_translator_smoke test-host-dbt_ir_eval_smoke
make test-host-dbt_host_emitter_smoke test-host-dbt_runtime_harness_smoke
make test-host-dbt_runtime_invalidation_smoke
```

emitter/harness 的宿主执行依赖适用 ABI；文档迁移不等于在所有平台重新验证代码生成。
