# 验证入口与证据范围

## 职责与范围

验证围绕已声明的语义与风险选择，不以 case 数量或旧课程阶段判断完成。实际执行、静态检查、历史结果和缺资产跳过必须分别说明。仓库当前没有 CI / GitHub Actions workflow；本页不创建它们。

## 结构与数据流

| 入口 | 用途 |
|---|---|
| make test-fast-smoke | 默认不依赖外部资产的快速检查 |
| make test-standard-regression | 标准回归及关键 pipeline guardrail |
| make test-slow-guest | guest / pipeline guest / xv6 shell 等耗时验证 |
| make test-opt-in-external | 外部 Linux/rootfs/Spike 等显式资产验证 |
| make test-verification-layers | 分层 target/依赖图元检查，不替代实际回归 |
| make test / make test-pipeline | simulator/reference 与 pipeline 回归入口 |
| frontend: node --test | Node / API / frontend 与可用真实 e2e |

这些是可选验证入口，不重新建立每次修改都跑全矩阵的旧规则。按变更涉及的合同选择最窄有效检查，跨边界再扩大；真实 bug 保留可复现回归，重复已有断言的低收益变体不必新增。

## 对外契约

### 外部资产

真实 Linux Image、发行版 rootfs、Spike 和 OSComp 不是默认自包含资产。不同入口有不同缺资产行为：未 opt-in 可以 SKIP；已显式 opt-in 却缺失/坏资产通常 fail-closed。不能一概把 skip 写成运行通过，或把 diagnostic success 当程序成功。

### Spike differential

shared Scenario / FinalState 由 myCPU functional runner 与 Spike adapter 执行同一 host 微场景。adapter 生成合法 ELF、bootstrap 初始状态，通过 debug script 采集 final state；returning trap handler 额外采首个 trap checkpoint。

比较 PC、halted/timed_out、privilege、GPR、tracked CSR、watched memory、trap summary；首次 trap 仅比较最小 summary。instret 不作跨 runner 相等断言，bootstrap 会引入额外指令。CSR mask 和 bootstrap 噪音归一必须有明确语义理由，不能掩盖差异。

parser 严格核对字段数量与 privilege 唯一性，未知非空输出失败；仅受控 prompt/echo 可忽略。不支持的 configure hook、platform fixture、initial misa、watch 形状等在 adapter 入口拒绝，不静默丢弃。

这是 device-free final-state/checkpoint oracle，不覆盖设备 side effect、guest 全系统或 pipeline 内部 trace。不是逐提交 trace differential。

```sh
cd myCPU
make test-host-spike_differential_smoke  # helper/parser 自测，无需 Spike
SPIKE_PATH=/path/to/spike make test-host-spike_differential
```

Spike 路径优先 SPIKE_PATH、其次 SPIKE_BIN、最后 spike；`SPIKE_DIFF_KEEP_TEMPS=1` 保留临时资产便于诊断。

## 关键设计取舍

本地 differential 保护 backend 一致性，Spike 提供独立外部交叉验证；它们都不能替代支持范围定义。外部 gate 与默认 gate 分开，使日常维护不依赖个人镜像和机器环境。

## 实现与验证入口

- [Makefile](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/Makefile)
- [Spike 规格/runner/compare](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/tests/host/spike_differential)
- [前端测试](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/frontend/tests)

本轮迁移的运行结果与未验证项见 [Migration](Migration)；未来开发在交付记录中注明实际命令与结果，不把本页当持续测试流水账。
