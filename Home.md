# TrainFoundry 技术 Wiki

[返回 TrainFoundry 代码仓库](https://github.com/lulijun1204/trainfoundry)

本 Wiki 系统整理训练数据与 AI 基础设施的核心知识，覆盖数据接入、建模、校验、去重、质量、标注、训练消费、模型评测与反馈闭环。内容按技术依赖关系组织，仅保留可复用的工程原理、方法与实现参考。

## 全局视图

```mermaid
flowchart LR
    S[数据源与许可] --> R[不可变 Raw]
    R --> N[解析与标准化]
    N --> V[结构与语义校验]
    V --> D[过滤与去重]
    D --> Q[质量评分与标注]
    Q --> B[混合、切分与分片]
    B --> DV[DatasetVersion]
    DV --> T[训练与评测]
    T --> M[Model Artifact]
    M --> E[Eval 与问题样本]
    E --> S
```

系统的四个基础性质是：

1. 数据版本不可变，训练输入可精确复现。
2. 流水线幂等且可恢复，失败不会产生半成品版本。
3. 数据、代码、配置、镜像和模型制品均绑定明确版本。
4. 任一评测结果都能沿血缘追溯到数据源和处理运行。

## 章节导航

### 架构与数据契约

- [训练数据与 AI Infra 全流程架构](Architecture-Overview)
- [数据模型、版本与血缘](Data-Model-and-Lineage)
- [公开数据集与接入策略](Public-Datasets)

### 校验与标准化

- [校验与标准化总览](Validation-and-Standardization)
- [文本：JSONL、UTF-8、Arrow 与 Lance](Validation-Text)
- [Web 文本：WARC/WET 与 Common Crawl](Validation-Web-Text)
- [图像：ZIP、JPEG 与 COCO](Validation-Image)
- [视频：归档、容器、编码与完整解码](Validation-Video)
- [机器人轨迹：HDF5、Episode 与 Minari](Validation-Robot)

### 过滤与去重

- [多模态过滤与去重总览](Deduplication-Overview)
- [文本去重](Deduplication-Text)
- [图像去重](Deduplication-Image)
- [视频去重](Deduplication-Video)
- [机器人轨迹去重](Deduplication-Robot)

### 质量与标注

- [多模态质量与标注总览](Quality-and-Annotation)
- [文本质量](Quality-Text)
- [困惑度（PPL）](Perplexity)
- [图像质量](Quality-Image)
- [视频质量](Quality-Video)
- [机器人轨迹质量](Quality-Robot)
- [质量预筛、审计与代表样本选择](Quality-Governance)

### 开源框架

- [Apache Data-Juicer：数据处理框架](Apache-Data-Juicer)
- [Apache Nutch：通用爬虫框架](Apache-Nutch)

### AI 基础设施

- [数据格式、读取引擎与 Ray](Data-Engines-and-Ray)
- [模型架构、训练与推理](Training-and-Inference)
- [Transformer 完整计算过程详解](Transformer-Computation)
- [技术术语表](Glossary)

## 多模态方法矩阵

| 模态 | 典型输入 | 校验重点 | 近重复方法 | 质量重点 |
|-|-|-|-|-|
| 文本 | JSONL、Parquet、WARC/WET | 编码、结构、语言、字段约束 | MinHash、SimHash、Embedding | 可读性、相关性、事实性、安全性 |
| 图像 | JPEG/PNG、ZIP、COCO JSON | 解码、方向、尺寸、标注几何 | pHash、DCT、视觉 Embedding | 清晰度、曝光、内容与图文一致性 |
| 视频 | MP4/AVI、RAR、时序标注 | 容器、Codec、完整解码、Split | 关键帧 Hash、Clip Embedding、时序对齐 | 黑帧、冻帧、运动、音画与事件质量 |
| 机器人 | HDF5、RLDS、Episode | Shape、时间同步、单位、终止语义 | 轨迹 Hash、DTW、轨迹 Embedding | 物理有效性、任务结果、覆盖度与安全事件 |

## 阅读原则

- 先区分文件、Asset、Sample、Annotation 和 DatasetVersion，避免把物理对象与训练语义混为一谈。
- 先做确定性校验和轻量预筛，再做近重复召回与模型化质量判断。
- 将测量结果、决策、原因码、规则版本和阈值分开记录。
- 所有阈值都应通过代表性样本与边界样本校准，不能把通用默认值当成最终真值。
- 公开可下载不代表可任意使用；许可证、来源、隐私、区域和删除传播必须进入数据契约。
