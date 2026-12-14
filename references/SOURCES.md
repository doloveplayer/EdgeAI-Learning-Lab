# References & Sources

本文件记录学习过程中引用的论文、官方文档与开源源码仓库。正式研读时须固定 **版本 / Commit Hash / 访问日期**，以保证结论可溯源（证据等级：`Source`）。

## 预选核心资料（源自 ROADMAP v1.0）

| 阶段 | 名称 | 类型 | 链接 | 固定版本 / Commit | 访问日期 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| M02 | CUDA C++ Best Practices Guide | 官方文档 | https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/ | 待固定 | - | GPU 性能优化规范 |
| M02 | NVIDIA CUTLASS | 开源源码 | https://github.com/NVIDIA/cutlass | 待固定 | - | GEMM / Tensor Core 模板库 |
| M03 | FlashAttention (Dao et al.) | 论文 | https://arxiv.org/abs/2205.14135 | arXiv:2205.14135 | - | IO-Aware Attention 与 Online Softmax |
| M04 | llama.cpp / GGML | 开源源码 | https://github.com/ggml-org/llama.cpp | 待固定 | - | 端侧 LLM 引擎、量化与后端调度 |
| M04 | MNN | 开源源码 | https://github.com/alibaba/MNN | 待固定 | - | 端侧通用推理引擎 |
| M04 | Apache TVM | 官方文档 / 源码 | https://tvm.apache.org/docs/ | 待固定 | - | TensorIR 与编译器调度 |
| M04 | MLIR | 官方文档 / 源码 | https://mlir.llvm.org/ | 待固定 | - | 多层中间表示框架 |
| M04 | vLLM | 开源源码 | https://github.com/vllm-project/vllm | 待固定 | - | PagedAttention 与 Continuous Batching |

## 补充资料记录

（后续按课程陆续追加，格式保持与上表一致。）
