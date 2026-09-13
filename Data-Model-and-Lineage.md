# 数据模型、版本与血缘

[← 返回 Wiki 首页](Home)

# 一、核心抽象

**设计原则：**Dataset 是系统最细管理粒度；DatasetVersion 表达 Dataset 在某个阶段的不可变版本。
系统不持久化管理 Sample、Asset、Record、File 或 Manifest 实体。物理文件与分片属于 storage_uri 指向的存储实现，算子执行、质量、标注、血缘和训练消费全部围绕 DatasetVersion 关联。

| 核心概念 | 含义 | 关键内容 |
|-|-|-|
| Dataset | 长期稳定、可独立治理的逻辑数据集合 | 身份、用途、模态集合、Owner、来源与治理信息 |
| DatasetVersion | Dataset 在某个阶段的不可变版本 | 内容、存储、Schema、stage、split、状态与摘要 |
| DatasetRun | 一次数据操作执行 | 算子指纹、参数、compute_key、output_mode 与执行状态 |
| DatasetLineage | 由 DatasetRun 产生的版本级血缘边 | source_version_id → run_id → target_version_id |
| QualityResultSet | 某个版本的一次质量评估结果集 | 评估器、汇总、明细入口与校验摘要 |
| AnnotationResultSet | 某个版本的一次标注结果集 | 标签 Schema、生产者、汇总与明细入口 |
| TrainingRun | 一次训练执行及其复现信息 | 代码、配置、DataLoader 配置、状态与模型产物 |
| TrainingRunDatasetVersion | 训练与数据版本的关联表 | training_run_id、dataset_version_id、role、weight、sampling_config |

# 二、核心实体关系（ERD）

关系主线是“Dataset 包含版本，Run 消费旧版本并产出新版本，结果集和训练运行绑定明确版本”。版本级血缘表达为 source DatasetVersion → DatasetRun → target DatasetVersion，由 DatasetLineage 持久化实际依赖；它支持跨 Dataset 派生、上游追溯和下游影响分析，不追踪 Dataset 内部成员。

```mermaid
erDiagram
    Dataset ||--o{ DatasetVersion : has
    Dataset o|--o{ DatasetRun : target_of
    DatasetRun ||--o{ DatasetLineage : records
    DatasetVersion ||--o{ DatasetLineage : source
    DatasetVersion ||--o{ DatasetLineage : target
    DatasetVersion ||--o{ QualityResultSet : evaluated_by
    DatasetVersion ||--o{ AnnotationResultSet : annotated_by
    DatasetRun ||--o{ QualityResultSet : produces
    DatasetRun ||--o{ AnnotationResultSet : produces
    TrainingRun ||--o{ TrainingRunDatasetVersion : binds
    DatasetVersion ||--o{ TrainingRunDatasetVersion : consumed_by

    Dataset {
      uuid dataset_id PK
      string namespace
      string name
      enum purpose
      json modalities
      string owner
    }
    DatasetVersion {
      uuid version_id PK
      uuid dataset_id FK
      bigint version_number
      enum stage
      enum status
      string storage_uri
      string storage_format
      json schema_definition
      string schema_digest
      string content_digest
      enum split
    }
    DatasetRun {
      uuid run_id PK
      enum run_type
      string operator_fingerprint
      string compute_key
      enum output_mode
      uuid target_dataset_id FK
      enum status
    }
    DatasetLineage {
      uuid lineage_id PK
      uuid run_id FK
      uuid source_version_id FK
      uuid target_version_id FK
      enum relation_type
    }
    QualityResultSet {
      uuid result_set_id PK
      uuid dataset_version_id FK
      uuid run_id FK
      string evaluator_version
      json summary
      string detail_uri
    }
    AnnotationResultSet {
      uuid result_set_id PK
      uuid dataset_version_id FK
      uuid run_id FK
      string annotation_schema_version
      enum producer_type
      json summary
      string detail_uri
    }
    TrainingRun {
      uuid training_run_id PK
      string code_commit
      string config_digest
      json dataloader_config
      enum status
    }
    TrainingRunDatasetVersion {
      uuid training_run_id PK,FK
      uuid dataset_version_id PK,FK
      enum role PK
      decimal weight
      json sampling_config
    }
```

