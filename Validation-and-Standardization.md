# 校验与标准化总览

[← 返回 Wiki 首页](Home)

**一句话定义：**校验建立数据可信边界；标准化建立统一消费接口；二者共同把 RAW 数据变成可治理、可复现、可训练的数据资产。

# 1. 目的与边界

| 环节 | 回答的问题 | 是否改数据 | 主要输出 |
|-|-|-|-|
| 校验 | 数据是否完整、合法、可解析、可追溯？ | 否 | PASS / WARN / REJECTED、错误明细、QualityResultSet |
| 标准化 | 数据能否按统一 Schema 被下游消费？ | 是，且不应改变语义 | FIXED、PROCESSED DatasetVersion、lineage |
| 质量过滤 | 数据是否适合当前训练目标？ | 改变样本集合 | TRAINING_READY DatasetVersion、过滤原因 |

**核心原则：**RAW 永不覆盖；校验失败不静默跳过；内容、Schema、存储或样本集合发生变化时必须产生新 DatasetVersion。

# 2. 各领域常用方法

| 领域 | 校验 | 标准化 | 主要计算粒度 |
|-|-|-|-|
| Text | 编码与解析；空内容；必填字段/类型；长度；语言；非法字符；对话/偏好配对；重复与 split 泄漏 | UTF-8；Unicode NFC；换行；字段映射；稳定 sample_id；按类型区分自然语言、代码、Markdown 和 HTML 清理 | 文件、数据行、样本、数据集全局 |
| Image | magic bytes/MIME；完整解码；损坏/截断；尺寸与宽高比；色彩/通道；EXIF；bbox/polygon/keypoint 与图片引用 | 方向；sRGB/RGB；透明通道策略；隐私 EXIF 清除；图片变换与标注坐标同步 | 文件、图片、标注对象、数据集全局 |
| Video | 容器/codec；音视频流；duration/fps/frame count；时间戳；坏帧；clip 范围；标签与 split 泄漏 | 时间基准；容器/codec；像素格式；音频采样率；clip manifest；保存转码参数和帧映射 | 文件、视频、帧/窗口、数据集全局 |
| Robot / Trajectory | episode/step 长度；shape/dtype；有限值；时间单调；action bounds；terminal；多传感器同步；校准与关节限位 | episode/step Schema；单位；坐标系；四元数顺序；时间单位；action mode；缺失 mask；原始索引映射 | 文件、episode、step/序列、数据集全局 |

**不作为通用标准化：**全部小写、删除标点、拼写改写、图片无条件转 JPEG、视频无条件重编码、轨迹无条件插值/归一化。这些可能改变语义，应放入有版本的训练 recipe。

# 3. 计算模式

| 模式 | 处理单位 | 典型检查 | 默认策略 |
|-|-|-|-|
| 文件级 | 文件、对象、压缩包、分片 | 大小、SHA-256、CRC、magic bytes、容器、来源 | 全量 |
| 数据行级 | JSONL 行、表记录、annotation | 解析、必填字段、类型、枚举、空值、范围 | 逐行流式全量 |
| 样本/对象级 | 文本、图片、对话、clip、episode | 完整解码、领域结构、跨字段约束 | 关键合法性全量 |
| 序列/窗口级 | 视频帧、音视频窗口、robot step | 时间戳、同步、连续性、坏帧、传感器漂移 | 全量或固定窗口覆盖 |
| 数据集全局级 | DatasetVersion / split | 唯一性、引用完整性、去重、分布、split 泄漏 | 全局索引或分区归并 |
| 模型推理级 | 样本或样本对 | 语言、NSFW、水印、美学、困惑度、图文匹配 | 先抽样定阈值，再分层/全量 |
| 运行/版本级 | DatasetRun / DatasetVersion | 覆盖率、通过率、错误分布、发布门禁 | 每次运行汇总冻结 |

## 3.1 文件级通用校验框架

```text
发现文件 → 对账 manifest → 识别真实格式 → 流式读完并计算摘要 → 调用格式插件 → 校验包结构 → 输出结果
```

| 通用层 | 检查方法 | 失败示例 |
|-|-|-|
| 1. Manifest 对账 | 期望/实际文件集合、文件数、字节数、SHA-256；识别缺失、多余、重复和临时文件 | FILE_MISSING、UNEXPECTED_FILE、DIGEST_MISMATCH |
| 2. 文件属性 | 必须为可读普通文件；拒绝断链 symlink、socket/device；记录 mtime 和权限快照 | NOT_REGULAR_FILE、UNREADABLE |
| 3. 格式识别 | magic bytes / MIME / 扩展名 / 声明格式四方一致；禁止只信扩展名 | FORMAT_MISMATCH、UNKNOWN_FORMAT |
| 4. 物理完整性 | 从头流式读到 EOF，同时计算 SHA-256；读取前后 size/mtime 不变 | TRUNCATED、CONCURRENTLY_MODIFIED |
| 5. 格式插件 | JSONL 全文件解析；gzip CRC；ZIP/RAR 目录和成员校验；媒体容器可打开 | PARSE_ERROR、CRC_ERROR、CONTAINER_CORRUPT |
| 6. 归档安全 | 拒绝绝对路径、..、symlink/hardlink、加密成员；限制成员数、解压总量、压缩比和嵌套深度 | PATH_TRAVERSAL、ARCHIVE_BOMB、ENCRYPTED_ENTRY |
| 7. 数据包契约 | 期望目录/split/配套文件是否齐全；归档成员名是否唯一；跨包引用是否存在 | PACKAGE_INCOMPLETE、DUPLICATE_ENTRY |
| 8. 来源证据 | 保存 source URL、revision、ETag/Last-Modified、下载时间、许可证快照和 request fingerprint | PROVENANCE_INCOMPLETE |

