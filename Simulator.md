# 模拟器结构与执行语义

## 职责与范围

myCPU 是已可运行的单 hart RISC-V 系统模拟器原型。`functional` 与 `pipeline` 共用指令语义、CPU 状态、地址空间和设备。它包含 guest runtime、系统 workload、向量子集与独立 AI 设备，不承诺完整 RISC-V 平台或所有扩展合规。

## 结构与数据流

```text
CLI / DebugSession
  -> Machine（装载、backend 选择、平台与设备生命周期）
      -> ExecutionBackend
          -> InstructionSemantics（共享指令效果）
          -> CPU（CoreState、CsrFile、TrapController）
          -> AddressSpace -> Bus -> RAM / Device
```

`functional` 提供架构结果参考；`pipeline` 在共享语义之上实现调度、推测和退休。设备行为属于设备模型，AI 张量计算不进入 CPU 指令解释器。Debug / Lab 消费真实状态。

## 对外契约

- GPR、FPR、PC、privilege、cycle、instret 与向量状态归属 CPU；CSR、trap 与地址空间有明确组件边界。
- ELF / primary binary 装载使用 staging RAM，成功后安装主映像；payload 装载要求机器已经 loaded，覆盖后失效相关 L1D line 并清理 reservation。
- backend 的结果必须服从共享 ISA 与提交边界；不允许分别修出两套指令语义。
- 块设备 transport 在绑定前选择，同一窗口只能是 SimpleStorage 或 virtio-blk；绑定后拒绝切换。
- 未支持指令、访问或资产不能通过固定输出伪造成功。

## 关键设计取舍

模块化 C++ 是对执行路径、设备、调试和 guest 复杂度增长的结构性响应。reference-first 将 ISA 正确性与微架构实验分开，便于差分验证。

相关细节见 [Pipeline](Pipeline)、[Memory System](Memory-System)、[Platform MMIO](Platform-MMIO)、[JIT / DBT](JIT-DBT)。

## 实现与验证入口

- [Machine](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/platform/machine.cpp)
- [共享语义](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/isa/instruction_semantics.cpp)
- [CoreState](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/arch/core_state.cpp)
- [AddressSpace](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/mem/address_space.cpp)

```sh
cd myCPU
make test-host-instruction_semantics_smoke test-host-backend_differential_smoke
make test-unit-machine_loader_reset test-unit-binary_loader
```

本轮静态核对了共享语义、Machine 装载和 transport 路径；测试执行证据统一见 [Verification](Verification)。
