# mini-edge-engine

对应主线：**Track B — Mini Edge AI Engine（M04 L27–L36 & M06 L47）**

## 目标

构建可读、可测的教学级端侧推理引擎原型，涵盖：
- Tensor / Stride / View 与生命周期内存分配器（L27）
- 静态 DAG 计算图与算子执行器（L28）
- 图级 IR、常量折叠、模式融合等编译 Pass（L29–L30）
- CPU / CUDA（可行时）后端与统一回归测试（L36、L47）

## 边界约定

- 与生产 Basalt 系统严格隔离，仅作为教学实现，不冒充 Basalt 源码或生产级引擎。