## 3.2 model_data 的插件映射

| 目录/文件 | 通用检查 | 格式/数据包插件 | 当前观察 |
|-|-|-|-|
| wikitext / dolly / hh_rlhf/\*.jsonl | manifest、size、SHA-256、magic/扩展名 | 逐行 JSON 解析；split 文件集合；末行完整性 | 6 个已登记数据源中对应 3 类均通过 tf verify |
| common_crawl/\*.warc.wet.gz | manifest、size、SHA-256、gzip magic | gzip CRC；WET header；WARC record 边界和 Content-Length | gzip 完整性检查通过 |
| coco2017/\*.zip | manifest、size、SHA-256、ZIP magic | 成员 CRC；安全路径；val2017 图片集合；annotation 配套文件 | 两个 ZIP 的成员 CRC 检查通过 |
| ucf101/UCF101.rar + split.zip | 两文件必须成组存在；size、SHA-256、真实格式 | RAR 目录可读；split ZIP CRC；类别/视频成员与 split 引用对账 | RAR 可列目录，split ZIP CRC 通过 |
| robot/ | 期望数据源存在性和 manifest 对账 | Minari/HDF5 文件插件、episode 索引和 schema | 目录为空；全量 verify 因缺少 d4rl 数据源失败 |

**实现建议：**公共执行器负责 1–4、6、8；按文件类型注册 JSONL、gzip/WARC、ZIP、RAR、HDF5/Minari 插件负责 5；每个 Dataset 配置负责 7。这样新增数据集时复用执行器，只补格式插件或数据包契约。

**全量：**完整性、可解析性、必填字段、关键领域约束和低成本确定性标准化。**抽样：**快速预检、分布探索、阈值校准和高成本模型指标；抽样不能证明整批数据合法。

# 4. Dataset 元数据演进

```text
Dataset（稳定身份）
  → RAW DatasetVersion v1
  → QUALITY Run + QualityResultSet（不改内容）
  → NORMALIZE Run
  → PROCESSED DatasetVersion v2 + DERIVED_FROM v1
  → QUALITY Run + QualityResultSet（标准化后复检）
  → DEDUP / FILTER / SPLIT Run
  → TRAINING_READY DatasetVersion v3
  → TrainingRun 绑定冻结版本
```

| 阶段 | Dataset 元数据 | 规则 |
|-|-|-|
| RAW 入湖 | Dataset + RAW DatasetVersion；storage/schema/content digest、row_count、byte_size、split | 相同内容幂等复用 |
| 校验 RAW | QUALITY DatasetRun（NO_DATA_VERSION）+ QualityResultSet | 不改内容，不新增版本 |
| 标准化 | NORMALIZE / CLEAN / SCHEMA_MAPPING Run + PROCESSED DatasetVersion + DERIVED_FROM | 内容或 Schema 变化即新版本 |
| 标准化后复检 | PROCESSED version 上的新 QualityResultSet | 不能沿用 RAW 质量结论 |
| 去重/过滤/切分 | 新 DatasetVersion + FILTERED_FROM / SPLIT_FROM | 记录阈值、随机种子和保留/拒绝数量 |
| 发布训练版本 | TRAINING_READY；COMMITTED / PUBLISHED；绑定 TrainingRun | 冻结后内容、Schema、存储和 split 不可变 |

## 逐条结果与版本结果

| 结果层级 | 存储内容 | 落点 |
|-|-|-|
| 逐文件/逐行/逐样本 | sample_id、source_location、scope、rule_id、status、metrics、actions、validator_version | Parquet/JSONL detail artifact |
| 版本汇总 | passed、passed_count、rejected_count、summary、detail digest | QualityResultSet |
| 处理过程 | operator version/fingerprint、params、compute_key、状态 | DatasetRun |
| 版本关系 | source version、target version、relation type | DatasetLineage |

# 5. 最小发布门禁

| 门禁 | 通过条件 |
|-|-|
| 文件 | 摘要、格式、文件数量和传输完整性完成 |
| 记录 | 全部记录完成解析、Schema 和关键领域校验 |
| 异常 | REJECTED 可定位、可隔离，无静默丢弃 |
| 全局 | 引用、去重和 split 泄漏检查完成 |
| 治理 | QualityResultSet、DatasetRun、产物摘要和 lineage 完整 |
| 训练 | DatasetVersion 为 COMMITTED / PUBLISHED 后才可绑定 TrainingRun |

