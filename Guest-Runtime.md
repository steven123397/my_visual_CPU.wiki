# Guest runtime 与 Course OS

## 职责与范围

guest runtime 提供 supervisor bring-up、设备驱动、trap、PMM、Sv39 VM 与 user runtime。Course OS 是仍保留的实验 guest 名称，项目本身已不再定位为课程项目。

## 结构与数据流

| 层 | 职责 |
|---|---|
| 共享 runtime | console/storage/timer/trap/memory/PMM/VM 与 user task |
| course_* 模块 | scheduler、process、FD、FS、shell、ELF/libc、sync、procfs |
| stage 编排 | 在 kernel_alpha demo 串联固定验证场景 |
| 常驻 shell | 独立 course_os_shell entry，UART 输入输出 |
| linux_compat_* | 独立 Linux ABI、rootfs、ELF 与真实 U-mode 执行 |

`kernel_alpha_demo` 是一次性 marker 回归并关机；`guest_course_os_shell_demo` 是常驻 `course-os> ` 入口。二者不能通过更改同一入口互相替代。

## 对外契约

### Runtime 与错误

early bump allocator、bitmap PMM、Sv39 page-table builder、satp 切换、VM-owned page-fault policy 和本地 TLB 维护构成共享基础。trap 分发注册 interrupt/exception handler；user/kernel 地址窗口与 SUM 访问遵守权限规则。

storage metadata/readiness 与 command/error 分层；无媒体、not ready、bad magic、bad count、LBA 越界、bad command，以及 PLIC/timer timeout 分别保留负向回归。用户坏指针、bad fd/path、非法 syscall、procfs 写入与用户崩溃必须可诊断并隔离，不能一律升级 kernel panic。

### Course OS 模型

进程表表达 parent、ready/running/blocked/zombie/dead 与 fork/exec/exit/wait。FD 包含 0/1/2、文件、pipe 与只读 procfs。FS 提供路径解析、CRUD/seek、简化 B 树索引；既有回归覆盖 128 文件、64KB 文件与三层目录，这是模型验证边界，不是磁盘持久化声明。

COW 模型保留 refcount、saved/fault/copy/release 证据；用户崩溃保留 crash report。同步模型提供 semaphore/mutex 的阻塞、唤醒、owner 与误用防御，不等价于完整并发内核。

procfs 的只读观察面包括 ps/meminfo/schedstat/fsstat/syscalls/cow/crashlog、cpuinfo/uptime 和 pid 的 status/fd/maps。shell proc alias 由 guest 自己解析，浏览器不改写为假命令。

### ELF 装载与执行能力的区别

- catalog 的 5 个程序有独立手写 RV64 little-endian ET_EXEC bytes、entry 与 PT_LOAD 摘要；它们不是交叉编译器产物。
- catalog 与课程 FS `exec /absolute/path [arg]` 共用 `course_process_exec_image()`。外部课程 ELF 上限 4096B，拒绝目录、空文件、超限、坏 ELF、无合法 PT_LOAD 或无 executable entry。
- 验证成功后才释放旧页并替换 image；失败不修改旧进程映像，shell 临时子进程要回收。失败的 `exec ... && ...` 短路。
- 该 Course OS 路径主要更新进程映像模型；catalog 的输出经 libc/syscall harness，外部 ELF 路径报告 entry/exit，不能因此宣称任意 ELF 指令在 U-mode 真实执行。
- Linux compat 的真实 U-mode 路径另见 [Linux Compatibility](Linux-Compatibility)。

### 目录枚举与 shell

`course_fs_listdir` 仅列已有目录的直接子节点，按名称索引顺序，单空格分隔、换行与 NUL 结尾；空目录输出换行。缺路径、文件路径、空指针、零 buffer 或完整结果无法装入时返回 false，不截断伪成功。

ls 消费枚举，kill 消费真实 process state，mkfs 重置模型 FS；课程 shell 支持基础 pipe/redirection/script 与受控命令，并非 POSIX shell 或完整 job control。常驻 guest 内的 exit 回到 prompt；终止模拟器由 frontend session 控制。

## 关键设计取舍

保留 stage marker 是保护既有可执行回归，不是恢复课程验收或阶段规划。模型能力、真实指令执行与 Linux ABI 分开描述，避免支持声明混淆。

## 实现与验证入口

- [guest kernel 模块](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel)
- [进程与 exec image](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel/course_process.c)
- [shell](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel/course_shell.c)
- [FS](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel/course_fs.c)
- [kernel_alpha 入口](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel_alpha/main.c)

```sh
cd myCPU
make test-unit-course_os_stage3_elf test-unit-course_os_stage2_shell
make test-unit-course_os_stage1 test-unit-course_os_stage3_vm
make test-guest-kernel_alpha_demo test-guest-course_os_shell_demo
```
