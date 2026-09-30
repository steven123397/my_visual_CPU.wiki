# V-lite 向量子集

## 职责与范围

V-lite 是自定义的最小 CPU 向量子集，用于指令、依赖与固定 ML workload 验证。它与独立 MMIO AI accelerator 分开，不承诺完整 RVV。

## 结构与数据流

共享 `InstructionSemantics` 产生 `VectorRequest`，functional 与 pipeline 共同消费；32 个向量寄存器各 16B，`sew_bytes` 仅为 1/2/4/8，`vl` 在 0 到 `16 / sew_bytes` 范围内。

## 对外契约

| major opcode | 分类 | 指令 |
|---|---|---|
| `0x57` | funct3=7，funct7[6:3]=1000 | vsetcfg |
| `0x57` | funct3=0，funct7=00/20/21/22 | vadd.vv / vmul.vv / vmax.vv / vdot.vv |
| `0x07 / 0x27` | funct3=0 | vle.v / vse.v |

- vsetcfg 只修改向量配置；ALU 处理前 vl 个元素，非活跃部分清零；vdot reduction 写回低 64 bit。
- memory span 长度为 `vl * sew_bytes`，little-endian 连续访问。逐字节访问前对整个虚拟范围翻译并验证 RAM 归属，拒绝 MMIO / 非 RAM；翻译 fault 保留其 fault 语义，非 RAM 为 access fault。
- 失败预校验不得消费 UART 或留下部分 RAM store。
- non-memory ALU 先 materialize、后提交；config/memory serializing，依赖规则见 [Pipeline](Pipeline)。没有独立 vector LSQ、rename、lane 时序或 memory speculation。
- snapshot 暴露 SEW/VL 和 v0..v31 raw bytes；前端是观察者。

固定 CNN workload 为 `conv -> relu`：input `[2,-1,3,4,-2,1]`、kernel `[1,0,-1,2]`，conv `[7,-9,7]`、relu `[7,0,7]`。guest demo 的 `V2OK/V3OK` 是固定回归 marker，不是通用模型支持声明。

## 关键设计取舍

受限编码、整段预校验和统一 commit 语义减小状态空间。mask、gather/scatter、浮点向量、完整 RVV 与 ML runtime 尚不在该子集内。

## 实现与验证入口

- [向量语义与预校验](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/exec/vector_ops.cpp)
- [向量回归](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/tests/host/vector_vlite_smoke.cpp)

```sh
cd myCPU
make test-host-vector_vlite_smoke test-host-vector_operator_smoke
make test-host-vector_cnn_smoke test-host-vector_pipeline_smoke
make test-guest-vector_demo test-guest-vector_cnn_demo
```
