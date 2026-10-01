# 验证入口与证据范围

## 职责与范围

验证围绕已声明的语义与风险选择，不以 case 数量或旧课程阶段判断完成。实际执行、静态检查、历史结果和缺资产跳过必须分别说明。日常与手动完整 GitHub Actions 已发布，并通过真实托管 runner 验收。

## 结构与数据流

| 入口 | 用途 |
|---|---|
| make -j2 build-ci-core | 准备全部默认 unit、核心 host、split FP 和 debug guest 资产，不执行测试 |
| make test-unit-all | 实际执行 UNIT_TEST_NAMES 中的全部默认 unit |
| make -j1 test-ci-core | 全部默认 unit 与 Makefile 中的核心 host，串行执行 |
| make test-fast-smoke | 默认不依赖外部资产的快速检查 |
| make test-standard-regression | 标准回归及关键 pipeline guardrail |
| make test-slow-guest | guest / pipeline guest / xv6 shell 等耗时验证 |
| make test-opt-in-external | 外部 Linux/rootfs/Spike 等显式资产验证 |
| make test-verification-layers | 分层 target/依赖图元检查，不替代实际回归 |
| make test / make test-pipeline | simulator/reference 与 pipeline 回归入口 |
| frontend: node --test | Node / API / frontend 与可用真实 e2e |

这些是可选验证入口，不重新建立每次修改都跑全矩阵的旧规则。按变更涉及的合同选择最窄有效检查，跨边界再扩大；真实 bug 保留可复现回归，重复已有断言的低收益变体不必新增。

## 对外契约

### 云端验证

日常配置使用 `pull_request`、推送 `main` 和 `workflow_dispatch`，core 与 frontend 在独立 Ubuntu 24.04 x86-64 runner 构建。前端使用 Node 24，构建 simulator 与 hello、interactive_os、course_os_shell 三个 guest 映像后运行完整默认 Node 测试。仅同一 PR 的旧运行会被取消；main 和手动运行保留各自 run。

完整配置仅手动运行，在同一 job 内串行执行 `test-standard-regression` 与 `test-host-xv6_shell_smoke`。xv6 源码来自仓库，外部 Linux / rootfs / Spike gate 不纳入本轮默认验证。

workflow 使用只读 token、无持久 checkout 凭据、完整 SHA 固定的官方 Action。构建与测试日志保留真实退出码，失败后仍尝试上传；job 摘要记录 run ID / attempt、实际 checkout SHA、PR head SHA、各阶段结果，日志 artifact 保留 14 天。取消或 runner 终止可能阻止上传，不能因此推断运行成功。

首次手动触发需要 workflow 已进入默认分支。开发者按改动执行本地相关验证，广泛回归可复用对应版本、run 与 attempt 的云端证据；未验证、skip、失败和取消不能记为通过。CLI 运行与下载命令见主仓库 README。

guest / xv6 构建对编译器探测显式 `zicsr` / `zifencei` 扩展名称支持：GCC 10 保留旧参数，GCC 13 显式声明。xv6 boot / functional profile gate 保留 GCC 10.2 和 Ubuntu GCC 13.2 两套完整精确基线；boot gate 从同一内核生成的 `kernel.sym` 中定位已审计布局，未知布局明确失败，不从实测值生成期望或放宽为范围断言。

xv6 shell host 默认墙钟上限为 1200 秒，可通过 `XV6_SHELL_SMOKE_TIMEOUT` 覆盖。两代内核完整序列实测约 508 / 470 秒，启动内存填充即约 296 / 260 秒，原 300 秒上限不足。guest 步数预算与全部 shell 断言保留；阶段耗时写宿主日志，超时输出最后阶段后仍失败。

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

- [Makefile](https://github.com/steven123397/my_visual_CPU/blob/f69ea75b24deb6a2192452b8b970673b84a9ea8b/myCPU/Makefile)
- [日常 CI](https://github.com/steven123397/my_visual_CPU/blob/f69ea75b24deb6a2192452b8b970673b84a9ea8b/.github/workflows/ci.yml)
- [手动完整回归](https://github.com/steven123397/my_visual_CPU/blob/f69ea75b24deb6a2192452b8b970673b84a9ea8b/.github/workflows/regression.yml)
- [Spike 规格/runner/compare](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/tests/host/spike_differential)
- [前端测试](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/frontend/tests)

本轮迁移的运行结果与未验证项见 [Migration](Migration)；未来开发在交付记录中注明实际命令与结果，不把本页当持续测试流水账。

CI 首轮交付为 `cd65827`，新旧工具链兼容修复为 `e608911`，xv6 精确基线修复为 `97fddea`，shell 预算与超时日志修复为 `f69ea75`，均已发布。统一审查修复了隐藏日志目录被上传 Action 排除的问题；云端验收中的工具链差异与墙钟预算不足经复现和针对性复核处理，没有修改模拟器语义或删减断言。

代码 SHA `f69ea75b24deb6a2192452b8b970673b84a9ea8b` 的 [日常 run 36797856401 / attempt 1](https://github.com/steven123397/my_visual_CPU/actions/runs/36797856401/attempts/1) 两个 job 成功，artifact 已由 gh 下载并核对实际 checkout SHA：61 默认 unit、20 host；前端 169 通过、1 外部 Linux console skip。Ubuntu 24.04 x86-64、host GCC 13.3、RISC-V GCC 13.2、Python 3.12，前端 Node 24。

同一 SHA 的 [完整 run 36797868411 / attempt 1](https://github.com/steven123397/my_visual_CPU/actions/runs/36797868411/attempts/1) 成功，用时 16 分 31 秒，artifact 已下载并核对。标准 functional / pipeline 回归通过，debug probe 99 项、9 个外部 skip；xv6 shell 实际执行全部 16 条命令，含 forktest / stressfs。云端启动为 304.651 秒，完整 shell 阶段总耗时 535.740 秒，印证原 300 秒预算不足。未提供真实 Linux / OSComp / Spike 外部资产运行证明，也未实跑 fork PR。

隔离 PR #3 的 [故障 run 36738372503 / attempt 1](https://github.com/steven123397/my_visual_CPU/actions/runs/36738372503/attempts/1) 在 unit 明确返回 7 后 core 失败，日志成功下载；实际 merge checkout 为 `e2e0df8fafa3cb014a50a8cdb98274813d75df02`，PR head 为 `358135abdda0b60724762081caac427d6279e575`。同一 PR 的前一 run `36738356921/1` 已取消。PR 已关闭、分支与临时 worktree 已删除，故障代码未合入 main。
