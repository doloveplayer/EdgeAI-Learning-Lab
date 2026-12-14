# Experiments

本目录按课程编号 `Lxx/` 存放实验任务单、原始数据、汇总分析与图表。遵循**按需创建**原则：只有某门课需要实证实验时，再创建对应的 `experiments/Lxx/` 目录。

## 目录规范

```text
experiments/
└── L01/
    ├── TASK.md                    # 冻结后的实验任务单
    └── runs/
        └── YYYYMMDD-HHMM-tag/
            ├── manifest.json      # 参数、环境、命令、状态、随机种子
            ├── raw/               # 原始 CSV/JSON/log，禁止事后覆盖
            ├── summary.md         # 实验事实、异常与解释（标注证据等级）
            └── plots/             # 图表产物
```

## 标准实验任务单要素

1. 实验 ID / 关联课程 / 目标与可证伪假设
2. 现有环境核验：版本、实际接口、可用硬件、磁盘与内存
3. 实验隔离：允许读取/修改的路径；是否涉及主服务
4. 自变量 / 因变量 / 控制变量 / 对照组
5. 输入 shape、dtype、prompt、上下文与生成预算
6. 执行步骤：smoke test → warmup → formal runs → cleanup
7. 指标定义与单位：TTFT、TPOT、wall latency、tokens/s、peak resource
8. 重复与汇总：样本数、统计方式、异常与失败记录
9. 资源保护与停止条件：依据实际可用预算设置
10. 交付清单与验收阈值

## Git 归档提醒

- 纳入 Git：`TASK.md`、`manifest.json`、`summary.md`、小型 CSV/JSON 与图表。
- 忽略不提交：大型二进制原始数据、大型日志（已在根 `.gitignore` 中配置规则），仅保留路径与校验信息。