| 主体 | 关系 | 客体 | 说明 |
|-|-|-|-|
| Dataset | 1:N | DatasetVersion | 一个逻辑集合持续产生不可变版本 |
| Dataset | 1:N | DatasetRun（target） | 一个 Dataset 可作为多次 NEW_VERSION / NEW_DATASET 执行的目标；Run 侧可为空 |
| DatasetRun | 1:N | DatasetLineage | 一次 Run 可记录多条实际输入到输出依赖 |
| DatasetVersion | 1:N | DatasetLineage（source） | 一个版本可作为多条血缘边的上游 |
| DatasetVersion | 1:N | DatasetLineage（target） | 一个版本可由多个上游版本合并或派生 |
| DatasetVersion | 1:N | QualityResultSet | 同一版本可被不同规则或模型多次评估 |
| DatasetVersion | 1:N | AnnotationResultSet | 同一版本可存在多批标注结果 |
| DatasetRun | 1:N | QualityResultSet | 每个质量结果集归属于一次质量执行 |
| DatasetRun | 1:N | AnnotationResultSet | 每个标注结果集归属于一次标注执行 |
| TrainingRun | 1:N | TrainingRunDatasetVersion | 一次训练绑定多个版本及各自角色和采样配置 |
| DatasetVersion | 1:N | TrainingRunDatasetVersion | 同一冻结版本可被多次训练复用 |

# 三、实体 Schema 定义

下表定义关系型元数据层的 8 张持久化表。Dataset 是最细的数据管理粒度；物理记录、文件、分片和训练时 Batch 不在本模型中持久化。

## 1. Dataset

| 字段 | 类型 | 必填 | 约束 / 默认值 | 定义 |
|-|-|-|-|-|
| dataset_id | UUID | 是 | PK | 逻辑数据集合的稳定标识 |
| namespace | VARCHAR | 是 | 与 name 联合唯一 | 团队、项目或租户命名空间 |
| name | VARCHAR | 是 | 同 namespace 内唯一 | 可发现的稳定名称 |
| purpose | ENUM | 是 | PRETRAIN / SFT / RL / BENCHMARK | 主要用途；Benchmark 仍是 Dataset |
| modalities | JSONB / ARRAY | 是 | 非空集合 | 包含的模态，如 TEXT、IMAGE、AUDIO、VIDEO、ROBOT_STATE、ACTION |
| owner | VARCHAR | 是 | — | 对逻辑身份和治理边界负责的人或团队 |
| source_uri | VARCHAR | 否 | — | 首次接入的外部来源 |
| source_revision | VARCHAR | 否 | — | 外部来源版本、提交或快照标识 |
| license | VARCHAR | 否 | — | 许可协议 |
| permitted_use | JSONB | 否 | — | 允许的训练、评测和分发用途 |
| region | VARCHAR | 否 | — | 数据驻留区域 |
| contains_pii | BOOLEAN | 是 | false | 是否含个人敏感信息 |
| retention_policy | JSONB | 否 | — | 保留期限和删除规则 |
| access_policy | JSONB | 是 | {} | 访问控制与审批策略 |
| created_at / updated_at | TIMESTAMP | 是 | — | 创建与元数据更新时间 |

## 2. DatasetVersion

| 字段 | 类型 | 必填 | 约束 / 默认值 | 定义 |
|-|-|-|-|-|
| version_id | UUID | 是 | PK | 数据版本标识 |
| dataset_id | UUID | 是 | FK → Dataset | 所属逻辑集合 |
| version_number | BIGINT | 是 | 与 dataset_id 联合唯一 | 集合内单调递增版本号 |
| stage | ENUM | 是 | RAW / PROCESSED / ANNOTATED / TRAINING_READY | 加工阶段 |
| status | ENUM | 是 | DRAFT | DRAFT / COMMITTED / PUBLISHED / DEPRECATED / INVALIDATED |
| storage_uri | VARCHAR | 是 | COMMITTED 后不可变 | 整体数据的物理入口 |
| storage_format | VARCHAR | 是 | 如 LANCE / PARQUET / JSONL | 存储表达 |
| schema_format | ENUM | 是 | ARROW / JSON_SCHEMA | Schema 表达标准 |
| schema_definition | JSONB | 是 | COMMITTED 后不可变 | 多模态字段、类型、嵌套结构和语义契约 |
| schema_version | VARCHAR | 否 | — | 供人阅读的 Schema 演进标签 |
| schema_digest | CHAR(64) | 是 | SHA-256 | 规范化 schema_definition 的摘要 |
| content_digest | CHAR(64) | 是 | SHA-256 | 整个版本内容的稳定摘要 |
| split | ENUM | 否 | TRAIN / VALID / TEST | 为空表示未切分 |
| usage_tags | JSONB / ARRAY | 否 | — | 版本级用途标签 |
| row_count / byte_size | BIGINT | 否 | ≥ 0 | 聚合规模信息，不代表成员级管理 |
| created_by / created_at | VARCHAR / TIMESTAMP | 是 | — | 创建者与创建时间 |
| committed_at | TIMESTAMP | 否 | COMMITTED 时写入 | 冻结时间 |