# 6. Pipeline 具体实现逻辑

Pipeline 统一由 `PipelineExecutor` 执行。对外可以继续表达为“dataset 输入、dataset 输出”，但这里的 dataset 必须是一个已固定的 `DatasetVersion` 引用，不能只传稳定的 `Dataset`。原因是输入位置、格式、Schema、stage 和内容摘要都属于版本。

## 6.1 核心对象与格式归属

| 对象 | 职责 | 关键字段 |
|-|-|-|
| Dataset | 稳定的数据资产身份 | 名称、领域、负责人、许可、治理边界 |
| DatasetVersion | 一次不可变的数据快照，也是 Pipeline 的实际输入与输出 | stage、storage_uri、storage_format、schema_format、schema_definition、content_digest |
| DatasetRun | 记录一次算子执行 | run_type、operator、params、compute_key、output_mode、status |
| QualityResultSet | 记录某个输入版本的质量结论 | dataset_version_id、run_id、passed、summary、counts、detail_uri |

`format` 已记录在 `DatasetVersion.storage_format`，不应放在 Dataset 上。RAW 与 Lance 用 `stage + storage_format` 联合区分：

| 数据形态 | stage | storage_format | schema_format |
|-|-|-|-|
| 原始数据 | RAW | JSON、JSONL、ZIP、WARC_GZIP、HDF5 等真实格式 | JSON_SCHEMA；无法解析时可登记最小容器 Schema |
| 标准数据 | PROCESSED | LANCE | ARROW |

因此，Pipeline 不读取“最新版本”，调用方必须显式固定 `version_id`。Lance 自身的存储版本也不能代替 TrainFoundry 的 DatasetVersion；`storage_uri` 必须指向可复现的 Lance 快照。

## 6.2 统一执行接口

```python
PipelineExecutor.execute(
    input_version: DatasetVersionRef,
    operator: PipelineOperator,
    context: ExecutionContext,
) -> PipelineExecutionResult

PipelineExecutionResult:
    run_id: str
    input_version_id: str
    effective_version_id: str
    output_version_id: str | None
    quality_result_set_id: str | None
    lineage_ids: list[str]
```

`effective_version_id` 用于保持 Pipeline 的可组合性：校验算子没有物化新数据时，它等于输入版本；转换算子生成新版本时，它等于输出版本。`output_version_id` 只表示本次真正新建的 DatasetVersion。

`PipelineExecutor` 负责统一执行生命周期：解析并锁定输入版本，检查 stage、status、format 和前置质量门禁，计算 `compute_key` 并复用成功结果，创建 DatasetRun，调用算子，持久化 QualityResultSet 或输出版本与 lineage，最后原子提交；失败时标记 Run 并清理未提交产物。具体算子只实现 Reader、处理逻辑和 Writer，不重复实现元数据事务。

## 6.3 三类算子的输入输出

| 算子 | 输入 | DatasetRun | 新 DatasetVersion | 结果 |
|-|-|-|-|-|
| 文件有效性校验 | RAW 版本 | QUALITY + NO_DATA_VERSION | 否 | QualityResultSet；effective version 为输入 |
| 数据有效性校验 | RAW 版本 | QUALITY + NO_DATA_VERSION | 否 | QualityResultSet；effective version 为输入 |
| Clean + Format | 校验通过的 RAW 版本 | NORMALIZE + NEW_VERSION | 是，同一 Dataset 下 | PROCESSED / LANCE / ARROW 版本与 lineage |

**文件有效性校验。** Reader 按 RAW 的真实格式工作，检查对象可读性、大小、SHA-256、CRC、magic bytes、压缩包/容器完整性、分片清单和来源一致性。它不修改数据，只生成汇总、错误计数和可选明细文件，并把引用写入 QualityResultSet。

**数据有效性校验。** 在文件校验通过后逐条或分批解析数据，检查必填字段、类型、编码、空内容、长度、语言以及领域约束。图片等媒体检查格式、尺寸、方向、损坏和引用可达性。该步骤仍然只产生 QualityResultSet，不创建“内容完全相同的新版本”。

**Clean + Format。** 这是一个组合物化算子，执行可解释的清洗、字段映射、类型归一、异常隔离和标准化写入，并直接生成 Lance，不需要先落 Parquet。输出版本固定为 `stage=PROCESSED`、`storage_format=LANCE`、`schema_format=ARROW`。大型图片、音视频默认保留外部对象 URI，在 Lance 中保存引用、摘要和结构化元数据；兼容性转码属于可选的后续派生版本。

质量门禁必须显式固定 QualityResultSet ID 或门禁策略，不能隐式读取“最新质量结果”。Clean + Format 只有在要求的文件与数据质量结果通过后才执行。

## 6.4 Clean + Format：新版本还是新 Dataset

