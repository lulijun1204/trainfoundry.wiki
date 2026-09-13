# Apache Data-Juicer：数据处理框架

[← 返回 Wiki 首页](Home)


# 1. 一句话定位

Data-Juicer 是面向基础模型时代的**可组合数据处理框架**：用 YAML Recipe 或 Python API 把数据加载、清洗、改写、打分、过滤、去重、选择、聚合、分析和导出组织成可复现流水线，并在单机 Hugging Face Datasets 与分布式 Ray Data 两种数据引擎上执行。

它解决的是“已有原始数据怎样加工为可训练、可评测或可供 RAG 使用的数据”这一段，而不是数据从哪里爬取、模型如何训练、任务如何长期调度。

# 2. 定位与能力边界

| 维度 | 框架内能力 | 不负责或需要外部系统 |
|-|-|-|
| 数据对象 | 文本、图片、音频、视频、多模态样本，以及指令、对话、Agent Trace 等结构化记录 | 通用网页抓取、消息采集、数据库 CDC 等源端采集 |
| 处理能力 | 格式统一、Mapper 改写、Filter 质量门控、Deduplicator 去重、Selector 选样、Grouper/Aggregator 聚合、Pipeline 组合 | 完整标注平台、人工审核工作台；仓库里有 Label Studio 工具集成，但不是框架主内核 |
| 质量理解 | 统计字段生成、分布与相关性分析、OP 前后变化追踪、资源监控和小样本探测 | 自动保证“数据真实、合法、无偏”；质量标准仍由 Recipe、模型和人工规则决定 |
| 运行规模 | 单机多进程、Ray 集群、分区 Ray 执行、Checkpoint、算子资源声明与隔离环境 | 通用工作流调度平台、资源队列、跨团队任务治理；通常交给 PAI、Kubernetes、Airflow 等 |
| 存储与交换 | 本地、Hugging Face、S3/HDFS 等加载路径；JSON/JSONL、CSV、Parquet、文本及多种 Ray 读写格式 | 数据湖元数据治理、版本目录、权限审批和长期生命周期管理 |
| 模型关系 | 可在算子中调用传统模型、LLM/VLM、vLLM 或外部 API 做打分、抽取与合成 | 模型训练框架本身；Data-Juicer 产出训练数据，但不替代 PyTorch、Transformers、训练平台 |

**最适合。** 预训练语料清洗、SFT/偏好数据加工、多模态数据筛选、Agent 交互质量治理、RAG 文档归一化与切块，以及需要复现实验的数据配方。

**不适合单独承担。** 全网爬虫、实时流处理、事务型 ETL、模型训练和在线低延迟推理。典型组合是“采集系统 → 对象存储/数据湖 → Data-Juicer → 训练或 RAG 系统”。

# 3. 总体架构

```mermaid
flowchart LR
    A[CLI dj-process / Python API] --> B[配置解析 init_configs]
    B --> C[DatasetBuilder]
    C --> D1[NestedDataset / HF Datasets]
    C --> D2[RayDataset / Ray Data]
    B --> E[OPERATORS Registry]
    E --> F[Mapper / Filter / Deduplicator / Selector / Grouper / Aggregator / Pipeline]
    D1 --> G1[DefaultExecutor]
    D2 --> G2[RayExecutor]
    D2 --> G3[PartitionedRayExecutor]
    F --> G1
    F --> G2
    F --> G3
    G1 --> H[Exporter / RayExporter]
    G2 --> H
    G3 --> H
    G1 -.-> I[Monitor / Tracer / Checkpoint / DAG Events]
    G2 -.-> I
    G3 -.-> I
```

核心设计是把“数据容器”和“处理算子”分开：Recipe 只描述按顺序执行的算子及参数；DatasetBuilder 决定如何产生数据集；Executor 决定用哪种计算引擎执行；Exporter 决定结果如何落盘。新算子通过 Registry 接入，不需要修改执行器主链。

# 4. 代码组织结构

