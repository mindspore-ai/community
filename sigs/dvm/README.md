## SIG简介

MindSpore DVM SIG 专注于 AI 算子的实时编译与融合优化，依托 DVM（Device Virtual Machine）的微秒级编译能力，提升动态形状和即时执行（Eager）场景下融合算子的执行效率。SIG 致力于打造高效易用的算子编译与执行框架，推动 DVM 在 MindSpore、TorchNPU 等框架中的集成与应用，并为科研人员、高校师生和开发者提供技术交流、实践分享与协作开发的平台。

### 主要工作内容

1. **生态建设**

   - 对接 MindSpore 的图模式和 PyNative 模式。在 PyTorch 生态中，通过 TorchNPU 支持昇腾 NPU 上的图模式与 Eager 模式融合，通过 `torch_dvm` 支持 NVIDIA GPU 上的 Eager 模式融合。
   - 维护 C++ 和 Python 开发接口、文档及可运行示例，帮助开发者编写自定义融合算子。通过 Issue 收集模型适配需求，与社区协作开发新算子和测试用例。[算子开发指南](https://gitcode.com/mindspore/dvm/blob/master/docs/tutorial.md)

2. **功能演进**

   - 完善元算子构图、形状推导、调度、字节码生成和设备端执行流程。为不同输入形状、数据类型和张量布局补充回归用例，校验数值精度，分别测量编译耗时和执行耗时。
   - 扩展逐元素运算、广播、归约和矩阵乘的融合范围，支持切片、拼接等操作参与融合。例如，可将矩阵乘与后续的偏置加法、缩放和 SiLU 激活编入同一个算子。[矩阵乘后融合示例](https://gitcode.com/mindspore/dvm/blob/master/examples/04_matmul_post_fusion.py)

3. **竞争力特性**

   - 根据运行时的张量形状，以微秒级编译开销生成分块（Tile）级字节码，让动态图中可融合的相邻算子一次下发执行。图结构和形状固定时可复用字节码，减少重复编译。
   - 在昇腾 NPU 上，让矩阵计算单元与向量计算单元并行处理不同数据块，提高融合算子的吞吐量。在 NVIDIA GPU 上，优化线程块的任务分配和共享内存复用，减少中间结果在全局内存中的读写。

## 相关代码仓

1. DVM 编译器和设备端虚拟机的源码见 [GitCode](https://gitcode.com/mindspore/dvm)。
2. 框架侧的算子融合实现见 [MindSpore](https://gitcode.com/mindspore/mindspore) 和 [TorchNPU](https://gitcode.com/Ascend/pytorch)。
3. [DVM SIG 工作目录](./)

## Maintainers

- Gao, Xiong (DVM 项目负责人，SIG 负责人)
- Yu, Jianfeng (torch-dvm 模块负责人)

## Committers

- Hu, bin (DVM 项目核心开发者)

## Contributors

- Huang, Chengnuo (DVM 项目核心开发者)
- Xu, hui (DVM 项目核心开发者)
- Shao，Shengqi (torch-dvm 模块核心开发者)