**结论：默认产生同一 Dataset 下的新 DatasetVersion。** 清洗和格式化改变了内容表达、Schema 或存储格式，但没有改变数据资产的身份、用途和治理归属，所以使用 `output_mode=NEW_VERSION`，并令 `target_dataset_id=input.dataset_id`。

| 选择 | 适用条件 | 本流程 |
|-|-|-|
| NEW_VERSION | 同一资产身份下，内容、Schema、stage 或存储表达发生变化 | Clean + Format 默认使用 |
| NEW_DATASET | 形成独立、长期治理的资产；用途、负责人、许可、发布或废弃生命周期需要独立管理 | 仅满足独立资产条件时使用 |

若 Clean + Format 保留全部逻辑记录，lineage 使用 `DERIVED_FROM`；若删除或隔离了样本，使用 `FILTERED_FROM`。输出版本在数据文件、Schema、摘要、行数、字节数和 lineage 全部写入成功后才能从 DRAFT 提交为 COMMITTED。

## 6.5 推荐包结构

```text
pipeline/
  base.py                 # PipelineOperator 与执行结果协议
  executor.py             # 统一生命周期、幂等与元数据事务
  io/
    base.py               # Reader / Writer 协议
    raw.py                # JSON、压缩包、领域原始格式 Reader
    lance.py              # Lance Reader / Writer
  validate/
    file.py               # 文件有效性校验
    data.py               # 数据有效性校验
  standardize/
    clean_and_format.py   # Clean + Format -> Lance
```

# 7. Text 数据具体算法实现（参考实现）

当前仅实现 Text / WikiText 2，代码位于 `pipeline/examples/data_processing/wikitext/`。处理链路如下。

## 7.1 处理流程

| 步骤 | 输入 → 输出 | 核心操作 | 目的 |
|-|-|-|-|
| Step 01 解析 | JSONL bytes → Python record | 严格 UTF-8 解码；逐行 `json.loads` | 避免非法字节被静默替换；保留原始行号 |
| Step 02 校验 | record → quality result | 检查对象、字段、类型、空文本和控制字符 | 定位不可训练数据；不修改原文 |
| Step 03 标准化 | valid record → Arrow RecordBatch | NFC、去首尾空白、替换 WikiText 占位符、补充来源字段 | 统一文本表示和 Schema |
| Step 04 写入 | RecordBatch iterator → Lance | 每批 1,024 条流式写入；默认 overwrite | 控制内存；生成统一训练数据格式 |
| Step 05 回读 | Lance → verification result | 检查 Schema、行数和样本 | 确认产物真实可读、无 Schema 漂移 |

## 7.2 校验规则

规则按表中顺序短路执行，一条记录只返回最基础的问题，并保留 `source_split + source_line` 用于回溯。

| 规则 | 执行方式 | 为什么 | 错误码 |
|-|-|-|-|
| UTF-8 | `raw_line.decode("utf-8")` | Arrow/Lance string 和 Tokenizer 需要稳定 Unicode；严格解码可阻止非法字节被替换成 U+FFFD | INVALID_UTF8 |
| JSON | 非空行执行 `json.loads` | JSONL 一行一条，逐行解析可隔离坏记录并保留位置 | BLANK_JSONL_LINE / INVALID_JSON |
| 对象与字段 | 必须是 dict，且包含字符串类型的 `text` | 确保记录可映射到训练 Schema | NOT_AN_OBJECT / MISSING_TEXT / TEXT_NOT_STRING |
| 空文本 | `not text.strip()` | 本样例按“一行一个可训练文本”建模；空行不进入训练表 | EMPTY_TEXT |
| 控制字符 | `unicodedata.category(c) == "Cc"`，允许换行、回车、制表符 | 不可见 C0/C1 字符可能干扰显示、分词和下游协议 | CONTROL_CHARACTER |

说明：UTF-8 是当前数据源的编码契约；若来源明确为 GB18030 等编码，应先由 SourceAdapter 正确解码。空文本过滤也是 WikiText 样例策略；需要段落边界时应转成显式字段。

## 7.3 标准化规则与输出 Schema

| 操作 | 算法 | 为什么 |
|-|-|-|
| 过滤 | 仅处理 Step 02 校验通过的记录 | 避免清洗逻辑掩盖解析或字段错误 |
| Unicode 统一 | `unicodedata.normalize("NFC", text)` | 合并规范等价表示，稳定比较、去重和 Tokenizer 输入 |
| 外围空白 | `text.strip()` | 去掉记录边界噪声；保留正文内部空格 |
| WikiText 占位符 | `" @-@ " → "-"`  <br/>`" @,@ " → ", "`  <br/>`" @.@ " → ". "` | 这些是上游分词预处理产物，不是自然文本；保留会让 Tokenizer 学到虚假的 @ 模式。只匹配带空格的完整形式，避免误改邮箱和代码 |
| 批处理 | 每 1,024 条构造一个 `pyarrow.RecordBatch` | 在写盘前固定类型和 nullability，并限制内存占用 |