| 目录或文件 | 职责 | 阅读重点 |
|-|-|-|
| `pyproject.toml` | 包元数据、依赖分组、构建配置和 CLI 入口 | `dj-process`、`dj-analyze`、`dj-install`、`dj-mcp` |
| `tools/process_data.py` | 处理任务的实际 CLI 入口 | 配置初始化 → 选择 Executor → `executor.run()` |
| `data_juicer/config/` | YAML/CLI/env 解析、动态算子参数注册、目录和日志初始化 | `config.py:init_configs`、`init_setup_from_cfg`、`update_op_process` |
| `data_juicer/core/data/` | 统一数据集抽象、加载策略、Schema 与校验 | `DatasetBuilder`、`NestedDataset`、`RayDataset`、`DataLoadStrategyRegistry` |
| `data_juicer/core/executor/` | 本地、Ray、分区 Ray 执行器，以及 DAG 计划和事件记录 | `default_executor.py`、`ray_executor.py`、`ray_executor_partitioned.py` |
| `data_juicer/ops/` | 算子基类、算子注册表、加载、融合和各类具体算子 | `base_op.py`、`load.py`、`op_fusion.py` |
| `data_juicer/analysis/` | 整体、列级、相关性和多样性分析 | 从 `stats`/`meta` 字段生成统计表和图 |
| `data_juicer/core/exporter.py`、`ray_exporter.py` | 结果、统计信息和分片导出 | 格式路由、辅助字段移除、加密导出 |
| `data_juicer/format/` | 本地文件格式识别与统一 | JSON、CSV、TSV、Parquet、Text formatter |
| `data_juicer/utils/` | 缓存、Checkpoint、模型、资源、Ray、S3/HDFS、多媒体等基础设施 | 大量跨模块能力集中于此 |
| `demos/` | 本地、Ray、多模态、Agent、分区与 Checkpoint 示例 | 理解 Recipe 的首选入口 |
| `tests/` | 单元与集成测试 | 当前约 320 个 `test_*.py` 文件 |

当前仓库中仅按一级文件计数，Mapper 约 141 个、Filter 约 58 个、Deduplicator 约 12 个，另有 Selector、Grouper、Aggregator 和 Pipeline；`data_juicer` 下 Python 代码约 8.2 万行。数量会随提交变化，理解框架时应关注“基类 + Registry + Executor”，而不是逐个阅读全部算子。

# 5. 执行流程

## 5.1 CLI 主流程

1. **启动。** 用户执行 `dj-process --config recipe.yaml`。开发态下 `data_juicer.tools.__init__` 使用 MetaPathFinder 把 `data_juicer.tools.process_data` 映射到仓库顶层 `tools/process_data.py`。
2. **解析配置。**`init_configs()` 先读取基础参数，再从 YAML 找出实际用到的算子，只为这些算子动态注册 CLI 参数；随后合并 YAML、命令行、环境变量和默认值。
3. **初始化运行目录。** 解析 `export_path`/`work_dir`/`job_id`，建立日志、缓存、临时目录；处理远端路径、加密模式、缓存和 Checkpoint 互斥关系。
4. **选择执行器。**`executor_type` 可为 `default`、`ray` 或 `ray_partitioned`。
5. **加载数据。**`DatasetBuilder` 把旧式 `dataset_path` 或结构化 `dataset` 配置改写成加载策略，并返回 `NestedDataset` 或 `RayDataset`。
6. **实例化算子。**`load_ops()` 从全局 `OPERATORS` Registry 按名称取类、传参构造对象，并保存原始 OP 配置供 Checkpoint 使用。
7. **计划与优化。** 可生成 DAG 执行计划与事件上下文；开启 `op_fusion` 时合并共享中间变量的 Filter，并在显式安全声明和显存预算满足时融合连续 GPU Mapper。
8. **逐 OP 执行。** 数据集把每个 OP 路由到 `op.run()`；Mapper 映射样本，Filter 先算统计再过滤，Deduplicator 先算哈希再做全局消重。
9. **导出与收尾。** Exporter 移除不要求保留的 `stats`/`hash` 辅助列，按格式或分片写出结果，并汇总监控、Trace、日志和任务事件。

## 5.2 本地 DefaultExecutor

`DefaultExecutor` 以 Hugging Face `Dataset` 为底座。`NestedDataset.process()` 串行遍历 Recipe 中的 OP，但单个 OP 内通过 `Dataset.map/filter(num_proc=...)` 多进程并行。每个 OP 前根据 CUDA/不可 fork 属性选择 multiprocessing context，执行后可写 Checkpoint、资源监控和数据变化 Trace。

