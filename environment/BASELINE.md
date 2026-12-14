# Environment & Infra Baseline

> 说明：本文件用于记录本机实际软硬件、推理引擎与外围 Infra 的可复现基线。当前条目依据学习手册 v1.0 的设计规划整理，**尚未完成实机快照核验**；首次实测巡检后请补充真实版本号、驱动信息与脱敏快照路径（存放于 `environment/snapshots/`）。

## 1. 硬件基线

| 维度 | 规划/已知信息 | 状态 | 实测快照 |
| --- | --- | --- | --- |
| 操作系统 | Windows 10 | 待实测核验 | - |
| CPU | AMD Ryzen 7 7700（8C16T） | 待实测核验 | - |
| 系统内存 | 32 GB DDR5 | 待实测核验 | - |
| GPU | NVIDIA RTX 5070（约 10 GB 可用显存） | 待实测核验 | - |
| 存储 | ZHITAI TiPlus7100 2 TB NVMe | 待实测核验 | - |

## 2. 工具链与运行时环境

| 组件 | 版本 | 备注 |
| --- | --- | --- |
| NVIDIA Driver / CUDA Toolkit | 待记录 | 运行 `nvidia-smi` / `nvcc --version` 后填入 |
| C++ 编译器 / CMake | 待记录 | M01/M02/M04 实验使用 |
| Python / PyTorch | 待记录 | 独立虚拟环境，不混用生产环境 |
| Profiling 工具 | 待记录 | Nsight Systems / Nsight Compute（如可用） |

## 3. Basalt 模型与服务基线（设计基线）

| 层级 | 当前已知 / 设计基线 | 验证状态 |
| --- | --- | --- |
| 模型与引擎 | Basalt v0.7.2；`Qwen4-35B-A3B-NVFP4`（约 32.02 GB，已有 SHA256 校验记录） | 已知配置 / 内部实现仅限可见边界 |
| 运行参数 | `kv=int8`、`max-context=131072`、`vision=dynamic`、`ple-io=direct`、`resident-experts=true`、VRAM reserve `1536 MiB`、RAM reserve `3072 MiB` | 已确定设计 / 待核验 |
| 请求预算 | 目标 128K 总窗口、最大输出 32768、`temperature=0`、默认 reasoning `XHigh` | 部分验证（Low/Off 下已测 128K 与 32K；XHigh 与视觉组合待测） |
| 服务链路 | `OpenCode → Gateway (127.0.0.1:8090/v1) → Basalt (127.0.0.1:8080)`；设计为 One Slot（`max-running=1`） | 具体实现状态待盘点 |
| 外围设施 | FastAPI / Pydantic / asyncio / httpx、Python MCP SDK、SQLite、psutil、nvidia-smi、Typer | 设计基线 |

## 4. 安全与隔离约束

- 不在 `D:\basalt` 内混杂教学文件，不复制 32 GB 权重文件到本仓库。
- 主 Basalt 默认保持 One Slot 与既有 VRAM/RAM reserve，未经批准不绕过 Gateway 保护或修改生产配置。
- 资源门控与故障恢复优先使用 fake telemetry 验证，不通过制造真实 OOM 验证保护逻辑。

## 5. 快照索引

- 目录：`environment/snapshots/`（仅存放脱敏后的硬件/软件/配置摘要，禁止包含密钥或敏感路径信息）
