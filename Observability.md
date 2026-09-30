# 观测数据与事件 schema

## 职责与范围

ExecutionProfile、memory observation、shadow cache、JIT dry-run 与 AI profile 描述不同模型的事实。统一 event 是只读包装，既不改变 guest ABI，也不授权执行或控制操作。

## 结构与数据流

backend/device 产生原始状态 -> debug JSON / CLI / probe 包装 -> frontend 归一与展示。现有 module payload 与 schema 继续保留，不能为了统一表格抹平不同计数的含义。

## 对外契约

| 字段 | 含义 |
|---|---|
| schema_version | wrapper 版本，当前为 1 |
| event_id | 本事件身份，供引用/去重，不能假设全局永久唯一 |
| source / phase | producer 与阶段 |
| subject | workload、PC、region、block 或 submission 等对象 |
| timestamp_or_step | cycle/instret/执行次数等 producer 自有口径 |
| effect | observed、completed、fault 或 dry-run action |
| payload | 原模块字段摘要，不包含隐式执行命令 |
| evidence_ref | 原始 snapshot/CLI/probe 事实引用 |

severity、contract_level、producer_version、redaction 是扩展设计位置，不能仅凭旧表宣称每个 producer 都输出。模块版本如 ai_profile_v1 独立于 wrapper 版本。

| source / phase | 原始来源与边界 |
|---|---|
| execution-profile / snapshot-summary | 顶层 observation_event 包装 snapshot.profile；cycle/instret |
| debug-probe / probe-summary | 保留 summary 文本，新增 observation-event JSON 行 |
| memory-observation / profile-summary | snapshot.profile memory_regions/pc_costs 摘要 |
| cache-shadow / profile-summary | shadow_cache counters，不改变 cache 行为 |
| jit-dbt-dispatch / dry-run | dispatch action、cache/reject/helper metadata 与 no_execution |
| ai-accelerator-profile / profile-summary | ai_profile/aggregate/op 文本对应事实，completed/fault/timeout |

JIT event 的 generated_host_code/requested_executable_memory/executed_guest_code 明确其 no-execution 边界；研究 harness 可执行能力另见 [JIT / DBT](JIT-DBT)，不能混淆。

frontend Evidence Drawer 是 consumer，保持 source 身份，旧 snapshot 无 event 时标记 legacy-profile fallback。现有 profile JSON、probe 文本和 AI 版本字段仍是兼容来源，新增 wrapper 不得静默删除它们。

ExecutionProfile hot_paths 按 executions 降序、retired instructions 降序、start/end PC 升序排序；pc_costs 和 branch_targets 用于定位，不是 guest ABI 或性能 benchmark。

## 关键设计取舍

wrapper 增量迁移保留已有 consumer，payload 保持 producer 自有语义。不同时间口径不可直接相加；UI 元信息不成为模拟器事件 producer。完整 telemetry、frontend interaction schema 和深层 pipeline 性能协议尚未由此实现。

## 实现与验证入口

- [ExecutionProfile](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/execution_profile.cpp)
- [debug response](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/debug/debug_protocol_response.cpp)
- [probe wrapper](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/workloads/run_debug_cli_probe.py)
- [CLI](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/main.cpp)

```sh
cd myCPU
make test-host-execution_profile_smoke test-host-debug_cli_smoke test-host-run_debug_cli_probe
make test-host-ai_accelerator_profile_smoke
cd ../frontend && node --test
```