这里的“DAG”主要承担执行计划、依赖表示和事件监控；默认执行器的实际数据变换仍是 Recipe 顺序执行，并不会自动把任意无依赖 OP 并行调度。

## 5.3 RayExecutor

`RayExecutor` 把数据包装为 `RayDataset`，Mapper/Filter 主要落到 Ray Data 的 `map_batches`/`filter`。GPU 或显式 actor 模式使用 `ActorPoolStrategy`，普通 CPU 算子使用 `TaskPoolStrategy`；算子可带独立 `runtime_env`。流水线是惰性构建的，执行器在导出前调用 `materialize()` 强制执行并采集真实行数和耗时。

当前 `RayDataset` 明确处理 Mapper、Filter、Deduplicator 和 Pipeline；其他算子类型会报 `NotImplementedError`。值得注意的是 `RayExecutor` 类注释仍写“仅支持 JSON”，但实际读取路由已经覆盖 JSON/压缩 JSON、Parquet、CSV、Text、WebDataset、Lance 等，阅读时应以代码路径为准。

## 5.4 PartitionedRayExecutor

该执行器先用一个 DatasetBuilder 加载完整逻辑数据集，再确定手工或自动分区数，用 Ray Dataset `split` 生成确定性分区。驱动端以线程池并行推进多个分区，每个分区克隆一份 OP 对象，避免 `runtime_env`、Trace 等可变状态互相污染。

普通样本级 OP 可以分区并行；遇到 Deduplicator 等全局操作时，DAG Strategy 标记 convergence point：先处理各分区的前置 OP，合并分区，再在全局数据集上执行后续操作。Checkpoint Manager 可按每个 OP、每 N 个 OP 或指定 OP 分组落盘，并按 `job_id` 恢复。

## 5.5 Python API 流程

Python API 跳过 CLI 和文件加载，可直接构造 `NestedDataset`，实例化若干 OP 后调用 `dataset.process([...])`。这条路径复用同一个 OP 基类与数据集执行逻辑，适合 Notebook、服务接口或上层业务代码嵌入。

# 6. 核心模块逻辑解析

## 6.1 配置系统：从 Recipe 到可执行对象

`config.py` 是控制面入口。基础 Parser 定义全局配置，随后根据 YAML 中的 `process` 列表，仅对被引用的 OP 调用 `jsonargparse.add_class_arguments()`，把算子构造函数参数暴露为配置项。最后 `update_op_attr()` 将全局 `text_key`、媒体字段名、`num_proc`、错误跳过策略和 `work_dir` 补进每个 OP。

自定义算子由 `custom-operator-paths` 动态 import；只要模块导入时执行 Registry 装饰器，就能被 Recipe 按名字引用。配置初始化还会主动处理几个关键约束：开启 OP Fusion 会关闭本地 Checkpoint；加密读写会强制关闭 HF 缓存，避免明文 Arrow Cache 落盘。

## 6.2 DatasetBuilder：加载策略路由

`DatasetBuilder` 将数据配置标准化为一个或多个 config，然后用三元键 `(executor_type, data_type, data_source)` 从 `DataLoadStrategyRegistry` 选择策略。Registry 支持通配符和“最具体匹配优先”。本地执行最终走 Formatter/HF Datasets；Ray 执行走 Ray Data reader。多数据集在本地模式可按权重采样后拼接；当前 Ray Builder 对多数据集混合仍有限制。

## 6.3 数据集抽象：NestedDataset 与 RayDataset

`NestedDataset` 继承 HF `Dataset`，增强点包括嵌套字段访问、统一 `Schema`、map/filter 包装、Fingerprint、缓存压缩和自动清理。它的 `process()` 是本地真正的 OP 驱动循环。

`RayDataset` 是组合式包装，内部字段 `data` 指向 Ray Dataset。它维护列集合以避免反复调用 `columns()` 打断流式计划，并根据 OP 类型构造 Ray Data stage。两者共同实现 `DJDataset` 接口，但运行语义并非完全一致，因此新算子必须分别验证本地和 Ray 行为。

## 6.4 OP 基类：统一生命周期

