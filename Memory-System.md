# 地址空间、Bus 与缓存

## 职责与范围

AddressSpace 负责地址翻译、权限、fault 与 TLB；Bus 负责物理路由和 region 属性。shadow cache 是观察模型，L1D 是默认关闭、可显式启用的 data cache 模型，二者不能混用。

## 结构与数据流

```text
CPU -> AddressSpace（Sv39 / access permission）
        -> 可选 L1D（data load/store）
        -> Bus -> RAM / MMIO
设备 -> Bus::dma_read/dma_write -> 可 DMA 的 RAM span
ExecutionProfile -> memory observation / shadow cache
```

## 对外契约

### Sv39 A/D 写回

AddressSpace 在 A 位缺失或 store 的 D 位缺失时，读取当前内存 PTE 与已检查表项比较；失配则丢弃该缓存翻译，重新走页表和权限检查，不能用旧 PA 完成访问或覆盖新 PPN/权限。读取或写回失败返回原访问类型的 access fault，重查后的无效表项或权限拒绝返回 page fault。无需更新 A/D 且未 fence 的普通陈旧 TLB 行为仍保留。

比较与写回依赖当前单 hart、同线程同步 Bus 模型，两者之间不推进 guest；没有宿主多线程原子更新或跨 hart 一致性支持声明。

本地未发布修复：代码 `36f41f5`；V1 的 address_space_faults_smoke、backend_differential_smoke 与两后端 sv39_tlb_ad_bits / sv39_tlb_flush 通过。组合验收见主仓库 `docs/reviews/system-software-trust-fixes.md`；尚未推送代码或本 Wiki。

### Region 与 DMA

`Bus::describe_region()` / `describe_span()` 是物理属性来源：`kind=ram/mmio/unmapped`、`cacheable`、`dma_visible`、`has_side_effect`、`supports_burst`、`label`。span 必须完整落在一个有效设备 region，零长度或未映射 span 不视为成功。

pipeline、向量 span 预校验、cache 和设备 DMA 消费该来源，避免各自硬编码 RAM 范围。DMA transaction 携带 initiator、方向、地址、长度、burst；这只是保守设备访问合同，不代表 IOMMU、scatter-gather、多设备 coherence 或透明 CPU cache 一致性。

### L1D

- 默认 `enabled=false`；默认配置 line size 64B、capacity 64 lines。
- 只缓存 cacheable、无 side effect 的 RAM line。MMIO、unmapped、non-cacheable、跨 line 访问及不合法 span 走 bypass / 原有 fault 路径。
- store write-through；hit 更新缓存，miss 不分配 line；没有 dirty / write-back。
- 跨 line store 成功后失效重叠缓存，避免旧字节残留。refill fault 不产生有效缓存结果。
- instruction fetch、page walk 和 atomic 不走 L1D；没有 I-cache 或 cache maintenance 指令支持声明。
- payload load 按实际覆盖范围 invalidation；primary load / reset 清 line 与 counters。debug reset 复用配置，保留显式 enabled 状态。
- 顶层 `l1_data_cache` snapshot 与 `--l1d` probe 展示 load/store、hit/miss、eviction、bypass、write-through 等计数；前端只读显示，字段缺失时 fallback。

### Shadow cache 与证据

shadow cache 聚合 memory observation，不改变 RAM、guest fault 或 CPU 执行。xv6 的短 probe 信号不代表 pipeline 完整 boot；Linux dummy probe 不代表真实 Image runtime。cache counters 变化不等于宿主性能提升。

## 关键设计取舍

write-through 与显式 opt-in 限制状态空间，先守住 reference 等价；region 属性统一让向量、pipeline 和 DMA 使用同一物理分类。更重 cache、overlap 与 coherence 均未由这些准备项自动启用。

## 实现与验证入口

- [Bus](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/mem/bus.cpp)
- [region 类型](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/mem/memory_region.h)
- [L1D](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/mem/simple_l1_cache.cpp)
- [DMA transaction](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/mem/dma_transaction.h)
- [Machine loader lifecycle](https://github.com/steven123397/my_visual_CPU/blob/27fb764e7b95ef356e01ba4d3844c3e382f0a02e/myCPU/src/platform/machine.cpp)

```sh
cd myCPU
make test-unit-bus_region_contract test-unit-dma_transaction_contract
make test-unit-machine_loader_reset test-host-execution_profile_smoke
```
