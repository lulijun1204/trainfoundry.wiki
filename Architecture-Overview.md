# 训练数据与 AI Infra 全流程架构

[← 返回 Wiki 首页](Home)

目标：梳理训练数据全生命周期架构图，理清架构图中的各个组件模块

> ### RLHF 与 DPO
>
> **RLHF（Reinforcement Learning from Human Feedback，基于人类反馈的强化学习）**：利用人类对模型回答的评分或排序作为反馈，训练奖励模型（Reward Model），再通过 PPO 等强化学习算法优化语言模型，使模型输出更符合人类偏好。
>
> **典型流程：**SFT → 收集人类偏好数据 → 训练 Reward Model → PPO/RL 优化。
>
> **DPO（Direct Preference Optimization，直接偏好优化）**：直接使用 Prompt、Chosen（更好的回答）和 Rejected（较差的回答）组成的偏好数据，提高模型生成 Chosen 的相对概率，降低生成 Rejected 的相对概率。
>
> **典型流程：**SFT → 收集偏好数据 → DPO 直接优化模型。
>
> 二者区别：RLHF 先学习奖励函数，再通过强化学习优化模型；DPO 不单独训练 Reward Model，也不运行 PPO。DPO 的目标来源于 RLHF，但训练形式更接近离线监督学习，不是传统的强化学习过程。

# 一、先建立三个互相正交的视角

用三个视角梳理：训练阶段、数据路线、多模态差异。

## （一）训练视角：按模型生命周期分阶段

| 阶段 | 目标 | 产出 |
|-|-|-|
| Pre-training | 从大规模语料学习通用能力 | Base Model |
| Continued Pre-training | 补充领域、时效或新模态能力 | 增强后的 Base Model |
| Post-training | SFT、偏好对齐与安全对齐 | Chat / Instruct Model |
| Evaluation | 能力、安全、性能与成本门禁 | 评测结论 |
| Artifact & Deployment | 固化权重及全部运行依赖 | 可部署模型制品 |

**CPT ≠ Cooldown：**CPT 是从已有 Checkpoint 再训练；Cooldown 是一次训练末期的学习率衰减阶段。

## （二）数据视角：Pretrain 与 Post-train 是两条数据生产线

**Pretrain：**采集 → 清洗/去重 → 混合 → Tokenize/媒体预处理 → Shard → DataLoader → 训练。

> **Shard：**数据集的物理分片，把大量样本组织成适合并行读取、缓存、传输和失败重试的数据文件；Manifest 记录每个 Shard 的内容与校验信息。它不同于按用途划分的 Train/Val/Test Split，也不同于按日期、来源等字段划分的 Partition。

**Post-train：**Prompt/反馈 → 生成与标注 → 质量校验 → SFT/偏好/RL 数据 → 对齐训练。

两条数据线独立建模，共享存储、元数据、质量、版本、血缘和计算底座。

### Pretrain、SFT、DPO/RLHF 与评测数据

| 类型 | 样本结构 | 目标 | 质量重点 |
|-|-|-|-|
| Pretrain | 文本、图文、音视频等原始内容 | 学习通用知识与基础表示 | 覆盖度、去重、版权、数据配比 |
| SFT | Prompt + 标准回答 | 学习指令遵循和任务格式 | 答案正确、格式一致、任务覆盖 |
| DPO | Prompt + Chosen + Rejected | 学习人类偏好 | 偏好差异明确、标注一致、避免长度偏置 |
| RLHF | Prompt + 排序/打分反馈 | 训练奖励模型并通过 RL 对齐 | 奖励可靠、采样分布、训练稳定性 |
| Evaluation | 问题 + 参考答案/评分规则 | 只测量能力，不参与训练 | 冻结、无泄漏、可重复、覆盖关键风险 |

### 数据闭环

> 离线评测/线上反馈 → Badcase 归类 → 判断是知识、指令、偏好还是安全问题 → 构造 Pretrain/SFT/DPO 数据 → 质量门禁与版本发布 → 训练 → 回归评测 → 发布 → 新反馈。

关键约束：训练集和评测集分开版本管理；Badcase 可以生成训练样本，但回归评测必须保留独立样本，防止“背答案”。

### 示例工程范围与容量假设

