# 现有远端部署结构

## 职责与范围

仓库 `deploy/` 已有单服务器开发/验证环境的脚手架。本页解释已存在的组件；未连接远端主机验证当前服务、域名、证书或资产，不据此宣称线上可用。本轮不推进 CI、workflow 或 Codespaces。

## 结构与数据流

```text
browser -> nginx（TLS / HTTP / WebSocket）
        -> loopback Node debug server（systemd）
        -> 本机 mycpu --debug-cli 子进程 / AI profile
远端 shell -> build / tests / opt-in Linux / Spike
```

现有部署文档约定 `/srv/apps/my_visual_CPU/repo`，runtime-assets、logs、tmp 放在其外部同级目录；这是脚手架默认值，不是所有开发机强制路径。

## 对外契约

- Linux Image/rootfs/DTB、Spike、凭据及主机环境配置不作为仓库资产，不制造假的 Image 或外部工具。
- service 示例监听 `127.0.0.1:4173`，nginx 反代 `/api/` 与 `/ws`；debug CLI 不直接公网暴露。
- checked-in env 示例开启 auth 且 password hash 空，直接复制会 fail fast，需要合法 scrypt hash。明确无认证开发部署需同时选择 AUTH_ENABLED=0 与 PUBLIC_UNAUTH_OK=1。
- 当前认证层无公开注册、限制会话，mutating action 使用一个 active controller；其他会话观察，不等价于独立多租户 simulator 隔离。
- terminal buffer、run/boot/profile timeout、session 和临时文件生命周期由实际 runtime/service 配置控制；旧设计建议的上限不能冒充已实施值。
- `remote_smoke.sh` 用于远端 health 与资产 gate；本地测试或服务启动成功不证明真实 Linux/Spike 或公网反代通过。

## 关键设计取舍

单机子进程模型复用本地调试路径，外部资产与部署凭据留在主机。所有旧“必须在远端执行”“本地只做提交”等流程约束已随旧规则废除；具体操作按当前任务现场决定。

## 实现与验证入口

- [部署说明](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/deploy/README.md)
- [环境示例](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/deploy/env/mycpu-frontend.env.example)
- [systemd](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/deploy/systemd/mycpu-frontend.service)
- [nginx](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/deploy/nginx/mycpu.conf)
- [远端 smoke](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/deploy/scripts/remote_smoke.sh)
- [认证/controller](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/frontend/server/security.mjs)

主机操作步骤以已有 deploy 使用说明为入口；本页不复制完整安装 runbook。
