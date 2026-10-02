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
