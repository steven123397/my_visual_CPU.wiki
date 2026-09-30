# 旧设计迁移记录

本页记录 2026-09-30 的一次性迁移，不作为持续状态索引。全部 28 份 `docs/design/` 已分析；有效契约合并为 16 个专题页，重复状态、课程验收与失效规划不继续维护。原文可从公开代码基点 [27fb764 的 docs/design](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/docs/design) 查询。

## 逐文件去向

| 原文件 | 去向与处理 |
|---|---|
| ai_accelerator_linux_facing_contract_design.md | [AI-Accelerator](AI-Accelerator)：设备协议与 guest facade，Linux driver 提案不表述为已实现 |
| course_os_gap_closure_boundary_design.md | [Guest-Runtime](Guest-Runtime)、[Linux-Compatibility](Linux-Compatibility)：运行边界，废除课程验收规则 |
| course_os_kernel_alpha_course_os_baseline_design.md | [Guest-Runtime](Guest-Runtime)：模块、错误与 ELF 模型边界，删除重复状态 |
| course_os_kernel_alpha_linux_compat_plus_design.md | [Linux-Compatibility](Linux-Compatibility)：路由、U-mode、动态装载与 gcc shim 限制 |
| course_os_oscomp_external_validation_design.md | [Linux-Compatibility](Linux-Compatibility)、[Verification](Verification)：资产、skip 与失败边界 |
| course_os_preemptive_scheduler_design.md | [Guest-Scheduling-and-Input](Guest-Scheduling-and-Input)：在线状态调度不等于完整上下文切换 |
| course_os_real_user_elf_design.md | [Guest-Runtime](Guest-Runtime)：ELF 与 syscall 模型，和真实 U-mode 路径分开 |
| course_os_scheduler_timing_contract.md | [Guest-Scheduling-and-Input](Guest-Scheduling-and-Input)：离线 timing 与在线调度分别说明 |
| course_os_uart_interrupt_input_design.md | [Guest-Scheduling-and-Input](Guest-Scheduling-and-Input)、[Platform-MMIO](Platform-MMIO)：FIFO 与 IRQ 生命周期 |
| debug_frontend_integration.md | [Debug-and-Lab](Debug-and-Lab)：调试链路、snapshot、终端与装载接口 |
| minimal_interactive_os_design.md | [Debug-and-Lab](Debug-and-Lab)、[Guest-Runtime](Guest-Runtime)：monitor 与 guest shell 分工 |
| npu_tpu_accelerator_direction_design.md | [AI-Accelerator](AI-Accelerator)、[AI-Tasks-and-Profiling](AI-Tasks-and-Profiling)：既有设备与 workload 范围，远期提案失效 |
| phase3_ooo_execution_model_design.md | [Pipeline](Pipeline)：rename、ROB、LSQ 与最小 OoO 边界 |
| phase4_preparation_design.md | [Simulator](Simulator)、[Memory-System](Memory-System)、[JIT-DBT](JIT-DBT)：保留结构原则，纠正陈旧 cache 状态 |
| pipeline_speculation_contracts.md | [Pipeline](Pipeline)：fault、IRQ、squash 与退休合同 |
| platform_mmio_contract.md | [Platform-MMIO](Platform-MMIO)：地址与寄存器，纠正 TX-only UART 旧表述 |
| post_wave7_ai_user_tasks_npu_performance_design.md | [AI-Tasks-and-Profiling](AI-Tasks-and-Profiling)：四类任务、memory plan、timing 与 profile |
| post_wave7_frontend_lab_product_design.md | [Debug-and-Lab](Debug-and-Lab)：已落地路由与接口，视觉改版计划失效 |
| post_wave7_linux_distribution_platform_design.md | [Linux-Platform](Linux-Platform)：board/probe 与验证边界，FP 修补流水账合并 |
| regression_completion_criteria.md | [Verification](Verification)：保留入口与证据含义，废除旧阶段完成规则 |
| simulator_evolution_observability_schema_design.md | [Observability](Observability)：事件 schema、producer 与 profile |
| spike_differential_validation_design.md | [Verification](Verification)：外部 oracle、parser、比较与资产契约 |
| template.md | 删除：旧模板属于已废除工作流，不生成替代模板 |
| vector_ml_workload_direction_design.md | [Vector](Vector)：V-lite、内存跨度校验与 workload 范围 |
| wave5_cache_memory_system_design.md | [Memory-System](Memory-System)：region、DMA、L1D 与 shadow cache |
| wave6_jit_dbt_readiness_design.md | [JIT-DBT](JIT-DBT)、[Observability](Observability)：dry-run 与显式 executable harness 分开 |
| wave7_productization_and_showcase_design.md | [Debug-and-Lab](Debug-and-Lab)：保留浏览器接口，课程展示与阶段计划失效 |
| wave7_remote_cloud_dev_environment_design.md | [Deployment](Deployment)：保留部署支架，旧远端专属开发规则废除 |

旧计划不自动恢复为 GitHub Issue。各页保留支持范围与限制，没有据历史 checklist 声称完整 ISA、通用发行版、全功能编译器或通用 AI runtime。

## 验证记录

迁移对照了源码、测试与构建入口。本轮实际检查：18 个页面的 Wiki 内链与 66 个源码链接有效；56 个 Make target 可解析（`make -n`，不是运行通过）；28 份旧设计全部有去向。`cd frontend && node --test` 为 169 通过、1 个外部 Linux 场景跳过；`cd myCPU && make test-verification-layers` 与 `git diff --check` 通过。

NexusKit 审查覆盖契约准确性、项目规则、Agent 指引和前端测试；没有以单元审查声称穷举所有 ISA、syscall 或 AI op × dtype。完整 C++ 回归、慢速 guest、真实 Linux / OSComp / Spike 与远端服务不在本轮实跑范围。