| 输出字段 | 类型 | 来源 |
|-|-|-|
| text | string, not null | 标准化文本 |
| source_split | string, not null | train / validation / test |
| source_line | int64, not null | 原始 JSONL 行号 |
| is_heading | bool, not null | WikiText 首尾等号标题判断 |
| character_count | int32, not null | 标准化后的字符数 |

## 7.4 结果、运行方式与边界

| 指标 | 结果 |
|-|-|
| 原始记录 | 44,836 |
| 有效 / 写入 Lance | 29,118 |
| 空文本 | 15,717 |
| 控制字符 | 1（`train.jsonl:27849`，U+0093/U+0094） |
| Split | train 23,766；validation 2,461；test 2,891 |
| 标题 / 目录大小 | 7,537 / 约 7.5 MiB |

```bash
uv run python -m pipeline.examples.data_processing.wikitext.step_01_inspect_raw
uv run python -m pipeline.examples.data_processing.wikitext.step_02_validate
uv run python -m pipeline.examples.data_processing.wikitext.step_03_clean_and_standardize
uv run python -m pipeline.examples.data_processing.wikitext.step_04_write_lance
uv run python -m pipeline.examples.data_processing.wikitext.step_05_read_lance
```

**核心依赖：**`pathlib/json` 负责读取与解析，`unicodedata/Counter` 负责 Unicode 与质量统计，`pyarrow` 负责 Schema 和 RecordBatch，`pylance`（导入名 `lance`）负责写入与回读。

**覆盖策略：**示例目录默认 overwrite，传 `--no-overwrite` 可保留已有结果；生产 DatasetVersion 应写入新的不可变 URI。

**尚未实现：**语言识别、近似去重、跨 split 泄漏、文档级拼接、Tokenizer 统计和 PII 检测。

# 8. Common Crawl WET 具体校验方法（参考实现）

实现位于 `pipeline/examples/data_processing/common_crawl/`，输入为 `model_data/text/common_crawl/*.warc.wet.gz`。当前只做文件格式校验和数据有效性校验，不做清洗、格式转换或 Lance 写入，原始文件保持只读。

## 8.1 数据结构与处理流程

`.warc.wet.gz` 有两层容器：外层 gzip 负责压缩，解压后的内层 WARC 由多条 record 组成。`warcinfo` 保存抓取元信息；`conversion` 才是从网页提取的纯文本正文。

**结论：**它在格式上是 **WARC**，在内容上是 **WET**，在物理存储上使用 **gzip** 压缩。WET 不是另一种独立容器，而是 Common Crawl 对“主要保存网页提取纯文本的 WARC 文件”的命名。

| 文件名部分 | 表示什么 | 处理方式 |
|-|-|-|
| `.warc` | 容器格式：文件由连续的 WARC record 组成，每条包含 Header、空行和指定长度的 Body | 按 WARC 语法和 `Content-Length` 解析记录边界 |
| `.wet` | 内容类别：WARC 中的 `conversion` record 主要保存网页提取后的 `text/plain` | 跳过 `warcinfo`，校验 `conversion` 正文 |
| `.gz` | 压缩方式：整个 WARC/WET 字节流经过 gzip 压缩 | 先通过 gzip 流式解压，再把解压字节交给 WARC 解析逻辑 |

因此，问“使用什么解析器”时答案是 **WARC 解析器**；问“里面是什么数据”时答案是 **WET 网页纯文本**。完整读取顺序为：`gzip stream → WARC record → WET conversion text`。

| 步骤 | 输入 → 输出 | 执行方式 | 目的 |
|-|-|-|-|
| Step 01 文件格式 | WET gzip → file format result | 逐文件读取到 EOF；解析每条 WARC Header 和 body 边界 | 证明压缩包与 WARC 容器完整、可定位 |
| Step 02 数据校验 | WARC record → quality result | 跳过非 conversion；对每条正文按固定顺序短路校验 | 判断正文能否安全进入后续清洗 |

**为什么不提前解压。**`gzip.open(path, "rb")` 可以边解压边读取，文件不会整体加载到内存，也不会额外生成大型 `.warc.wet` 文件；读取到 EOF 同时会触发 gzip CRC 与截断校验。

## 8.2 Step 01：文件格式校验

| 校验 | 具体方法 | 为什么 | 错误码 |
|-|-|-|-|
| 文件约定 | 后缀必须为 `.warc.wet.gz`，文件非空 | 尽早发现错误输入和空下载 | INVALID_FILE_SUFFIX / EMPTY_FILE |
| gzip 身份 | 前两个字节必须是 `1f 8b` | 扩展名不能证明真实格式，magic bytes 可识别伪 gzip | INVALID_GZIP_MAGIC |
| gzip 完整性 | 使用 `gzip.open` 完整读取到 EOF | 只有完整读取才能发现 CRC 不匹配和压缩流截断 | GZIP_CORRUPT |
| WARC 版本 | 首行只接受 `WARC/1.0` 或 `WARC/1.1` | 确认后续字节采用已支持的 WARC 语法 | INVALID_WARC_VERSION |
| Header 边界 | 逐行解析 `Name: Value`，以空行结束 Header | 错误边界会让后续 record 全部错位 | INVALID_WARC_HEADER / TRUNCATED_WARC_HEADERS |
| Body 边界 | 解析非负整数 `Content-Length`，并精确读取对应字节数 | 防止正文截断或把下一条 Header 吃进当前正文 | INVALID_CONTENT_LENGTH / TRUNCATED_WARC_BODY |
| Record 类型 | 每条记录必须有 `WARC-Type`；全文件至少有一条完整 record | 用于区分元信息和候选正文 | MISSING_WARC_TYPE / NO_WARC_RECORDS |
| 文件审计 | 流式计算 SHA-256、压缩大小、record 数及类型分布 | 支持下载校验、重跑比对和问题追溯 | 统计项，不修改文件 |