## 3. DatasetRun

| 字段 | 类型 | 必填 | 约束 / 默认值 | 定义 |
|-|-|-|-|-|
| run_id | UUID | 是 | PK | 一次数据操作执行 |
| run_type | ENUM | 是 | INGEST / CLEAN / NORMALIZE / DEDUP / FILTER / CONVERT / SCHEMA_MAPPING / MATERIALIZE_ANNOTATION / SPLIT / MERGE / QUALITY / ANNOTATION | 操作类别 |
| operator_name / operator_version | VARCHAR | 是 | — | 算子名称与发布版本 |
| operator_fingerprint | CHAR(64) | 是 | SHA-256 | 代码、镜像和依赖共同确定的执行逻辑指纹 |
| params | JSONB | 是 | {} | 规范化执行参数、seed 和策略 |
| compute_key | CHAR(64) | 是 | SHA-256 | 输入版本、算子指纹、参数与目标 Schema 的组合指纹 |
| deterministic | BOOLEAN | 是 | true | 是否允许按 compute_key 复用输出 |
| output_mode | ENUM | 是 | NEW_VERSION / NEW_DATASET / NO_DATA_VERSION | 由调用方声明的输出身份意图 |
| target_dataset_id | UUID | 否 | FK → Dataset | NEW_VERSION 时必填；NEW_DATASET 时指向新建 Dataset |
| status | ENUM | 是 | PENDING | PENDING / RUNNING / SUCCEEDED / FAILED / CANCELLED |
| started_at / finished_at | TIMESTAMP | 否 | — | 执行时间 |
| error_message | TEXT | 否 | — | 失败摘要 |
| created_by / created_at | VARCHAR / TIMESTAMP | 是 | — | 提交者与创建时间 |

### 3.1 Pipeline 运行时执行模型

DatasetVersion 只表示已经持久化、可治理和可复现的数据快照，是 Pipeline 的输入或显式物化边界。SourceAdapter 将 RAW ZIP、JSONL、目录或 Lance 统一打开为非持久化的 ExecutionDataset；其中 BlockStream 只产生 pyarrow.RecordBatch。多个 PipelineOperator 仅处理 Arrow 批流，只有 LanceMaterializer 才写物理数据并注册新的 DatasetVersion。

```text
RAW / Lance DatasetVersion → SourceAdapter / Lance Scanner → ExecutionDataset → BlockStream[Arrow RecordBatch] → Operator → Operator → LanceMaterializer（可选）→ Lance DatasetVersion（可选）
```

| 概念 | 职责 | 关键约束 |
|-|-|-|
| SourceAdapter | 打开持久化版本 | 按 storage_format 路由；JSON 记录以及 ZIP、目录中的文件引用都编码成 Arrow RecordBatch；Lance 通过 Scanner 直接产生 RecordBatch |
| ExecutionDataset | Pipeline 内部统一运行时数据集合 | 包含 source_version、Arrow schema、execution_data_id 和可重复打开的 BlockStream；只存在于一次执行期间，不进入关系型元数据 |
| BlockStream | 惰性、可重复打开的 Arrow 批流 | 流中唯一允许的元素是 pyarrow.RecordBatch，并校验批次 Schema 一致；不再定义 DataBlock、DataKind 或运行时类型分支 |
| PipelineOperator | 处理 ExecutionDataset | 输入 ExecutionDataset，逐批处理 Arrow RecordBatch，输出 OperatorOutput；OperatorOutput 包含新的运行时 data 和零到多个 ResultDraft，不创建 DatasetVersion |
| PipelineExecutor | 顺序执行和治理 Operator | 负责 SourceAdapter、DatasetRun 状态、compute_key、结果持久化和失败记录；前一 Operator 的运行时 data 直接传给下一 Operator |
| Materializer | 显式持久化边界 | 将 Arrow RecordBatch 流统一写为 Lance，创建 NEW_VERSION DatasetRun、Lance DatasetVersion 和版本血缘 |
| PipelineExecutionResult | 汇总一次执行 | 始终包含 output_data；仅请求物化时 output_version 才有值 |