| 范围 | 容量假设 | 验证目标 |
|-|-|-|
| Pretrain 数据线 | 1 万条文本、5000 张图片、100 个视频 Clip（可选） | 采集、去重、质量、Shard、版本发布 |
| SFT 数据 | 约 2000 条 Prompt-Response | Schema、格式校验、任务分布与切分 |
| DPO 数据 | 约 1000 组偏好对 | Chosen/Rejected 构造、偏好一致性与去重 |
| 评测数据 | 500–1000 条冻结样本 | 无训练泄漏、版本固定、回归对比 |
| 运行环境 | 单机 CPU、20–50 GB 磁盘；Spark/Ray Local；MinIO 可选 | 验证数据与 AI Infra 语义，不追求模型效果 |
| 版本与故障 | 至少 3 个 Dataset Version、3 类故障注入 | 验证 Diff、重试、断点恢复和血缘追溯 |

**示例边界：**不覆盖从零训练大模型、真实多机 GPU/NCCL、生产级调度器和 PB 级压测。本地实现用于验证关键系统性质，并为生产规模扩展提供参考。

## （三）多模态视角：外层生命周期相同，内层处理不同

外层生命周期相同；差异集中在解码、样本组织、Batching、Loss 和性能瓶颈。

| 模态 | 加工 | 主要瓶颈 |
|-|-|-|
| 文本 | 清洗、去重、Tokenize、Packing | 重复、长度与 Padding |
| 图片 | 解码、Resize、感知去重 | 坏图、版权、Patch 波动 |
| 视频 | 切 Clip、抽帧、时序对齐 | 存储、带宽与解码 |
| 音频 | 重采样、切段、ASR/Codec | 时长长尾与文本对齐 |

动态 Batch 应按 Token、Patch、帧数和音频时长估算统一成本。

# 二、整体训练数据体系：从爬虫到提交训练

目标：让采集、加工、发布和训练形成可重放、可追溯、可回滚的版本链。

```mermaid
flowchart LR
    S[数据源] --> R[Raw Zone]
    R --> N[解析与标准化]
    N --> V[校验与隔离]
    V --> D[过滤与去重]
    D --> Q[质量与标注]
    Q --> B[切分与分片]
    B --> T[训练与评测]
    T --> F[问题样本反馈]
    F --> S
```

## （一）采集层：Crawler、API 与人工上传统一接入

**核心设计：**Source Registry 管来源与合规；状态机管执行；URL/Checksum 保证幂等；重试、限流、断点续传和 DLQ 保证可靠性。

## （二）存储层：Raw、Canonical 与 Curated 分层

| 分区 | 内容 | 约束 |
|-|-|-|
| Raw | 原始响应与媒体 | 追加写、可重放 |
| Canonical | 统一格式的样本与元数据 | 确定性转换 |
| Curated | 过滤、标注、切分后的训练候选集 | 按版本冻结 |
| Artifact | Shard、Index、Checkpoint、模型制品 | 校验并绑定版本 |

媒体放对象存储，元数据与状态放数据库；sample_id、asset_id、checksum 作为稳定身份。

训练发布时将小文件打成 Shard，并生成 Manifest 与 Index。

## （三）元数据与数据模型：把样本、资产、标注和血缘拆开

| 实体 | 核心含义 | 关键字段 | 主要生命周期 |
|-|-|-|-|
| Asset | 采集得到的原始物理内容对象，例如文本文件、图片、音频或视频；同一资产可以被多个样本复用。 | asset_id、modality、URI、checksum | 采集时创建 → 原始区保存 → 解析、清洗和切分时读取 → 训练后保留或归档，用于复现与追溯。 |
| Sample | 数据加工形成的一条逻辑训练或评测语义单元；Pretrain、SFT、DPO 和评测样本具有不同内容结构。 | sample_id、source_id、task_type | 解析或切分阶段创建 → 清洗、去重、标注和筛选 → 加入数据集版本 → 训练或评测时被读取 → 长期保留元数据。 |
| SampleAsset | Sample 与一个或多个多模态 Asset 的关联关系，用于表达图片、音频、视频片段在样本中的角色和顺序。 | role、sequence、time_range | 样本组装时创建 → 媒体预处理和训练读取时使用 → 随 Sample 版本保存，用于多模态样本复现。 |
| Annotation | 附着在 Sample 上的标签、标准答案、偏好选择或安全标注，是 SFT、DPO/RLHF 和评测数据的核心信息。 | type、value、annotator、version | 人工或模型标注阶段创建 → 审核与一致性检查 → 数据集构建和训练时消费 → 版本化保留并允许修订。 |
| QualityResult | 某个质量规则或模型对 Asset、Sample 或 Annotation 给出的分数、判断和原因。 | rule_version、score、decision | 清洗与质量检测时产生 → 发布数据集版本前作为门禁 → Badcase 分析时回查 → 规则升级后重新计算。 |
| DatasetMembership | 记录某个 Dataset Version 确切包含哪些 Sample，以及它们所属的 split 和采样权重。 | dataset_version、split、weight | 数据筛选和混合完成后创建 → 版本发布时冻结 → Shard 构建、DataLoader、训练和评测时读取 → 长期保存以保证可复现。 |
| LineageEdge | 记录上游输入、下游产物与处理任务之间的关系，回答“这条数据或这个版本从哪里来”。 | from、to、transform_run_id | 从采集、转换、标注到版本发布持续产生 → 训练和评测时用于追溯 → 故障分析、删除传播和审计时长期使用。 |