## 8.3 Step 02：数据有效性校验

每条 record 按顺序短路处理：解析错误直接拒绝；`warcinfo` 等非 `conversion` 记录只计数并跳过；`conversion` 依次执行下表规则。

| 校验 | 具体方法 | 为什么 | 错误码 |
|-|-|-|-|
| 来源 URL | `WARC-Target-URI` 必须是绝对 HTTP(S) URL | 保留网页来源，并拒绝无法解释的 URI | MISSING_TARGET_URI / INVALID_TARGET_URI |
| 记录身份 | `WARC-Record-ID` 必须存在 | 提供 record 级稳定追溯键 | MISSING_RECORD_ID |
| 抓取时间 | `WARC-Date` 必须是带时区的 ISO-8601 时间 | 避免时间语义不明确，支持按 crawl 时间审计 | MISSING_WARC_DATE / INVALID_WARC_DATE |
| 正文类型 | `Content-Type` 必须为 `text/plain` | WET conversion 应是提取后的纯文本，二进制内容不能进入文本流程 | INVALID_CONTENT_TYPE |
| UTF-8 | `body.decode("utf-8")` 严格解码 | 阻止非法字节被静默替换为 U+FFFD，保证后续 Unicode 处理稳定 | INVALID_UTF8 |
| 空正文 | `not text.strip()` | 没有可供训练的正文内容 | EMPTY_TEXT |
| 控制字符 | 拒绝 Unicode Category `Cc`，保留换行、回车和制表符 | 不可见 C0/C1 字符可能干扰显示、分词和下游协议 | CONTROL_CHARACTER |

计数关系固定为：`total_records = valid_records + rejected_records + skipped_records`。问题详情按错误码采样，但所有错误数量都会完整累计。

## 8.4 参考结果与运行方式

| 指标 | 当前本地文件结果 |
|-|-|
| 压缩文件 | 1 个，共 65,515,836 bytes |
| 文件格式 | gzip、CRC、WARC 结构全部通过 |
| WARC records | 21,166 |
| Record 类型 | conversion 21,165；warcinfo 1 |
| 有效 / 拒绝 / 跳过 | 21,135 / 30 / 1 |
| 拒绝原因 | 30 条均为 CONTROL_CHARACTER；首个样例位于 record 315，包含 U+0097 |

```bash
uv run python -m pipeline.examples.data_processing.common_crawl.step_01_validate_file_format
uv run python -m pipeline.examples.data_processing.common_crawl.step_02_validate_data
```

**核心包：**`gzip` 负责流式解压与 CRC，`hashlib.sha256` 负责摘要，`urllib.parse.urlsplit` 校验 URL，`datetime` 校验抓取时间，`unicodedata` 判断控制字符；当前均为 Python 标准库。

**当前边界：**尚未实现语言识别、长度阈值、广告/成人/垃圾内容识别、PII、精确/近似去重、文本清洗和 Lance 写入。这些属于后续质量过滤与标准化，不能与“文件和记录是否有效”混为一层。

# 9. Image：COCO 2017 具体校验方法（参考实现）

Image 校验分为**文件有效性**和**标注有效性**。前者回答图片能否可靠读取，后者回答图片、类别和任务标注能否正确关联；模糊度、美学分、NSFW、图文相似度和近重复属于后续可配置质量筛选。

## 9.1 处理流程

| 阶段 | 输入 | 处理 | 产物 |
|-|-|-|-|
| Step 01 文件级 | val2017.zip、annotations_trainval2017.zip | ZIP 安全与 CRC、SHA-256、JSON 解析、逐图 verify + 完整像素解码 | 只读校验结果 |
| Step 02 数据级 | 图片成员、instances/captions/keypoints JSON | image/category/annotation 引用、尺寸和几何一致性 | 只读校验结果 |

## 9.2 Step 01：文件级校验