| 类型 | 语义 | 本地核心调用 |
|-|-|-|
| Mapper | 样本 → 修改后的样本 | `dataset.map(process)` |
| Filter | 先计算 stats，再根据范围或逻辑返回保留布尔值 | `map(compute_stats)` → `filter(process)` |
| Deduplicator | 先生成 hash/signature，再在数据集级别消重 | `map(compute_hash)` → `process(dataset)` |
| Selector | 按分数、频率或规则进行数据集级选样 | `process(dataset)` |
| Grouper | 样本集合 → 分组后的批样本 | 生成 list 后重建 NestedDataset |
| Aggregator | 分组样本 → 聚合样本 | `dataset.map(process)` |
| Pipeline | 把一组 OP 封装为更高阶处理单元 | 子类自定义 `run()` |

`OP` 统一保存文本/媒体字段、批大小、CPU/GPU、并行度、runtime env、错误策略和构造参数。Mapper/Filter 禁止子类覆盖公共 `process`，要求实现 `process_single` 或 `process_batched`，基类再包上批处理适配、异常降级和 Trace。这使大量算子遵循相同生命周期。

## 6.5 Registry 与算子发现

`data_juicer.ops.__init__` 导入 mapper/filter/deduplicator 等包，各具体模块通过 `@OPERATORS.register_module(name)` 把类放入全局字典。`load_ops()` 只做名称查找和构造，不包含复杂反射。优点是扩展简单、Recipe 稳定；代价是启动时会导入较大的算子树，因此项目大量使用 LazyLoader 把重依赖延迟到真正执行阶段。

## 6.6 OP Fusion 与自适应执行

Filter Fusion 会识别共享中间变量（分词结果、图像、音频、视频、抽帧等）的相邻 Filter，把它们组合成 `FusedFilter`，减少重复解码和中间计算。Probe 策略还能按小样本测速结果调整过滤顺序，让更快且能尽早缩小数据量的过滤器先执行。

连续 GPU Mapper 的 stage fusion 更保守：算子必须显式声明安全、输出列互不冲突、没有前后依赖、runtime env 兼容，且估计显存之和不能超过预算。`Adapter` 还可用小批量探测资源利用率与吞吐，为批大小和并行度提供建议。

## 6.7 Analyzer：只算指标，不真正过滤

`dj-analyze` 复用同一套加载和 OP 系统，但对 Filter 暂时把 `process` 置空，只运行 `compute_stats`；Tagging OP 则正常运行。随后针对 `stats`/`meta` 做 Overall、Column-wise 和 Correlation 分析。它回答“数据分布是什么、阈值应该怎么定”，而 `dj-process` 才真正执行筛除和改写。

## 6.8 可观测性、缓存与恢复

Monitor 记录每个 OP 的耗时及 CPU/GPU/内存资源；Tracer 抽样记录 Mapper 前后变化、Filter 被删样本和重复对；EventLoggingMixin 记录任务、DAG 节点和分区事件。HF Cache 通过 Dataset Fingerprint 复用中间结果，OP 的指纹会排除 `work_dir` 等不影响变换结果的执行属性。

本地 Checkpoint 在 OP 完成后保存数据集并记录已执行配置；分区 Ray 则由 `RayCheckpointManager` 按分区和 OP 组保存。二者都是“数据处理恢复”，不是完整的外部工作流事务保证。

## 6.9 核心算子实现详解：去重与多模态清洗

这一节从源码调用链解释算子“到底怎么跑”。Data-Juicer 的最小处理单元是一条样本记录；文本通常位于 `text`，图片和视频分别是 `images`、`videos` 路径列表，也可通过全局配置改字段名。Mapper 改写记录或媒体文件，Filter 计算指标后保留/删除整条记录，Deduplicator 则需要在样本之间建立全局关系。

### 6.9.1 三类算子的实际执行骨架

| 类型 | 执行链 | 结果落点 |
|-|-|-|
| Mapper | `dataset.map(process)` | `process_single` / `process_batched` 返回修改后的样本；文本直接改字段，媒体 Mapper 通常生成新文件并改写路径。 |
| Filter | `map(compute_stats)` → `filter(process)` | 第一阶段把指标写入 `__dj__stats__`，第二阶段读取指标并返回布尔值。False 删除的是整条样本。 |
| Deduplicator | `map(compute_hash)` → `process(dataset)` | 先并行计算每条样本的签名，再在数据集级聚类或维护已见集合，最后只保留代表样本。 |

