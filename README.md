# EdgeAI-Learning-Lab

端侧 AI 基础设施（Edge AI Infra）与高性能智能计算长期学习仓库。

本项目以本地大模型推理系统（Basalt）与自建教学引擎（Mini Edge AI Engine）为双主线，围绕计算体系结构与性能建模、高性能算子与 CUDA、Transformer 推理与低精度计算、推理引擎与 AI 编译器、多模态推理与 Agent 智能作业、综合工程与软硬件协同迁移展开系统学习与实验沉淀。

## 快速入口

- **完整学习计划**：[ROADMAP.html](ROADMAP.html)（v1.0 离线手册，浏览器直接打开）
- **当前学习状态与续课上下文**：[LEARNING_STATE.md](LEARNING_STATE.md)
- **课程进度与验收表**：[PROGRESS.csv](PROGRESS.csv)
- **大纲调整记录**：[CHANGELOG.md](CHANGELOG.md)
- **软硬件及 Infra 基线**：[environment/BASELINE.md](environment/BASELINE.md)
- **参考资料与术语约定**：[references/SOURCES.md](references/SOURCES.md) / [references/glossary.md](references/glossary.md)

## 目录结构

```text
EdgeAI-Learning-Lab/
├── README.md                  # 学习项目说明与协作/Git 规则
├── ROADMAP.html               # 完整学习计划（冻结版本）
├── LEARNING_STATE.md          # 当前学习状态与续课上下文
├── PROGRESS.csv               # 唯一进度表（课程级 L01–L48）
├── CHANGELOG.md               # 大纲调整记录
├── environment/               # 实际软硬件及 Infra 基线
│   ├── BASELINE.md
│   └── snapshots/
├── courses/                   # 课程知识笔记（M01–M06，L01–L48）
│   ├── M01/                   # L01.md 至 L08.md
│   ├── M02/                   # L09.md 至 L18.md
│   ├── M03/                   # L19.md 至 L26.md
│   ├── M04/                   # L27.md 至 L36.md
│   ├── M05/                   # L37.md 至 L42.md
│   └── M06/                   # L43.md 至 L48.md
├── experiments/               # 实验任务、原始数据及分析（按需创建 Lxx/）
├── projects/                  # 独立实践工程
│   ├── mini-kernel-lab/
│   ├── mini-edge-engine/
│   └── multimodal-agent-lab/
├── references/                # 参考资料与术语
│   ├── SOURCES.md
│   └── glossary.md
└── reviews/                   # M01–M06 阶段验收及综合评估
```

## 单课笔记标准模板

每门课程位于 `courses/Mxx/Lyy.md`，统一使用以下结构（小节按实际授课扩展）：

```markdown
---
lesson_id: L01
module: M01
status: in_progress
revision: 1
---

# L01 课程名称

## 1. 学习目标与前置知识

## 2. 课程小节
### L01.S01 核心概念
### L01.S02 数学推导与边界条件
### L01.S03 工程机制与实例

## 3. 我的理解、推导及导师纠错

## 4. 实验设计与证据

## 5. 知识闭环与实际岗位映射

## 6. 参考资料

## 7. 验收结论与未解决问题
- 状态：
- 下次起点：
```

## 进度与状态规范

- `PROGRESS.csv` 为唯一课程级进度源，状态枚举：`not_started` / `in_progress` / `pass` / `revisit` / `blocked`。
- 掌握深度枚举：`K1`（理解）/ `K2`（推导）/ `K3`（实现）/ `K4`（诊断与迁移），未验收留空。
- 证据等级标注：`Measured`（本机实测）/ `Source`（已核验源码或文档）/ `Derived`（理论推导）/ `Hypothesis`（待验证解释）。
- 每次学习中断前更新 `LEARNING_STATE.md`；结课验收后再归档正文与更新 `PROGRESS.csv`。

## Git 管理规范

- 远程仓库：`https://github.com/doloveplayer/EdgeAI-Learning-Lab.git`
- 提交信息约定：
  - `learn(L01): complete roofline derivation`
  - `exp(L20): record prefill-decode baseline`
  - `proj(mini-kernel-lab): add tiled GEMM benchmark`
  - `review(M01): archive stage review report`
  - `docs: update learning state and baseline`
- 纳入版本控制：Markdown 笔记、代码与脚本、配置摘要、`manifest.json`、`summary.md`、小型 CSV/JSON 与图表。
- 禁止提交：模型权重文件、大型原始日志或二进制缓存、密钥/Token、私人数据与公司内部资料。
