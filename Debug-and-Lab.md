# Debug 协议与浏览器 Lab

## 职责与范围

原生 HTML/CSS/ESM 前端与 Node 服务提供本地实验工作台，连接 `mycpu --debug-cli`。UI 只消费真实 snapshot、manifest、diagnostics、terminal 和受控 action，不解释第二套执行语义。

## 结构与数据流

```text
browser app
  -> debug_server.mjs -> debug_server_runtime.mjs（queue/run loop/generation guard）
  -> debug_cli_session.mjs -> mycpu --debug-cli（单行 JSON）
  -> DebugSession -> Machine -> backend/debug snapshot
```

站点 `/` 为项目入口、`/console` 为 Lab、`/docs` 为用户说明。Lab 用 navigator、session bar、primary stage、inspector stack、evidence/boundary drawer 组织 System/Linux/Machine/AI/Runtime 场景；scenario metadata 只补展示信息，不替代 manifest 或 readiness。

## 对外契约

### 会话与 terminal

Load/Run/Pause/Step/Reset/Terminate 操作归属会话。terminal 是 session 状态，不只是 snapshot 字符串：buffer/nextOffset、connection、pending input、focus、loaded session 分开处理。load/reset 清 buffer 与 offset；折叠 terminal 只改布局。

输入经 Node -> UART RX，输出来自 UART TX；prompt/echo/命令在 guest 解释。命令完成等待当前 offset 之后的新 prompt，不能匹配旧 prompt 提前完成。

interactive_os 是 polling 的独立 monitor，支持 help/echo/time/uptime、disk info/read、regs/peek/pagewalk/pte dump/halt；没有文件系统/网络/用户应用平台承诺。Course OS shell 与真实 Linux serial console 是不同 workload。

### Snapshot 与控制

暂停时，Machine 的有效非 x0 `set_gpr` 写入架构 GPR 后同步后端；pipeline 丢弃未提交工作，从架构 PC 恢复，重命名与物理寄存器视图同步到提交状态。DebugSession、JSON `set_gpr` 和启动参数共用这一入口。非法名称或未加载镜像先失败，x0 无效果；这次调试干预本身不执行 guest、不推进 cycle/instret/mtime、不访问 Bus 或设备，不清除已提交 RAM/MMIO、退休历史或累计 profile。

此契约仅覆盖 GPR setter；CSR/内存调试入口没有同样的新增承诺。推测 cache/TLB/A 位效果不逆转；丢弃在途工作会改变后续模型周期，不承诺干预前后逐周期等价。

本地未发布修复：代码 `999832c`；V2 八项 Make 目标通过，machine_loader_reset 包含两后端多暂停位置、RAM/MMIO 恢复和真实协议回归，debug CLI 沿用 30 秒预算。组合验收见主仓库 `docs/reviews/system-software-trust-fixes.md`；尚未推送代码或本 Wiki。

观察面包含 pipeline/ROB/LSQ/predictor、GPR/CSR/trap、bus/devices、SEW/VL/raw vector、L1D/shadow cache、profile 与 observation event。Evidence Drawer 优先读后端 event，缺失才 fallback legacy profile。

`set_memory` 仅允许 mapped RAM，拒绝 MMIO/side effect；`set_csr` 拒绝未实现或只读 CSR；break_at 提供受控 PC breakpoint，不能外推为完整 IDE 调试器。当前 C++ DebugSession 可保存断点列表，前端的入口能力以实际 UI/API 为准。

`elfPath` 仅配置允许目录内文件，越界错误不泄露宿主路径；`elfBase64` 有大小限制和临时文件清理。它是本地受控调试能力，不是公网任意镜像托管。任意模型上传、多断点条件表达式、trace studio 等不由现有入口自动支持。

### 可信查询与有界采集