**DatasetRun 规则：**每次 Operator 调用仍记录一个 DatasetRun，但普通 Operator 使用 output_mode=NO_DATA_VERSION。该记录只有算子、参数、状态和指标等执行元数据，不代表落盘一份训练数据。LanceMaterializer 使用 NEW_VERSION，并且只有该持久化 Run 才产生新的版本和版本血缘；创建新的 Dataset 身份不属于 Materializer 职责。

**结果规则：**Operator 产生 ResultDraft。绑定现有输入版本的 ValidationReport 可以由 Executor 直接持久化为 QualityResultSet；只描述临时 ExecutionDataset 的 Profile、Safety、Dedup 等补充结果先绑定 execution_data_id。若中间结果需要成为长期可查询的正式 ResultSet，应显式 checkpoint 或 materialize 后再绑定 DatasetVersion。

**物化规则：**默认只在 Pipeline 最终输出、显式 materialize、发布、跨任务复用或故障恢复检查点处创建 DatasetVersion。Shuffle、全局去重等操作可以使用临时 spill，但临时 spill 不注册版本。当前实现采用顺序执行和 BlockStream，不引入 LogicalPlan、PhysicalPlan 或 DAG；多输入、多输出和分布式调度留到后续扩展。

## 4. DatasetLineage

| 字段 | 类型 | 必填 | 约束 / 默认值 | 定义 |
|-|-|-|-|-|
| lineage_id | UUID | 是 | PK | 血缘边标识 |
| run_id | UUID | 是 | FK → DatasetRun | 产生该依赖的执行 |
| source_version_id | UUID | 是 | FK → DatasetVersion | 上游版本 |
| target_version_id | UUID | 是 | FK → DatasetVersion | 下游版本；不得与 source 相同 |
| relation_type | ENUM | 是 | DERIVED_FROM / FILTERED_FROM / SPLIT_FROM / MERGED_FROM / ANNOTATED_FROM | 派生语义 |
| created_at | TIMESTAMP | 是 | — | 记录时间 |

## 5. QualityResultSet

| 字段 | 类型 | 必填 | 约束 / 默认值 | 定义 |
|-|-|-|-|-|
| result_set_id | UUID | 是 | PK | 质量结果集标识 |
| dataset_version_id | UUID | 是 | FK → DatasetVersion | 被评估的冻结输入 |
| run_id | UUID | 是 | FK → DatasetRun | 对应质量执行 |
| evaluator_name / evaluator_version | VARCHAR | 是 | — | 规则集或模型及版本 |
| status | ENUM | 是 | PENDING | PENDING / RUNNING / SUCCEEDED / FAILED |
| passed | BOOLEAN | 否 | — | 是否通过发布门禁 |
| summary | JSONB | 是 | {} | 完整性、重复率、分布、安全等汇总指标 |
| passed_count / rejected_count | BIGINT | 否 | ≥ 0 | 汇总数量 |
| detail_uri / detail_digest | VARCHAR / CHAR(64) | 否 | — | 外部明细与校验摘要 |
| created_at | TIMESTAMP | 是 | — | 创建时间 |

## 6. AnnotationResultSet