`OP.run()` 会按需补齐 `__dj__stats__`、标签元数据和索引列；基类再统一处理 batch、CPU/GPU 并行度、异常跳过、缓存指纹和 Trace。因而具体算子文件通常只实现“指标怎么计算”“样本怎么改”和“是否保留”。

### 6.9.2 精确文本去重：document_deduplicator

**第一阶段：规范化并计算 MD5。** `compute_hash()` 读取 `sample[text_key]`，可先转小写；开启 `ignore_non_character` 时会删除空白、数字和 ASCII 标点。随后对 `text.strip().encode("utf-8")` 计算 MD5，写入临时列 `__dj__hash`。这一步由 Dataset 的 map 并行执行。

**第二阶段：按数据集顺序保留第一次出现。** `process()` 创建进程内 `set`，以单进程 `dataset.filter()` 顺序扫描：hash 未出现则加入集合并返回 True，已出现则返回 False。开启 Tracer 时会先按 hash 聚合索引，挑出最大的若干重复组，并在筛选时收集样本对；同时关闭该次筛选的缓存复用，避免 Trace 副作用被缓存吞掉。

```python
for sample in dataset:
    key = md5(normalize(sample[text_key]))
    if key in seen:
        drop(sample)
    else:
        seen.add(key)
        keep(sample)
```

这里的“相同”完全由规范化选项定义。默认情况下，一个空格、大小写或标点变化都会得到不同 hash；开启忽略选项后则可能把原本不同的字符串折叠为同一键。保留策略固定为输入顺序中的首条记录，不会按长度、质量分或来源优先级自动选择“最好”的副本。

### 6.9.3 近似文本去重：MinHash、SimHash 与行级去重

**MinHash LSH。** `document_minhash_deduplicator` 先根据语言形态选择空格、字符、标点或 SentencePiece 分词，再用滑动窗口生成 shingle 集合。每个 shingle 取 32 位 SHA-1；固定随机种子生成多组置换，逐置换取最小值形成 MinHash 签名。签名按 band 切片，band/row 数可显式设置，也可依据 Jaccard 阈值最小化假阳性与假阴性的加权概率自动求得。

全局阶段为每个 band 建立“band hash → 样本 ID 集合”的哈希表；共享任一 band 桶的样本通过 Union-Find 合并为连通簇，最后仅保留 `union_find.find(index) == index` 的根节点。临时 MinHash bytes 列会在导出前删除。它是 LSH 候选聚类，不会对每个候选对再次精确计算 Jaccard，因此阈值是概率边界而非绝对判定线。

**SimHash。** `document_simhash_deduplicator` 同样先分词和 shingle，再得到 64 位 SimHash。`simhash.find_all()` 按 `num_blocks` 与最大 Hamming 距离查找相似 hash 对；源码把匹配对建成无向图，BFS 求连通分量，然后每个连通分量只保留首次遇到的样本。连通性具有传递效应：A 接近 B、B 接近 C 时，即使 A 与 C 不直接满足阈值，也可能落入同一簇。

**行级去重。** `document_line_deduplicator` 并非删除整篇文档。它逐文档按换行拆分，为非豁免行计算 MD5；短行、纯括号行、Markdown 标题、LaTeX 环境声明和纯 HTML 标签可配置为跳过。全局阶段统计每个行 hash 出现于多少个不同文档，文档频次严格大于 `frequency_threshold` 的行被视为模板/页脚，再通过一次 map 从所有文档正文中删除，最后移除临时 `__dj__line_hashes` 列。

| 算子 | 适合问题 | 主要代价/误差来源 |
|-|-|-|
| `document_deduplicator` | 完全相同或规范化后相同的文档 | 精确、简单；不能识别改写和局部重复。 |
| `document_minhash_deduplicator` | 词片集合高度重合的近重复 | 签名、band 哈希表与 Union-Find 占内存；LSH 存在假阳性/假阴性。 |
| `document_simhash_deduplicator` | 局部改写、相近文本的 Hamming 检索 | 结果受 shingle、block 和距离阈值影响，图连通分量会传递合并。 |
| `document_line_deduplicator` | 跨网页模板、版权声明、导航和页脚 | 删除的是高文档频次行，阈值过低可能误删合法公共句。 |

### 6.9.4 图像和视频去重到底比较什么

