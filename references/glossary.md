# Glossary & Conventions

记录本项目统一的术语定义、数学口径、单位规范与证据等级标准，避免跨课程概念漂移。

## 1. 计算与单位约定

- **MAC 与 FLOPs**：统一按 `1 MAC = 2 FLOPs`（1 次乘 + 1 次加）计算；引用外部口径不一致时必须显式注明。
- **存储与容量单位**：严格区分二进制单位（`KiB` / `MiB` / `GiB`，底数 1024）与十进制单位（`KB` / `MB` / `GB`，底数 1000）。
- **算术强度（Arithmetic Intensity, AI）**：计算量与访存字节数之比，单位 `FLOPs/Byte`；与硬件 Ridge Point（峰值算力 / 峰值带宽）比较判断 compute-bound 或 memory-bound。

## 2. 推理延迟与资源口径

- **TTFT（Time To First Token）**：首 token 延迟；实测时须明确是否包含排队与网络传输时间。
- **TPOT（Time Per Output Token）**：后续单 token 生成耗时；须明确首 token 的扣除方式，并区分生成 token 数与返回字符数。
- **内存维度**：严格区分 `allocated`、`resident (RSS)`、`commit`、`working set` 与 GPU `VRAM`；注意轮询采样峰值不等于真实瞬时峰值。

## 3. 知识掌握深度（K1–K4）

| 层次 | 名称 | 掌握证据 |
| --- | --- | --- |
| K1 | 理解 | 清晰定义概念，说明适用条件、局限与反例 |
| K2 | 推导 | 独立从公式、shape、数据流或状态机推出结论 |
| K3 | 实现 | 阅读或实现最小可验证模块，正确性测试通过 |
| K4 | 诊断与迁移 | 提出可证伪假设，设计对照实验并迁移至抽象 NPU/异构硬件 |

## 4. 证据等级

- **Measured**：本机实测获得，附带 `manifest.json`、原始数据与复现命令。
- **Source**：已核验的公开源码、论文或官方文档，附版本/commit。
- **Derived**：基于明确前提的数学或体系结构理论推导。
- **Hypothesis**：尚待实证或源码不可见时的阶段性推断，禁止当作既定事实。

## 5. 课程术语索引

（随 L01–L48 学习进度持续补充。）