| 字段 | 类型 | 必填 | 约束 / 默认值 | 定义 |
|-|-|-|-|-|
| result_set_id | UUID | 是 | PK | 标注结果集标识 |
| dataset_version_id | UUID | 是 | FK → DatasetVersion | 标注对应的输入版本 |
| run_id | UUID | 是 | FK → DatasetRun | 对应标注执行 |
| annotation_schema_version | VARCHAR | 是 | — | 标签契约版本 |
| producer_type | ENUM | 是 | HUMAN / MODEL / RULE / HYBRID | 生产方式 |
| producer_ref | VARCHAR | 否 | — | 团队、模型或规则版本 |
| status | ENUM | 是 | PENDING | PENDING / RUNNING / SUCCEEDED / FAILED |
| summary | JSONB | 是 | {} | 置信度、审核与分布汇总 |
| coverage | DECIMAL | 否 | 0～1 | 覆盖率 |
| detail_uri / detail_digest | VARCHAR / CHAR(64) | 否 | — | 外部标注明细与校验摘要 |
| created_at | TIMESTAMP | 是 | — | 创建时间 |

## 7. TrainingRun

| 字段 | 类型 | 必填 | 约束 / 默认值 | 定义 |
|-|-|-|-|-|
| training_run_id | UUID | 是 | PK | 训练任务标识 |
| code_commit | VARCHAR | 是 | — | 训练代码提交 |
| config_digest | CHAR(64) | 是 | SHA-256 | 规范化训练配置摘要 |
| dataloader_config | JSONB | 是 | {} | 字段映射、Tokenizer、Processor、Collator、Batch 等运行时配置 |
| status | ENUM | 是 | PENDING | PENDING / RUNNING / SUCCEEDED / FAILED / CANCELLED |
| started_at / finished_at | TIMESTAMP | 否 | — | 训练时间 |
| model_artifact_uri | VARCHAR | 否 | — | 训练产物入口 |
| created_by / created_at | VARCHAR / TIMESTAMP | 是 | — | 提交者与创建时间 |

## 8. TrainingRunDatasetVersion

| 字段 | 类型 | 必填 | 约束 / 默认值 | 定义 |
|-|-|-|-|-|
| training_run_id | UUID | 是 | PK，FK → TrainingRun | 训练任务 |
| dataset_version_id | UUID | 是 | PK，FK → DatasetVersion | 被消费的 COMMITTED / PUBLISHED 版本 |
| role | ENUM | 是 | PK；TRAIN / VALID / TEST / AUXILIARY | 本次训练中的用途 |
| weight | DECIMAL | 是 | 1.0 | 混合权重 |
| sampling_config | JSONB | 否 | — | 该版本的采样、重复和上限配置 |
| created_at | TIMESTAMP | 是 | — | 绑定时间 |

**关系型实现：**TrainingRun 与 DatasetVersion 的 N:M 关系必须通过 TrainingRunDatasetVersion 表表达，不在 TrainingRun 中保存 version_id 数组。

# 四、数据生命周期

| 阶段 | 输入与动作 | 产出 | 关键规则 |
|-|-|-|-|
| 摄入 | 采集、上传或同步外部数据集合 | DatasetVersion，stage=RAW | 首次进入即创建可追踪版本；storage_uri 指向整体数据，content_digest 固定其内容 |
| 加工 | 清洗、转换、去重、切分、混合 | ExecutionDataset；显式物化时产生一个或多个新 DatasetVersion | PipelineOperator 之间传递 ExecutionDataset；DatasetRun 记录算子指纹、参数、状态和 compute_key；显式物化时才记录输入输出版本血缘 |
| 质量评估 | 对指定版本执行规则或质量模型 | QualityResultSet | 只评估不新建版本；改变 Dataset 内容时创建新版本 |
| 标注 | 人工、模型或规则生成标注产物并质检 | AnnotationResultSet | 标注产物审核并物化到 Dataset 后，产生 ANNOTATED 或 TRAINING_READY 版本 |
| 切分 | 按固定算法和 seed 划分输入版本 | split=TRAIN / VALID / TEST 的多个运行时 ExecutionDataset 分支；显式物化后才成为 DatasetVersion | 切分策略属于 DatasetRun；运行时分支不是版本，只有显式物化的输出才成为完整 DatasetVersion |
| 发布 | 冻结并校验待发布版本 | DatasetVersion，status=PUBLISHED | PUBLISHED 是状态而非加工阶段；回滚通过重新指向旧版本完成 |
| 训练 | 选择一个或多个冻结版本提交训练 | TrainingRun | Batch 由 DataLoader 运行时生成，不作为持久化实体 |
| Benchmark | 评测系统读取已发布 Benchmark 版本 | 模型评测结果 | Benchmark 是 purpose=BENCHMARK 的 Dataset，版本发布后冻结并防止训练污染 |