**图像去重比较感知 hash 的拼接值。** `image_deduplicator` 通过 `load_data_with_context()` 从路径或 `image_bytes` 加载为 RGB PIL Image，对样本内每张图按顺序计算 pHash/dHash/wHash/aHash，并把多个 hash 直接拼接为样本级 `__dj__imagehash`。后续仍用“已见集合”只保留首条。这里识别的是图像感知 hash 完全相等，并不是对 hash 计算可调 Hamming 距离；一条记录中的图片数量或顺序变化也会改变组合键。

**视频去重比较编码视频包的 MD5。** `video_deduplicator` 用 PyAV 打开容器，遍历所有视频流的 demux packet，把每个视频 packet 的原始 bytes 依次送入一个 MD5。它不解码为画面，也不做视觉特征匹配，因此可以高效识别相同编码内容，但重新编码、转码参数变化或容器中 packet 表示变化通常会产生不同 hash；它不是视频感知去重。

`consider_text=True` 时，最终键变为“媒体 hash + 文本 MD5”的二元组，只有两者都相同才删除。没有媒体时，本地算子默认保留所有记录；但开启 `consider_text` 后，空媒体 hash 会与文本 hash 组合，因此仍可按文本去重。

### 6.9.5 Ray 精确去重：为什么实现成 Filter

Ray 中各 worker 不能各自维护独立 `set`，否则只能做到分区内去重。因此 `RayBasicDeduplicator` 继承 Filter：`compute_stats_single()` 计算 hash 后访问共享后端，以原子方式得到 `is_unique`，写入 `__dj__is_unique`；Filter 第二阶段直接按该布尔值删记录。

默认 `ray_actor` 后端创建多个 `DedupSet` Actor，并把 hash 确定性路由到其中一个 Actor，Actor 的串行方法调用保证“检查并加入”原子化；`redis` 后端则使用 `SETNX`。RayDataset 会提前创建共享 Actor，并强制以 task 使用同一个算子实例；在需要时 materialize 计算结果，避免惰性计划被二次执行、重复消费去重状态。分布式并发下能保证每个 hash 最终只留下一个，但具体哪条成为代表样本不应被当作稳定排序语义。

Ray 图像/视频精确去重把“无媒体”映射为同一个 `EMPTY` hash，因此多条缺失该媒体的样本只会保留一条；这与本地 image/video deduplicator 默认保留所有空媒体样本不同。RedisBackend 初始化还会对当前连接选中的 Redis DB（默认 URL 对应 DB 0）执行 `flushdb(0)`，生产环境必须使用隔离实例并先审核这一行为。

### 6.9.6 文本清洗：先改写，再计算质量指标

文本 Mapper 直接修改 `text_key`。例如 `clean_html_mapper` 先把列表标签替换成换行和星号，再用 Selectolax 解析 HTML 并取纯文本；`fix_unicode_mapper` 使用 ftfy 修复乱码并按 NFC/NFKC/NFD/NFKD 规范化。二者都是 batched Mapper，接收“字段名 → 值列表”，批量替换文本列后返回。

文本 Filter 则把质量判断拆成“算分”和“过阈值”。`text_length_filter` 计算字符数并缓存为 `text_len`；`flagged_words_filter` 分词、大小写与特殊字符归一化后，计算敏感词命中数/总词数；`perplexity_filter` 用 SentencePiece 分词，再累计 KenLM 的行级 log score，以 `10 ** (-logits / length)` 计算困惑度。最终统一由 `get_keep_boolean()` 判断闭/开区间，也支持 `reversed_range` 反选区间。

算子顺序会改变结果：HTML 清理、Unicode/空白/标点规范化通常应在长度、词比例、困惑度和文本去重之前；否则指标与 hash 仍基于未清洗文本。Data-Juicer 严格按 Recipe 顺序执行，不会自动推断这种语义依赖。

### 6.9.7 图像清洗：路径/字节加载、样本级打分与文件改写

`load_data_with_context()` 是图像算子的公共入口：优先读取样本内对应的 `image_bytes`，否则按路径加载；`load_image()` 最终返回 RGB PIL Image。同一条样本出现重复路径时只加载一次；Filter Fusion 开启 context 后，相邻图像 Filter 还能复用已解码对象。

