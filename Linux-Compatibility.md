# Linux 用户态兼容路径

## 职责与范围

Linux compat 是 Course OS guest 内独立的 Linux 用户态 ABI 路径，不能与模拟器运行真实 Linux kernel 混淆。它提供受限 rootfs、ELF、syscall 与真实 U-mode 执行；不承诺完整 Linux ABI、动态链接、TTY、signal/futex 或工具链。

## 结构与数据流

```text
course-os shell
  -> 内置命令 / Course OS catalog 优先
  -> linux <path-or-command> 或 rootfs PATH fallback
      -> linux_compat rootfs -> loader/VM -> U-mode
      -> ecall 按 process ABI -> linux_compat syscall
      -> exit / failure -> 同一 course-os prompt
```

process ABI 区分 Course 与 Linux compat，跟随 FD、地址空间、trap context、crash 和退出。课程模块不能因 Linux 扩展而变成另一套 Linux ABI。

## 对外契约

### Rootfs 与 overlay

builtin provider 为默认自包含回归；external provider 从显式目录/ext4 提取真实 RV64 ELF 与所需 loader/shared assets，生成 C provider 与 JSON manifest。metadata 用于 stat/getdents/seek，缺 required asset 必须失败；缺 optional loader 在对应真实执行时诊断。

writable upper overlay 与只读 lower 分开，创建、truncate、write/readback、metadata、rename/unlink 等只在当前 guest session 内生效，fsync/sync 的最小 no-op 语义不等价于宿主回写或磁盘耐久性。

### ELF、syscall 与诊断

静态 RV64 ET_EXEC 真实执行使用 PT_LOAD、用户栈 argv/envp/auxv、U-mode ecall 与 exit_group。ET_DYN/PT_INTERP 路径只承诺已覆盖的最小 loader 行为；main/interpreter mapping、load bias、entry/phdr 与 auxv 必须可诊断，未支持 relocation/TLS/ABI 失败，不能假成功。

syscall 按目标真实 trace 扩展，未知 syscall 返回诊断而非伪成功。失败尽量包含 argv、rootfs source、resolved path、ELF type/interpreter、PC、syscall/errno/trace、exit/reason。host-only 缺 real-exec context 不能回退到固定 help 文本作为成功。

### 工具 workflow 的限度

历史 external workflow 覆盖 git/vim/gcc driver 的若干本地路径，但 gcc 成功后生成的 a.out 可来自明确的 overlay artifact shim，再经普通 loader 执行。该 shim 验证 cwd、overlay、路径和 loader，不证明真实 cc1/as/ld 子进程编译链。网络 git、完整 Rust 编译、完整 fork/exec/wait/signal/TTY 不从 help-run 或该 workflow 外推。

### OSComp 外部验证

`test-host-course_os_oscomp_basic_smoke` 仅为基础子集：BusyBox help/echo、git help-run、missing path 和诊断。rootfs 环境变量未设置时清晰 SKIP；显式设置但坏路径、缺 required asset 或工具则失败。

required `/bin/busybox`、`/usr/bin/git`；loader 与依赖按 provider 收集。optional `MYCPU_OSCOMP_TESTSUITS` 如设置必须有效。只有真实 resolved path、`rootfs=external`、`exec=real`、`exit=0`、对应输出与新 prompt 都成立，才记程序执行通过；清晰 fail-closed 是诊断证据，不是 OSComp 通过。

## 关键设计取舍

ABI 分流、默认 builtin、trace-driven syscall 与显式 shim 边界使支持声明可核实。旧 Stage 5~13 路线不构成当前任务或优先级。

## 实现与验证入口

- [real-exec](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel/linux_compat_exec.c)
- [guest kernel 兼容模块](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel)
- [external workflow smoke](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/tests/host/course_os_linux_compat_external_workflow_smoke.cpp)

```sh
cd myCPU
make test-unit-course_os_stage9_linux_compat_exec test-unit-course_os_stage11_linux_compat
make test-host-course_os_linux_compat_minimal_elf_smoke
# 显式外部资产；本轮没有执行真实 rootfs 验证
MYCPU_COURSE_OS_LINUX_COMPAT_ROOTFS=/path/to/rootfs make test-host-course_os_oscomp_basic_smoke
```
