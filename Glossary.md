# 技术术语表

[← 返回 Wiki 首页](Home)

## 数据对象

| 术语 | 含义 |
|-|-|
| Asset | 物理数据对象，如文件、归档成员、对象存储对象或外部 URL。 |
| Sample | 可被训练、评测或标注独立引用的语义记录。一个 Asset 可产生多个 Sample。 |
| Annotation | 附着于 Sample 或 Asset 的标签、边界框、描述、偏好或审核结论。 |
| Dataset | 数据集合的稳定逻辑身份。 |
| DatasetVersion | Dataset 的不可变快照，绑定 Manifest、Schema、处理版本与血缘。 |
| Manifest | 列出版本所含对象、分片、范围、校验和与统计信息的清单。 |
| Lineage | 数据源、处理运行、版本、训练和评测之间的可追溯关系。 |
| Quarantine | 保存结构无效、损坏或需人工复核样本的隔离区。 |
| Fingerprint | 由代码、配置、依赖、模型等生成的处理身份摘要。 |
| Content Digest | 根据内容计算的摘要，用来验证对象身份和不可变性。 |

## 校验、过滤与去重

| 术语 | 含义 |
|-|-|
| Validation | 验证格式、结构、取值、关系和任务语义是否满足合同。 |
| Normalization | 将等价输入转换为稳定规范表达，如 Unicode 规范化、方向校正。 |
| Exact Hash | 对规范化内容计算精确摘要，只召回内容完全相同的对象。 |
| MinHash | 近似估计集合 Jaccard 相似度的签名算法，常用于文本 Shingle。 |
| LSH | Locality-Sensitive Hashing；让相似对象高概率落入同一候选桶。 |
| SimHash | 将特征聚合为位向量，通过 Hamming 距离衡量文本近似程度。 |
| pHash | Perceptual Hash；根据图像低频视觉结构生成感知指纹。 |
| Hamming Distance | 两个位串对应位置不同的数量。 |
| DTW | Dynamic Time Warping；允许局部时间伸缩的序列对齐距离。 |
| Candidate Generation | 低成本召回可能相似的对象，避免全量两两比较。 |
| Verification | 对候选使用更准确、更昂贵的方法复核。 |
| Keeper | 重复簇中按质量、来源、许可等规则保留的代表样本。 |

## 质量与标注

| 术语 | 含义 |
|-|-|
| PPL | Perplexity，困惑度；语言模型对 Token 序列不确定性的指数化度量，需在相同模型与分词器下比较。 |
| Quality Score | 某一明确质量维度的测量值，不应与最终接收决策混为一谈。 |
| Reject Reason | 样本被拒绝的稳定原因码，应可审计并关联规则版本。 |
| Calibration | 使用代表性和边界样本选择阈值，并估计误杀与漏检。 |
| Confidence | 标注器或模型对结果可信程度的估计，不等同于真实正确率。 |
| Inter-Annotator Agreement | 多名标注者对相同样本的一致程度。 |
| Target Distribution | 数据集在类别、语言、来源、难度等维度希望达到的分布。 |

## 数据格式与媒体

| 术语 | 含义 |
|-|-|
| Arrow | 面向分析计算的跨语言列式内存格式。 |
| Parquet | 支持压缩、列裁剪和谓词下推的列式持久化格式。 |
| Lance | 面向多模态和向量数据的列式数据集格式。 |
| WARC/WET | Web 归档格式及其正文文本派生格式。 |
| HDF5 | 支持层级 Group、Dataset、Attribute、Chunk 的科学数据容器。 |
| Container | 视频文件的封装格式，容纳视频、音频、字幕等 Stream。 |
| Codec | 对音视频帧进行编码与解码的方法。 |
| EXIF Orientation | 图像元数据中描述显示旋转或翻转方式的字段。 |
| Episode | 机器人或强化学习中从初始状态到终止/截断的一段交互。 |
| Transition | 一步状态、动作、奖励、下一状态与结束信号。 |

## 训练与推理

| 术语 | 含义 |
|-|-|
| Tokenizer | 将文本转换为 Token ID，并定义词表和特殊符号。 |
| Processor | 对文本、图像、音频或视频执行模型相关预处理。 |
| Collator | 将多条样本组装为 Batch，并产生 Padding、Mask 等字段。 |
| Packing | 在固定长度序列中拼接多个短样本，以提高有效 Token 比例。 |
| Loss Mask | 指示哪些位置参与损失计算的掩码。 |
| DDP | Distributed Data Parallel；复制模型、切分 Batch 并同步梯度。 |
| FSDP | Fully Sharded Data Parallel；分片参数、梯度和优化器状态。 |
| Prefill | 推理时处理完整 Prompt 并建立 KV Cache 的阶段。 |
| Decode | 复用 KV Cache 逐 Token 生成的阶段。 |
| KV Cache | 保存历史 Token 在各层的 Key 与 Value，避免重复计算。 |
| Continuous Batching | 在生成过程中动态加入和移除请求的批处理方式。 |
| Paged Attention | 以分页方式管理 KV Cache，降低碎片并提高复用率。 |
| TTFT | Time to First Token；从请求进入到首个 Token 返回的时间。 |
| TPOT | Time per Output Token；连续输出 Token 之间的平均时间。 |
| Model Artifact | 可部署或评测的模型制品，包含权重及其配置和版本元数据。 |
| EvalRun | 某一模型制品在固定 Benchmark 与评测配置上的版本化运行。 |