不同 Filter 的差别主要在指标计算。`image_size_filter` 只读取字节长度或文件大小，不解码图像；`image_aesthetics_filter` 用 processor 形成张量，在 GPU 模型上输出美学 logits，特定模型的 0～10 分会除以 10；`image_nsfw_filter` 对分类 logits 做 softmax，并取类别索引 1 作为 NSFW 概率。指标均以“每张图一个值”的数组写入 stats。

一条样本含多张图时，`any_or_all` 将每张图的阈值判断聚合为样本级布尔值：`any` 表示至少一张合格就保留整条记录，`all` 表示全部合格才保留。它不会从 `images` 列表中单独剔除不合格图片；若需要媒体级裁剪，应另写 Mapper。

上述图像 Filter 在无图片时把指标写为空数组，并显式返回 True，所以默认不会因为媒体缺失而删样本。是否需要先过滤“必须含图”的记录，应由独立规则或数据 Schema 校验决定。

图像 Mapper 会产生真实文件副作用。以 `image_face_blur_mapper` 为例：加载图像 → OpenCV Haar 分类器检测人脸框 → 逐框裁剪并模糊 → 用 `transfer_filename()` 生成确定性的输出路径并保存 → 将 `images` 改为新路径，同时保留 `__dj__source_file__` 指向原文件；若样本含 image bytes，也同步更新对应内容。`image_blur_mapper` 的整体模糊流程相同，只是按概率选择是否处理。

### 6.9.8 视频清洗：元数据、抽帧、光流和重新编码

视频字段是路径列表，常见 Filter 通过 PyAV 或统一 video reader 打开容器。`video_duration_filter` 读取 reader metadata 的秒数；`video_resolution_filter` 读取第一个视频流 codec context 的 width/height。未开启 context 时算子完成后立即关闭容器；融合执行时则把容器暂存在 `__dj__context__`，由融合算子最后统一关闭。

`video_motion_score_filter` 的成本更高：它按目标 FPS 跳帧采样，可先缩放帧，再对相邻灰度帧调用 OpenCV Farneback 稠密光流，计算光流向量幅值的均值；开启 relative 时再除以画面对角线。各帧均值聚合为视频 motion score，用上下限同时剔除过静态或运动过激的视频。

`video_nsfw_filter` 可以直接使用已有 frame field，也可以从视频提取全部关键帧或均匀抽取指定帧数。每帧经过图像 NSFW 分类模型后，按 `avg`/`max`/`min` 汇总成每个视频的分数，再按 `any_or_all` 决定是否保留整条样本。`max` 更偏保守，只要某一帧高风险，整个视频的风险分就高。

**当前源码审计注意：**`video_nsfw_filter.compute_stats_single()` 的 context 命中分支把缓存帧赋给变量 `frames`，后续却读取 `frame_images`。在 Filter Fusion 真正命中共享采样帧时，可能出现变量未定义或沿用上一次循环值；上线前应补充该分支测试并修正为读取缓存的 `frame_images`。

视频 Mapper 通常会重新编码媒体。`video_resize_resolution_mapper` 读取原始宽高，按上下界和宽高比策略求目标偶数尺寸，再调用 ffmpeg scale 输出新视频；`video_remove_watermark_mapper` 在指定 ROI 均匀抽帧，以像素值稳定性或跨帧像素多样性生成水印 mask，膨胀 mask 后对每一帧调用 OpenCV inpaint，并通过 PyAV 重新编码输出。完成后两者都会改写 `videos` 路径并记录原始 `source_file`。

### 6.9.9 多模态 Filter Fusion 如何避免重复解码

图像、视频 Filter 通过 `@LOADED_IMAGES`、`@LOADED_VIDEOS`、`@INTER_SAMPLED_FRAMES` 等 Registry 声明可共享的中间变量。相邻且共享同类中间量的 Filter 会被包装为 `FusedFilter`：批次开始时为每条记录创建临时 context，第一个算子把已加载图像、视频容器或采样帧写入其中，后续算子命中同一 key 后直接复用；所有 Filter 的布尔结果做逻辑 AND，批次结束后关闭视频容器并删除 context。

Fusion 只减少解码、分词和中间对象构造，并不会改变每个 Filter 的阈值或统计字段。Mapper 产生新媒体文件、Deduplicator 需要全局状态，不能简单套用同一种 Filter Fusion 语义。

