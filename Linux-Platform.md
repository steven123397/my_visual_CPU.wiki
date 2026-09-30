# Linux kernel 与发行版平台

## 职责与范围

模拟器的真实 Linux kernel / rootfs 路径独立于 [Linux Compatibility](Linux-Compatibility)。默认 backend 为 functional；pipeline probe 和 JIT 研究不能被外推为完整 Linux runtime 支持。

## 结构与数据流

```text
外部 Image / rootfs / bootargs
  -> linux_proto board / DTB / virtio-blk
  -> debug CLI / probe
  -> serial shell 与分项 runtime profile
  -> 可选 frontend 场景（消费真实 readiness）
```

## 对外契约

### 资产与运行入口

真实 kernel、发行版 rootfs 与可选 initramfs 是外部资产，不入 Git。仓库生成的最小 rootfs 不能当作标准发行版证据。runtime 显式 opt-in，资产与 expect 配置不足不能伪造 boot 成功。

```sh
cd myCPU
MYCPU_RUN_LINUX_DISTRO_RUNTIME=1 \
MYCPU_LINUX_DISTRO_RUNTIME_IMAGE=/path/to/Image \
MYCPU_LINUX_DISTRO_RUNTIME_ROOTFS=/path/to/rootfs.ext4 \
MYCPU_LINUX_DISTRO_RUNTIME_PROMPT='expected-prompt' \
MYCPU_LINUX_DISTRO_RUNTIME_COMMAND='cat /etc/os-release' \
MYCPU_LINUX_DISTRO_RUNTIME_EXPECT='expected-distribution-id' \
make test-host-run_debug_cli_probe_linux_distribution_runtime
```

可选 bootargs、commands 与 profile 由 probe 测试入口解释。profile 包含 filesystem_consistency、tty_login_probe、process_control、filesystem_persistence、fs_state_guardrail。写盘测试使用临时 rootfs 副本保护原资产。

### 证据范围

旧文档记录过 Alpine static init / dynamic BusyBox shell，以及 Debian curated wrapper shell。它们是历史外部环境结果，本轮未重新执行，不是任意镜像或完整发行版支持承诺。

- shell 往返与 os-release 只证明相应 shell/资产组合。
- TTY profile 的 BusyBox getty autologin 不代表 init 管理 getty 或密码 login。
- process profile 的 sleep/wait/trap/退出码不代表完整 signal、job control 或压力稳定性。
- 同会话 ext4 sync/rename/readback 不代表跨 reset/reboot 持久性。
- FP 执行经过 timer/trap/child roundtrip 后仍正确，不能替换成任意瞬间 FS 必须 DIRTY 的断言。

### ISA / capability

FPR raw state、浮点 load/store、RVC FP、算术/convert/compare/minmax/FMA 等有已实现子集和定向回归。三源 FMA 与 int-to-FPR 输入应使用共享语义；pipeline 保守阻塞 older FP pending。fcsr 的 frm/fflags alias、FS/SD 与 commit 需保持一致。

DTB riscv,isa、boot log、cpuinfo/hwcap 与 user ELF ABI 是不同证据面，应共同核对，不能从一条 awk 输出宣称完整 F/D。完整 rounding、NaN、异常矩阵与所有三源 hazard 未由旧逐条进度记录证明。本页不复制旧文档互相冲突的“尚未支持 / 本轮已补齐”流水账，具体编码范围以源码和回归为准。

## 关键设计取舍

以真实 guest 触发的平台缺口推进，保持 kernel/rootfs 外部依赖和支持层级透明。网络、完整包管理、图形桌面、任意上传、多核与完整 F/D 均未由这些 smoke 启用。

## 实现与验证入口

- [Linux workload](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/workloads/linux_proto)
- [probe](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/workloads/run_debug_cli_probe.py)
- [浮点语义](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/floating_ops.cpp)
- [ISA 回归](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/tests/host/instruction_semantics_smoke.cpp)
- [pipeline 回归](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/tests/host/pipeline_backend_smoke.cpp)

默认可运行 `make test-host-run_debug_cli_probe`；真实发行版相关 target 全部按配置 opt-in，见 [Verification](Verification)。
