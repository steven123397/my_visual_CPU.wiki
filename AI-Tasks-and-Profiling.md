# AI 任务入口与 profile

## 职责与范围

受限 task spec 由 host 校验和 lowering，产生统一 graph package、runtime shape、payload、expected output 与 manifest，再交同一设备执行。frontend 只是该路径的 facade，不是编译器或设备语义来源。

## 结构与数据流

```text
task spec JSON / server whitelist template
  -> task_spec_lowering.py / pack_graph.py
  -> graph + runtime_shape + memory_plan sidecars + manifest
  -> Machine::run_ai_profile_manifest
  -> device profile_summary + expected output gate
  -> CLI / observation event / frontend result
```

## 对外契约

### 受限任务种类

| task_kind | lowering 范围 |
|---|---|
| bounded_dynamic_gemm_v1 | INT8 bounded GEMM；HTTP facade batch 1/2、8 输入列、4 输出列 |
| bounded_dynamic_cnn_v1 | INT8 conv2d -> ReLU -> transpose -> reduce_sum；HTTP input size 3/4、kernel 2 |
| bounded_dynamic_tiny_model_v1 | FP16 GEMM -> FP32 ReLU -> pool_max；batch 1/2、3 列输入 |
| static_tiny_attention_v1 | 固定 FP16 GEMM -> FP32 softmax -> FP32 GEMM；仅 value_vector[2] 输入面 |

`guest_ai_accel_demo` 是 host/guest bridge workload，不是额外 task kind。各任务固定权重、op family 和布局边界；不是任意 authoring。

envelope 必须为 JSON object、`format=ai_task_spec_v1`、合法 kind 和非空安全 basename name。拒绝未知 key、重复 key、路径分隔符与路径逃逸。source_tag 必须为 uint32，max_ticks 为 `[1,4294967295]`；JSON bool 不能假装整数。INT8、FP16/FP32 输入必须满足表示范围，浮点 finite，打包错误不能泄露为未处理 traceback。

memory plan 是 importer 内的顺序 scratchpad helper，CNN 使用 16B 对齐；不是通用 allocator。`.memory_plan.txt` 描述原图布局，`.resolved_memory_plan.txt` 描述 runtime shape 后的尺寸，二者复用设备 graph/shape 事实，不能独立发明 layout。

`POST /api/ai/custom-graph` 的 `ai_custom_graph_v1` 只开放上述 GEMM/CNN 两个受限壳。graphPackage/model/onnx 上传字段拒绝；tiny-model templates 由服务端白名单生成和校验，浏览器不直接提供设备包。

### Profile 与性能含义

profile/timing schema version 均为 1，CLI `schema=ai_profile_v1`，timing model 为 `TimedSimpleNoOverlap`：ops_per_cycle=32、tile_setup_cycles=1、DMA setup=2、bytes_per_cycle=16、allow_dma_compute_overlap=false。

设备 summary 表达以下不同事实，不可相互替代：

- 本次 timing delta：device/DMA load-store/compute/stall/queue/completion/busy cycles。
- outcome：accepted/completed、fault、retired_ops、bytes_moved、DMA load/store bytes。
- compile/shape：shape mode、runtime shape count、tensor role counts、scratchpad budget、memory plan entries/total bytes/scratchpad sum/span。
- topology/transfer plan：op/dependency/root/leaf/depth/fanin/fanout 与 load/store entries/计划 bytes。
- descriptor：token/flags/package bytes/source_tag、table span、runtime shape offset/addr/bytes。
- submission 起始 queue snapshot：base、size、depth、head/tail、configured；不是结束 MMIO 状态。
- per-op、tile count、scratchpad peak、utilization 是运行结果，不是 layout budget。

simulated cycles 是模型解释口径，不能从 wall-clock 或 counters 推断真实芯片性能。未实现真实 DMA/compute overlap、multi outstanding scheduler 或通用 NPU benchmark。

### Correctness 与生命周期

manifest input/output/expected_output 数量与图角色一致，尺寸严格校验。完成后按 output 顺序比较 expected 文件，任一内容/尺寸不符失败，不能仅写 actual 文件就宣布正确。

同一 Machine 重复 profile 前先 reset；host parse/shape failure 留默认空 summary。已接受但 timeout 的提交保留 compile/descriptor/queue 事实，不伪造完成的 timing/per-op。completion fault 保留 fault 与实际 DMA/queue/completion 结果，不伪造成功 compute 图像。guest demo、镜像 manifest 与设备自有 summary 必须共源。

## 关键设计取舍

受限 schema、共享 lowering 与 expected gate 减少输入歧义。旧任意模型、训练、overlap、完整 attention 与 Linux driver 路线仅保留为未支持边界，未自动建立待办。

## 实现与验证入口

- [task lowering](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/workloads/ai_proto/task_spec_lowering.py)
- [packer](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/workloads/ai_proto/pack_graph.py)
- [profile harness](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/platform/machine.cpp)
- [AI workload](https://github.com/steven123397/my_visual_CPU/tree/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/workloads/ai_proto)

```sh
cd myCPU
make test-host-ai_accelerator_profile_smoke
python3 workloads/ai_proto/pack_graph.py --demo-v1 --out-dir workloads/ai_proto/generated/demo_v1
python3 workloads/ai_proto/run_demo_v1.py --out-dir workloads/ai_proto/generated/demo_v1
```

Demo 脚本运行 guest bridge、custom GEMM/CNN/tiny-model 与未知 key fail-closed；静态 attention 是单独可选样例。它不是新课程展示要求。
