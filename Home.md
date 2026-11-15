## CANN Ascend C 算子优化案例

这里汇总 **67 个 Ascend C 案例**，覆盖分块、数据搬运、Cube–Vector 流水、同步、量化和算子融合。项目面向 Ascend A2（910B）与 A3，具体设备与 CANN 版本依据按案例记录。

| 如果你想 | 从这里开始 |
| --- | --- |
| 按算子查源码、接口或原始报告 | [案例索引](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/wiki/%E6%A1%88%E4%BE%8B%E7%B4%A2%E5%BC%95) |
| 确认某个案例适用的芯片和 CANN 版本 | [设备与版本](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/wiki/%E8%AE%BE%E5%A4%87%E4%B8%8E%E7%89%88%E6%9C%AC) |
| 按优化手法读实现 | [优化阅读路线](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/wiki/%E4%BC%98%E5%8C%96%E9%98%85%E8%AF%BB%E8%B7%AF%E7%BA%BF) |
| 对照基线、输入形状与计时口径 | [性能证据](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/wiki/%E6%80%A7%E8%83%BD%E8%AF%81%E6%8D%AE) |

**第一次读源码**，可以从 Add LayerNorm 的 [Host Tiling](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/blob/f5ae98458b8989ac79eb8d0ff09e41bfdeb82ee7/01-add-layernorm/code/op_host/add_layer_norm_tiling.cpp#L674) 和 [Kernel 分派](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/blob/f5ae98458b8989ac79eb8d0ff09e41bfdeb82ee7/01-add-layernorm/code/op_kernel/add_layer_norm.cpp#L21) 对照阅读。想看完整实验迭代，可从 [mHC Sinkhorn](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/blob/f5ae98458b8989ac79eb8d0ff09e41bfdeb82ee7/14-contest-mhc-sinkhorn-a2/docs/mhc_sinkhorn_optimization.md) 开始，跟踪向量化、步进 DMA 和逐形状测量。

案例源码与原始资料分别位于主仓库各案例的 `code/` 和 `docs/`。完整的构建与运行环境由对应上游工程提供。Wiki 的案例链接固定到 [本次整理使用的主仓库提交](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/blob/f5ae98458b8989ac79eb8d0ff09e41bfdeb82ee7/README.md)，便于把源码和报告放回同一版本核读。

[主仓库](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases) · [当前 README](https://github.com/HyosungSink/CANN-AscendC-optimization-Cases/blob/main/README.md)