**加工阶段：**RAW → PROCESSED → ANNOTATED → TRAINING_READY。
**版本状态：**DRAFT → COMMITTED → PUBLISHED → DEPRECATED / INVALIDATED。stage 表示加工阶段，status 表示版本是否可用和是否已发布。

## 数据生产与训练操作关系

| 参与方 | 操作 | 输入实体 | 产生 / 修改的实体 | 新版本？ |
|-|-|-|-|-|
| Dataset Owner / 接入 API | RegisterDataset | 外部数据源 | Dataset + RAW DatasetVersion + INGEST DatasetRun | 创建 v1 |
| 采集服务 | IncrementalIngest | 外部源 + 现有 DatasetVersion | DatasetRun + DatasetVersion + DatasetLineage | 源内容变化时创建 |
| 加工编排器 | Clean / Normalize / Dedup / Filter / Convert / SchemaMapping | 一个或多个 DatasetVersion | 一个或多个 DatasetRun；显式物化时再产生输出 DatasetVersion + DatasetLineage | 物化且内容、Schema 或表达变化时创建 |
| 质量服务 | EvaluateQuality | DatasetVersion | DatasetRun + QualityResultSet | 否 |
| 标注服务 / 人员 / 模型 | Annotate | DatasetVersion | DatasetRun + AnnotationResultSet | 否 |
| 标注物化服务 | MaterializeAnnotation | DatasetVersion + AnnotationResultSet | DatasetRun + 新 DatasetVersion + DatasetLineage | 是 |
| 切分 / 合并服务 | Split / Merge | 一个或多个 DatasetVersion | DatasetRun + 一个或多个 DatasetVersion + DatasetLineage | 是 |
| Dataset Owner / 发布服务 | Commit / Publish | DatasetVersion | 修改 DatasetVersion.status | 否 |
| 训练编排器 | SubmitTraining | COMMITTED / PUBLISHED DatasetVersion | TrainingRun + TrainingRunDatasetVersion | 否 |
| DataLoader | Load / Collate | TrainingRun + 绑定的 DatasetVersion | 运行时 Batch | 否；Batch 不持久化 |

**身份责任：**算子只执行变换，不判断“是不是同一个 Dataset”。Dataset Owner 或数据产品调用方通过 output_mode 和 target_dataset_id 声明意图，平台校验权限、目的、Owner、来源、许可和治理边界。

## Dataset 与 DatasetVersion 创建规则

“同一逻辑集合”由 Dataset Owner 或数据产品调用方定义，并通过 output_mode 与 target_dataset_id 显式提交。平台根据 purpose、Owner、来源、license、授权、发布和废弃边界做一致性校验；处理算子不自行推断 Dataset 身份。

| 行为 | 明确判定条件 | 典型场景 |
|-|-|-|
| 新建 Dataset + v1 | 调用方声明 output_mode=NEW_DATASET；输出需要独立命名、发现、授权、发布或废弃，或 purpose、Owner、来源、license、合规边界形成新的长期身份 | 首次接入；独立防污染 Benchmark；多个来源合并为新的可复用数据产品 |
| 新建 DatasetVersion | 调用方声明 output_mode=NEW_VERSION 且 target_dataset_id 指向现有 Dataset；同一身份下内容、schema_definition、stage、split、storage_uri 或 storage_format 任一变化并完成物化 | 增量摄入、清洗、去重、格式转换、Schema 映射、标注物化、切分、阶段推进 |
| 不新建版本 | output_mode=NO_DATA_VERSION，或仅改变结果、状态、描述和治理元数据，没有形成新的数据快照 | QualityResultSet、未物化 AnnotationResultSet、TrainingRun、DRAFT → COMMITTED → PUBLISHED、描述或访问策略变化 |
| 复用已有版本 | 确定性 Run 的 compute_key 已成功；或目标 Dataset 中 content_digest 与 schema_digest 均一致，且 stage、split、存储表达满足请求 | 重复提交同一转换；同步时源内容未变化 |