| 对象 | 常规校验 | 原因 |
|-|-|-|
| ZIP 容器 | magic bytes、路径穿越、符号链接、加密成员、重复成员、异常压缩比、CRC | 防止伪格式、损坏和不安全解包 |
| 图片编码 | 后缀与 JPEG 实际格式一致；Pillow verify() | 检查编码结构，而不是只信后缀 |
| 完整解码 | 重新打开并 load() 每张图片 | verify() 不读取全部像素，完整解码可发现截断和像素流损坏 |
| 图片属性 | 宽高为正、色彩模式、EXIF Orientation 合法 | 保证下游 decoder 能得到可解释的像素矩阵 |
| 标注文件 | UTF-8、JSON 语法 | 保证标注容器可解析 |

## 9.3 Step 02：数据有效性校验

| 对象 | 校验约定 |
|-|-|
| image | id/文件名唯一、图片存在、JSON 宽高等于实际解码宽高、无孤儿图片 |
| category | id 唯一、名称存在、annotation 引用有效 |
| bbox / area | 有限数值、面积非负、框宽高为正且不越界 |
| segmentation | polygon 坐标成对且至少三点；RLE size 等于 [height, width] |
| keypoints | (x,y,v) 三元组、可见性取值、坐标边界、num_keypoints 一致 |
| caption | 非空字符串、无异常控制字符 |
| 多任务一致性 | instances、captions、person_keypoints 的 image 元数据一致 |

## 9.4 参考结果与运行方式

实际数据全量结果：2/2 个 ZIP 有效；5,000/5,000 张 JPEG 完整解码成功；72,799/72,799 条标注有效，其中 instances 36,781、captions 25,014、keypoints 11,004；80 个类别；没有发现错误。

```bash
uv run python -m pipeline.examples.data_processing.coco2017.step_01_validate_file_format
uv run python -m pipeline.examples.data_processing.coco2017.step_02_validate_data
```

实现和逐步说明位于 pipeline/examples/data_processing/coco2017。

# 10. Video：UCF101 具体校验方法（参考实现）

Video 采用三层证据：容器可解包、ffprobe 能解析媒体流、ffmpeg 能逐帧完整解码。数据级再检查类别、官方三折划分和训练/测试泄漏。可解码是硬有效性；分辨率、时长、运动量和镜头切换阈值属于任务相关质量策略。

## 10.1 处理流程

| 阶段 | 输入 | 处理 | 成本 |
|-|-|-|-|
| Step 01 容器 | UCF101.rar、split ZIP | magic、成员路径、CRC、SHA-256、完整解包 | 完整读取归档 |
| Step 01 probe | 13,320 个 AVI | ffprobe 容器、视频流、codec、宽高、时长、帧率 | 较低 |
| Step 01 decode | 13,320 个 AVI | ffmpeg 将全部视频帧解码到 null sink | 最高 |
| Step 02 数据级 | classInd、三组 train/test list、RAR 成员 | 标签、引用、覆盖、group 和内容泄漏 | 内容 SHA-256 需全量读取 |

## 10.2 Step 01：文件级校验

| 校验 | 约定 |
|-|-|
| 归档 | RAR4/RAR5 和 ZIP magic、路径安全、重复成员、ZIP CRC、完整解包、文件 SHA-256 |
| 媒体流 | 容器为 AVI、至少一个视频流、codec 可识别、宽高/时长/平均帧率为正 |
| 完整解码 | 默认逐帧 decode；--probe-only 只用于开发期快速预检，不能替代发布前全量校验 |

## 10.3 Step 02：数据有效性与泄漏校验

| 对象 | 校验约定 |
|-|-|
| 类别 | classInd.txt 为 1..101，ID/名称唯一；目录类别为真值 |
| 三组 split | 训练标签正确、引用存在、train 与 test 无同路径重叠、每折覆盖全部视频 |
| group 泄漏 | 同一 Class/gXX 不得跨一折的 train/test；不能对视频随机切分 |
| 内容泄漏 | 计算视频 SHA-256，识别文件名不同但字节相同的跨集合副本 |

类别不能从文件名前缀严格推导：官方数据存在目录 HandstandPushups 与文件名前缀 HandStandPushups 的大小写差异，因此使用目录和 classInd.txt 定类，文件名仅解析 gXX。

## 10.4 参考结果与运行方式

实际数据结果：101 类、13,320 条视频、3 个官方 split、39,960 条 split 记录全部通过引用、覆盖和 group 隔离；13,320/13,320 个 AVI 的 ffprobe 全量通过，均为 MPEG-4，宽 320–400、高 226–240，时长约 1.07–71.04 秒。内容哈希发现 9 次跨 split 命中（同一重复关系可能出现在多折），应作为质量结果保留并由训练策略决定排除方式。

完整逐帧解码结果：13,320/13,320 条视频成功，没有发现损坏帧或媒体错误。

```bash
# 默认执行完整逐帧解码
uv run python -m pipeline.examples.data_processing.ucf101.step_01_validate_file_format

# 开发期快速预检
uv run python -m pipeline.examples.data_processing.ucf101.step_01_validate_file_format --probe-only

uv run python -m pipeline.examples.data_processing.ucf101.step_02_validate_data
```