sample_id 管语义，checksum 管内容，dataset_version 管快照，transform_run_id 管计算运行。

## （四）计算层：标准化、过滤、去重、增强与分片

**流水线：**Fetch → Parse → Normalize → Filter/Dedup → Score → Mix/Split → Transform → Shard → Validate → Publish。

**框架：**Spark 处理结构化 ETL/Shuffle；Ray 处理媒体解码、推理和 Python 异构任务。

**恢复：**临时输出 + 校验 + Commit；成功分区不重算；重跑保持幂等。

**门禁：**校验 Schema、坏样本、重复、分布、泄漏、版权和安全，并固化规则版本。

## （五）数据集版本管理：版本不是目录名，而是不可变快照

Dataset Version 固化 Manifest、Shard checksum、Schema、样本统计、质量报告、规则/代码、Split 和预处理版本。

Draft → Validating → Published → Deprecated/Revoked；Published 后不可原地修改，任何影响训练输入的变化都发布新版本。

## （六）训练提交：一次运行必须锁定五类版本

Training Spec 必须锁定五类版本：数据、初始化模型、代码 Commit、镜像 Digest、训练配置。

```yaml
run_id: pretrain_001
dataset_version: mm_pretrain_v1.2
init_checkpoint: base_v0.8
git_commit: 8f2c1ab
image_digest: sha256:3d...
config_version: pretrain_cfg_v7
seed: 20260729
output: s3://artifacts/pretrain_001/
```

提交前校验数据版本、Checksum 和权限；运行中记录 Checkpoint、Loss、吞吐、等待时间和失败原因。

Checkpoint 用于恢复；模型制品打包权重、配置、Tokenizer/预处理、版本和评测结果，用于交付与部署。

## （七）血缘与数据闭环：从线上问题反查到源样本

**血缘：**source → raw asset → quality rule → dataset version → training run → checkpoint → model artifact → deployment。

**闭环：**评测/线上 Badcase → 归因 → 补采/生成/标注 → 新数据版本 → 重训 → 回归评测。

## （八）稳定性、性能与成本指标

| 环节 | 重点指标 | 优化抓手 |
|-|-|-|
| 采集 | 成功率、重试率、吞吐 | 限流、断点续传、内容寻址 |
| 存储/计算 | 请求数、Shuffle、P95、成本/TB | Shard、分区、倾斜治理、冷热分层 |
| 加载/训练 | Batch Wait、有效 Token/s、设备利用率 | 预取、Bucket Batch、I/O 重叠 |
| 质量 | 坏样本率、重复率、泄漏率、漂移 | 规则版本化、抽检、发布门禁 |

成本统一换算为每百万样本、每 TB 和每百万有效 Token，和质量、吞吐一起优化。

# 三、本地最小实现

本地先验证系统语义，再说明如何扩展到云上和分布式环境。

1. **采集：**Python + SQLite，验证幂等、重试和断点续传。
2. **存储：**本地目录或 MinIO 分层，生成 checksum 与 Manifest。
3. **加工：**PySpark Local 做 ETL，Ray Local 做媒体处理与重试。
4. **发布：**生成不可变 Dataset Version、质量报告与版本 Diff。
5. **提交：**Training Spec + Job Controller，验证失败恢复与 Checkpoint。
6. **加载：**PyTorch CPU DataLoader + Gloo DDP，记录等待与吞吐。
7. **追溯：**用 run_id 或 sample_id 查询完整血缘。

# 四、端到端系统主线

系统主线：合规采集写入不可变 Raw → Spark/Ray 加工并质量门禁 → 发布 Dataset Version → Training Spec 锁定依赖 → 训练/评测 → 模型制品 → Badcase 回流。

四个系统性质：**版本不可变、流水线幂等可恢复、训练依赖锁定、全链路可追溯回滚。**