**决策顺序：**① Dataset Owner / 调用方先声明 output_mode；② NEW_DATASET 创建独立 Dataset 和 v1，并用跨 Dataset 的 DatasetLineage 连接来源；③ NEW_VERSION 必须提供现有 target_dataset_id；④ 平台校验身份边界和不可变约束；⑤ 最后按 compute_key、content_digest 与 schema_digest 去重。相同的 Filter 算子既可以为原 Dataset 产生新版本，也可以为独立 Benchmark 产生新 Dataset，差异来自产品意图，不来自算子类型。

# 五、质量评估与标签体系

## 1. 质量结果与标注结果

| 结果集 | 保存什么 | 推荐字段 |
|-|-|-|
| QualityResultSet | DatasetVersion 的完整性、有效性、重复率、分布、安全和标注质量等评估产物及汇总 | result_set_id、dataset_version_id、run_id、evaluator_version、summary、passed/rejected_count、detail_uri、detail_digest |
| AnnotationResultSet | DatasetVersion 对应的一批标注产物，以及生产者、覆盖率、置信度和审核结果汇总 | result_set_id、dataset_version_id、run_id、annotation_schema_version、producer_type、summary、detail_uri、detail_digest |

## 2. Dataset 分类与标签

| 维度 | 所属对象 | 示例 |
|-|-|-|
| purpose | Dataset | PRETRAIN、SFT、RL、BENCHMARK |
| modalities | Dataset | [TEXT]、[IMAGE, TEXT]、[AUDIO, TEXT]、[ROBOT_STATE, ACTION] |
| stage | DatasetVersion | RAW、PROCESSED、ANNOTATED、TRAINING_READY |
| status | DatasetVersion | DRAFT、COMMITTED、PUBLISHED、DEPRECATED、INVALIDATED |
| split | DatasetVersion | TRAIN、VALID、TEST；为空表示未切分 |
| usage_tags | DatasetVersion | INTERNAL_EVAL、REGRESSION、HIGH_QUALITY、RESTRICTED |
| annotation_schema_version | AnnotationResultSet | 标签命名空间、层级、值类型、约束和版本 |

- 明细结果存放在 JSONL / Parquet 等文件中，结果集实体只保存汇总、detail_uri 和 detail_digest。
- 质量或标注操作只有在结果被物化并改变 Dataset 内容或 Schema 时才产生新的 DatasetVersion。
- Benchmark 仍使用 Dataset / DatasetVersion 模型；从训练语料派生且需要防污染独立治理时，新建 purpose=BENCHMARK 的 Dataset，并用 DatasetLineage 连接来源版本。

# 六、关键约束与复现

## 1. 不可变与存储

| 规则 | 定义 |
|-|-|
| Dataset 是最细粒度 | 元数据系统不管理 Dataset 内部的 Sample、Asset、Record、File 或物理分片 |
| 不可变版本 | DatasetVersion 进入 COMMITTED 后，storage_uri、storage_format、schema_definition、schema_digest 和 content_digest 不可修改；数据内容、Schema 或存储表达变化必须创建新版本 |
| 内容指纹 | content_digest 是整个 DatasetVersion 内容的稳定摘要，用于校验内容未变化、判断内容相同和参与重复计算判断 |
| 多模态 | Dataset.modalities 表示包含的模态集合；DatasetVersion.schema_definition 描述字段、类型、嵌套结构和语义，不为不同模态增加下级实体 |

## 2. Schema 定义

Schema 是 DatasetVersion 的结构化数据契约，直接保存在版本记录中，不新增独立的 Schema 表。Schema 与数据版本一起冻结，用于训练前校验、版本兼容性判断和 DataLoader 字段发现。

| 字段 | 类型或示例 | 定义 |
|-|-|-|
| schema_format | ARROW / JSON_SCHEMA | Schema 的表达标准；Lance 优先使用 Arrow Schema |
| schema_definition | JSONB | 保存字段名、physical_type、semantic_type、nullable、shape、encoding 和 children 等结构化定义 |
| schema_version | 可选字符串 | 供人阅读的演进标签；不能代替真正的 schema_definition |
| schema_digest | SHA-256 | 规范化 schema_definition 后生成的摘要，用于精确判断 Schema 是否一致 |