### 6.9.10 一条典型清洗 Recipe 的执行含义

```yaml
process:
  - fix_unicode_mapper:
      normalization: NFC
  - clean_html_mapper: {}
  - text_length_filter:
      min_len: 50
      max_len: 20000
  - flagged_words_filter:
      lang: all
      max_ratio: 0.045
  - document_minhash_deduplicator:
      tokenization: space
      window_size: 5
      jaccard_threshold: 0.7
  - image_nsfw_filter:
      max_score: 0.5
      any_or_all: all
  - video_duration_filter:
      min_duration: 1
      max_duration: 300
      any_or_all: all
```

这段 Recipe 的真实含义是：先规范化并去 HTML，再基于清洗后的文本算长度和敏感词比例；随后对剩余样本做全局 MinHash 聚类；最后分别计算每张图片的 NSFW 分数和每段视频的时长，并在“全部媒体均合格”时保留整条记录。它不会自动删除单张坏图，也不会在媒体 Mapper 写出新文件后自动清理旧文件。

**源码入口：**`data_juicer/ops/base_op.py`、`data_juicer/ops/deduplicator/`、`data_juicer/ops/filter/`、`data_juicer/ops/mapper/`、`data_juicer/utils/mm_utils.py`、`data_juicer/ops/op_fusion.py`。

# 7. 扩展一个新算子的最短路径

1. 选择语义基类。例如逐条清洗选 Mapper，需要统计值并按阈值筛选选 Filter，全局去重选 Deduplicator。
2. 用 `@OPERATORS.register_module("my_op")` 注册稳定名称。
3. 实现 `process_single`/`process_batched`，声明 CPU/GPU、依赖包、输入输出列和批处理属性。
4. 如果要支持 Ray，检查对象可序列化、构造参数可重建、PyArrow batch 返回 Schema 稳定，并决定 TaskPool 或 ActorPool。
5. 补充 Recipe、文档和本地/Ray 测试；通过 `custom-operator-paths` 可先在仓库外试运行。

# 8. 关键工程判断与注意点

**Recipe 是线性事实源。** DAG 模块增强了规划和监控，分区模式还能表示收敛点，但当前多数执行仍以 Recipe 顺序为主，不应把它理解为任意 DAG 编排引擎。

**本地与 Ray 不是透明替换。** 本地支持的 OP 类型更完整；Ray 当前显式支持 Mapper、Filter、Deduplicator、Pipeline。数据格式、批 Schema、对象序列化和全局算子语义都需要单独验证。

**全局算子决定扩展上限。** Mapper/Filter 很容易数据并行；全局去重、选择或依赖全量统计的操作需要 convergence、shuffle 或专用 Ray 实现，往往是规模化瓶颈。

**依赖面很宽。** 核心依赖较轻，但 vision/nlp/audio/distributed/AI services 等 optional extras 很大；OP-level runtime env 能缓解冲突，却会增加环境构建和调试成本。

**错误跳过默认需谨慎。** 全局配置会把 `skip_op_error` 注入算子。生产任务若选择跳过单样本错误，需要同时审计错误日志和丢弃比例，避免静默形成数据偏差。

# 9. 建议阅读顺序

1. `demos/process_simple/process.yaml`：先理解 Recipe。
2. `tools/process_data.py`：确认入口和 Executor 选择。
3. `config/config.py:init_configs`：理解 Recipe 如何变成运行配置。
4. `core/executor/default_executor.py:run`：看完整主链。
5. `core/data/dj_dataset.py:NestedDataset.process`：看本地逐 OP 循环。
6. `ops/base_op.py`：理解不同 OP 的统一生命周期。
7. `core/data/ray_dataset.py:_run_single_op`：理解 Ray stage 映射。
8. `core/executor/ray_executor_partitioned.py`：最后阅读分区、收敛和恢复。

# 10. 总结

Data-Juicer 的框架价值不在某个单独清洗算法，而在一套稳定的组合协议：**Recipe 描述意图，Registry 提供算子，Dataset 统一数据语义，Executor 映射计算引擎，Exporter 与可观测模块完成生产闭环**。它非常适合作为“采集之后、训练之前”的数据加工层；要成为完整数据平台，还需要外部采集、存储治理、任务调度、权限和训练系统配合。
