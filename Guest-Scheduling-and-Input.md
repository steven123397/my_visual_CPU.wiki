# Guest 调度与输入

## 职责与范围

离线 scheduler 计算固定任务列表统计；在线 scheduler 在 tick 上推进进程状态；console_input 将 polling 与 UART interrupt 字节统一为行输入。三者不代表完整 CPU 多进程调度或 TTY。

## 结构与数据流

```text
任务列表 -> course_scheduler_run -> offline summary / proc schedstat
timer post hook（显式安装）-> course_online_scheduler_tick -> process state / online summary
UART RX -> external post hook -> raw FIFO -> console_input_poll -> guest shell
```

## 对外契约

### 离线与在线统计

两种 scheduler 共用 FCFS/RR/CFS-lite policy 枚举，使用独立状态和 summary。在线 scheduler 持有 process table 与受限 pid 集，不拥有进程生命周期。

| 模型 | 推进规则 | cycle cost 含义 |
|---|---|---|
| offline FCFS | 消费剩余 burst | 本次 dispatch 的模拟片段 |
| offline RR/CFS-lite | min(remaining,time_slice) | 本次 dispatch 的模拟片段 |
| online | timer tick / 显式 tick | 每次 pid 切换计 1 tick |

offline 每次 run 重置 last/total switch cycle 字段，既有 policy_runs 保留累计语义。online 首次 idle->pid 计 switch；RR slice 到期 preempt，FCFS 不因 tick preempt，CFS-lite 选择最小 vruntime；blocked/zombie/dead/unused 不入 ready 选择。没有 runnable pid 时记 idle tick，不伪造 preempt。

online timer hook 仅在显式安装时工作。它改变可观察 process state，未实现完整寄存器 save/restore 或多 U-mode 进程真实并发执行。scheduler-local cycle 不是 mcycle、wall-clock 或 save/restore latency，不能换算成毫秒承诺。

### UART interrupt 与统一行规程

Course OS shell 入口已有显式中断输入安装：runtime bring-up、shell prepare、input init、绑定 external adapter、PLIC UART source、打开 RX IRQ，再输出 prompt；安装失败 panic，避免假称中断已启用。interactive_os monitor 默认 polling。

- RX/TX 共享 source 10；external post hook 在 complete 前 drain RX，FIFO 仅存原始字节，不执行命令或行编辑。
- poll 优先 raw FIFO，再 fallback UART；回显、Backspace、可见 ASCII、换行和长度检查共用一个状态机。
- FIFO 满时丢弃新字节并标 overflow；poll 返回 OVERFLOW，由 shell 输出 `line too long`。
- init 清行与 FIFO；reset 清行和 overflow，保留已排队后续字节。
- user runtime 重装 policy 且未提供新 post hook 时应保留 shell hook，避免连续 linux 命令后 IRQ 被处理但输入无人 drain。

## 关键设计取舍

post hook 显式接入避免默认 trap handler 依赖 Course OS；raw FIFO 复用 polling 行规程。scheduler 统计与完整 execution scheduler 分开，防止性能含义误读。

## 实现与验证入口

- [scheduler](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel/course_scheduler.c)
- [console input](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/kernel/console_input.c)
- [shell bring-up](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/guest/course_os_shell/main.c)

```sh
cd myCPU
make test-unit-course_os_preemptive_sched test-unit-course_os_console_input
make test-host-course_os_shell_terminal_smoke test-host-course_os_linux_compat_terminal_smoke
```
