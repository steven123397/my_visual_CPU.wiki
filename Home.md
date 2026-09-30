# myCPU 架构 Wiki

myCPU 是已可运行的 RISC-V 系统模拟器原型。本 Wiki 记录现行模块职责、接口、行为契约、设计取舍和验证入口；开发待办由 [GitHub Issues](https://github.com/steven123397/my_visual_CPU/issues) 承载，当前工作看仓库的 `docs/current.md`。

## CPU 与平台

- [模拟器结构与共享语义](Simulator)
- [流水线、推测与退休](Pipeline)
- [平台 MMIO 契约](Platform-MMIO)
- [内存、DMA 与 cache](Memory-System)
- [V-lite 与向量 workload](Vector)

## 系统运行

- [Guest runtime 与 Course OS](Guest-Runtime)
- [调度与 UART 输入](Guest-Scheduling-and-Input)
- [Linux-compatible guest ABI](Linux-Compatibility)
- [真实 Linux 与发行版验证边界](Linux-Platform)

## 设备、工具与实验

- [AI accelerator 设备与提交协议](AI-Accelerator)
- [AI task、memory plan 与 profile](AI-Tasks-and-Profiling)
- [调试链路与浏览器 Lab](Debug-and-Lab)
- [事件与执行观测](Observability)
- [JIT / DBT opt-in 原型](JIT-DBT)
- [验证入口与证据范围](Verification)
- [远端部署支架](Deployment)

## 资料来源与维护

首次迁移于 2026-09-30 对照仓库实现整理，代码基点为 [27fb764](https://github.com/steven123397/my_visual_CPU/commit/27fb764e7b95ef356e01ba4d3844c3e382f0a02e)。本轮没有重跑完整 C++ 回归、外部 Linux / Spike 或远端部署；静态核对和运行结果分开记录。28 份旧设计的去向见 [迁移记录](Migration)。

维护规则仅在仓库根 `AGENTS.md` 声明。改变已记录契约时更新相关页面，说明代码版本与实际验证；旧路线图和阶段完成记录不构成当前能力或优先级。CI、GitHub workflow 与 Codespaces 留待后续讨论。