正式 C++ Machine/DebugSession 和 `mycpu --debug-cli` 支持 `inspect-memory`、`inspect-page`、`capture-start`、`capture-stop`、`capture-clear`、`capture-read`。查询与导出只读，不消费或追加记录；新响应独立使用 `schema_version=1` 和 capabilities，保留原 snapshot/step/run 格式。地址、SATP、值、ID、cycle/instret 和采集计数使用十六进制字符串；不存在的 PA/值为 null，和数值零有区别。RAM bytes 是按地址递增的十六进制字节串。

采集仅 functional/单 hart；容量默认 4096，范围 1 至 65536，满后保留前缀、丢弃新记录并统计 dropped，执行继续。过滤按 operation、有效特权、精确 SATP、VA 半开区间相交组合为 AND。元数据分别说明 attempted、filtered、recorded、dropped、unsupported、首末 ID 和配置；covered window 完整性受 dropped/unsupported 限制，排除类别始终显式列出。

生命周期 idle → recording → stopped；stop 幂等，clear 仅允许非 recording，start 要求先清空旧结果。capture_id 在进程内不复用；instruction_id 在本次采集内包含过滤掉的支持尝试。游标由 capture_id、position、upper 构成，每页最多 256 条；首次读固定上界，继续运行后可从旧位置建立新的读取上界。clear 后旧游标失效。记录带机器代次，停止后 reload/reset 保留旧结果，成功 load 才推进代次。DebugSession 在候选机器完成配置及 payload/GPR replay 后才发布；失败 load/reset 保留旧机器、配置与代次。

recording 期间 load/reset、payload、setter、UART 注入、planner/JIT 请求在副作用前拒绝；step/run、断点和纯查询可用。此限制保护正式控制接口，C++ 的底层可变 CPU/Bus/设备访问仍由调用者遵守约束。JSONL 由调用者保存元数据与分页记录，协议不接受宿主输出路径。

示例命令：

```json
{"cmd":"inspect-memory","addr":"0x80000000","size":8}
{"cmd":"inspect-page","addr":"0x2000","access":"store","satp":"0x8000000000087fff","privilege":"U"}
{"cmd":"capture-start","capacity":16,"operation":"store","privilege":"U","satp":"0x8000000000087fff","va_begin":"0x2000","va_end":"0x3008"}
{"cmd":"step_cycle","count":1}
{"cmd":"capture-stop"}
{"cmd":"capture-read","capture_id":"0x1","position":0,"limit":256}
```

返回 capture_id 以实际 start 响应为准；显式 SATP 示例只说明格式。U4 `a74e083`、U5 `9f6bd73` 已本地提交，CLI/parser、Python 94 通过/9 外部 skip、前端 172 通过/1 外部 skip。上述命令未接入浏览器服务 action，不自动扩大远程入口；本轮未交付 PID 自动解释或前端时间线。最终组合验收见主仓库 `docs/reviews/trusted-observation-capture.md`；Wiki 未发布。

### 产品表达

所有 expected marker、ready/gated 状态与结果均来源于实际合同。产品页面可简述体验，工程架构只维护在 Wiki，不再链接旧 design/status。首页四张截图是前端静态资产。旧课程叙事、配色规定、Wave 路线与页面改造步骤均不作为长期开发规则。

## 关键设计取舍

guest 负责交互语义，runtime 负责并发与会话生命周期，browser 负责呈现。按场景裁剪 inspector 保持扫描效率；远端认证/controller 模型见 [Deployment](Deployment)，不能从本地能力推断多用户隔离。

## 实现与验证入口

- [server](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/frontend/server/debug_server.mjs)
- [session runtime](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/frontend/server/debug_server_runtime.mjs)
- [DebugSession](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/debug/debug_session.cpp)
- [monitor](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel/monitor.c)
- [前端使用说明](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/frontend/README.md)

```sh
cd frontend && node --test
cd ../myCPU && make test-host-debug_cli_smoke test-host-interactive_terminal_smoke
```