实现和逐步说明位于 pipeline/examples/data_processing/ucf101。UCF101 官方说明同一 group 具有相似背景和视角，应使用官方三组 split：[UCF101 官方数据页](https://www.crcv.ucf.edu/research/data-sets/ucf101/)。

# 11. Robot：Minari PointMaze 具体校验方法（参考实现）

Robot 数据不能只按普通表格逐行检查。Minari 中的基本样本是一个 episode，训练语义是一条按时间排列的 transition 序列。当前实现直接读取 D4RL PointMaze UMAZE 的 metadata.json 和 main_data.hdf5，只产生 quality result，不修改原始文件，也不创建新的 DatasetVersion。

## 11.1 数据结构与处理流程

| 对象 | 作用 | 核心内容 |
|-|-|-|
| metadata.json | 数据集级描述 | dataset id、Minari 版本、episode/step 总数、Gymnasium observation/action space |
| main_data.hdf5 根属性 | 可执行契约 | 总量、space schema、版本与生成信息 |
| episode_N | 一条完整轨迹 | observations、actions、rewards、terminations、truncations、infos |
| transition t | 一次环境转移 | observation[t] + action[t] → reward[t] + observation[t+1] |

因此长度关系不是所有数组都相等：action、reward、termination 和 truncation 是 T；observation 与 info 是 T + 1。最后多出的状态是执行最后一个 action 后得到的 next observation。处理分为两个显式阶段：Step 01 验证物理文件，Step 02 按 episode 验证训练语义。该约定与 [Minari Dataset Standards](https://minari.farama.org/v0.4.3/content/dataset_standards/) 一致。

## 11.2 Step 01：文件级校验

| 层次 | 校验内容 | 目的 |
|-|-|-|
| 文件身份 | 路径、普通文件、大小、SHA-256 | 固定本次扫描输入，支持传输和入湖后的字节级复核 |
| 实际格式 | HDF5 magic bytes；metadata UTF-8/JSON | 不依赖文件名后缀判断真实格式 |
| HDF5 完整性 | 遍历并读取每个 dataset；禁止 soft/external link | 发现截断、损坏和隐式外部依赖 |
| 物理画像 | dataset 数、shape、dtype、chunk、compression、Fletcher32 | 了解真实存储布局；未启用 checksum 只记录，不直接判错 |
| 元数据对账 | JSON 与 HDF5 的总量、space、版本、dataset id | 防止文件可读但描述属于另一份数据 |

SHA-256 应保存到 quality result。它表示整个原始文件的内容身份，不是样本质量分；以后重新下载、搬运或入湖时重新计算，哈希一致才说明字节内容未变化。

## 11.3 Step 02：数据有效性与任务语义校验

**Minari 通用硬校验。**检查 episode 命名/id 唯一、必需字段、非空轨迹、root/episode 总量、T 与 T + 1 时间轴、有限数值、Gymnasium Dict/Box key/shape/dtype/bounds，以及终止边界。非末步不能出现 boundary；末步 terminated/truncated 恰好一个为真。终止与时间截断必须分开，避免训练时错误计算 bootstrap，具体语义参考 [Gymnasium termination/truncation 说明](https://gymnasium.farama.org/v0.26.3/tutorials/handling_time_limits/)。

**PointMaze 任务硬校验。**检查 achieved_goal 等于 observation 的前两维、desired_goal 等于 infos/goal、稀疏 reward 只能是 0/1，并按 reward[t] 等于 infos/success[t+1] 对齐。这里不能使用 success[t]，因为 reward 描述 action[t] 执行后到达的 next state。

**画像与 Warning。**episode 长度、return、成功率、action 范围属于分布画像；完全重复轨迹记为 Warning。reward min/max/mean/std/sum 是可重算的便捷缓存属性，不是 transition 必需字段：存在时校验一致性，全部缺失时只统计覆盖率，不把有效 episode 判坏。

## 11.4 参考结果与运行方式

| 指标 | 真实结果 |
|-|-|
| 物理文件 | 2 个文件，556,232,043 bytes，均通过完整读取与元数据对账 |
| HDF5 对象 | 145,310 个 dataset，13,210 个 episode group |
| 轨迹总量 | 13,210 / 13,210 episode 有效；1,000,000 transitions |
| episode 长度 | 最小 1，最大 190，平均 75.7002 |
| 成功分布 | 13,205 个成功 episode，成功率 99.9621%；5 个未成功不是格式错误 |
| action 范围 | 两个维度实测最小均为 -1.0、最大均为 1.0，与声明边界一致 |
| 重复与问题 | 重复 episode 0；ERROR 0；WARNING 0 |
| reward 缓存统计 | 2,655 个 episode 带完整缓存统计，其余未带但轨迹数据有效 |

```bash
uv run python -m pipeline.examples.data_processing.minari_pointmaze.step_01_validate_file_format
uv run python -m pipeline.examples.data_processing.minari_pointmaze.step_02_validate_data
```

代码位于 pipeline/examples/data_processing/minari_pointmaze/。实现按 episode 流式读取，内存中只保留当前轨迹和数据集级统计；全量校验不等于把 1,000,000 transitions 一次性加载到内存。