```json
{
  "fields": [
    {"name": "image", "physical_type": "large_binary", "semantic_type": "image/jpeg", "nullable": false},
    {"name": "caption", "physical_type": "string", "semantic_type": "target_text", "nullable": true}
  ]
}
```

**演进规则：**DRAFT 状态可以修改 Schema；进入 COMMITTED 后，Schema 变化必须创建新的 DatasetVersion。训练任务特有的字段映射、Tokenizer、Processor、Collator 和 Batch 参数属于 TrainingRun，不写入 DatasetVersion Schema。

## 3. 唯一约束与幂等

| 对象 | 主键、外键与唯一约束 |
|-|-|
| Dataset | PK(dataset_id)；UNIQUE(namespace, name) |
| DatasetVersion | PK(version_id)；FK(dataset_id)；UNIQUE(dataset_id, version_number) |
| DatasetRun | PK(run_id)；FK(target_dataset_id)；deterministic=true 且 SUCCEEDED 时 compute_key 唯一 |
| DatasetLineage | PK(lineage_id)；FK(run_id, source_version_id, target_version_id)；UNIQUE(run_id, source_version_id, target_version_id, relation_type)；source ≠ target |
| QualityResultSet | PK(result_set_id)；FK(dataset_version_id, run_id) |
| AnnotationResultSet | PK(result_set_id)；FK(dataset_version_id, run_id) |
| TrainingRun | PK(training_run_id) |
| TrainingRunDatasetVersion | PK(training_run_id, dataset_version_id, role)；两列分别 FK；只允许绑定 COMMITTED / PUBLISHED 版本 |

**算子指纹：**operator_fingerprint = hash（operator_name + operator_version + code_commit / image_digest + dependency_version），用于标识真正执行的数据处理逻辑。

重复计算判断：compute_key = hash（排序后的输入版本 content_digest + operator_fingerprint + 规范化 params + schema_digest + seed）。相同 compute_key 已成功且算子声明为确定性时，复用已有输出版本；非确定性算子不得直接复用。

## 4. 回滚、删除与失效

| 操作 | 规则 |
|-|-|
| 版本差异 | content_digest 相同表示整体内容相同；不同表示内容发生变化。需要详细差异时由 DatasetRun 生成可选 diff_uri，元数据系统不管理内部差异项 |
| 回滚 | 重新将旧 DatasetVersion 设为当前发布版本，不修改旧版本内容 |
| 整体删除 | 元数据系统以 DatasetVersion 为最小删除和失效单位 |
| 局部内容删除 | 由底层数据处理系统完成并生成新的 DatasetVersion，元数据系统不追踪内部成员 |
| 传播 | 沿版本级 Lineage 找到下游版本，并标记 INVALIDATED 或触发重新构建；缓存和索引按 version_id / content_digest 失效 |

## 5. Dataset 级治理

Dataset 记录 source_uri、source_revision、license、permitted_use、region、contains_pii、retention_policy 和 access_policy。治理范围与数据管理粒度一致，不建立更细粒度的合规实体。

# 七、多模态 DatasetVersion 示例

| modalities | Dataset | stage / status | storage | schema_format | schema_definition 摘要 |
|-|-|-|-|-|-|
| [TEXT] | dolly_sft | TRAINING_READY / COMMITTED | PARQUET | ARROW | messages: list<struct<role, content>> |
| [IMAGE] | coco_benchmark | TRAINING_READY / PUBLISHED | LANCE | ARROW | image: large_binary；annotations: list<struct<bbox, label>> |
| [VIDEO] | ucf101_train | PROCESSED / COMMITTED | LANCE | ARROW | video: large_binary；duration: float32；label: string |
| [IMAGE, TEXT] | image_caption_sft | ANNOTATED / COMMITTED | LANCE | ARROW | image: large_binary；caption: string；embedding: fixed_size_list |
| [ROBOT_STATE, ACTION] | pointmaze_offline_rl | RAW / COMMITTED | LANCE / HDF5 | ARROW | observations: list<struct>；actions: list<float32>；reward: float32 |

这些示例只描述整个 DatasetVersion。schema_definition 描述存储内部的字段和类型；文件、行、帧、episode 或分片仍由 storage_uri 指向的数据格式内部管理，不进入平台 ERD。
