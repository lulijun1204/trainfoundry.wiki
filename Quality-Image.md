# 图像数据、标注与数据集质量

[← 返回 Wiki 首页](Home)

# 1. 目标与关键区分

Image 质量不是“越清晰、越漂亮越好”，而是图像及其标注能否为具体训练任务提供正确、有用、覆盖充分且风险可控的视觉信号。输入为去重后的 Image canonical_df；解码、EXIF orientation、尺寸和极端损坏通常已在校验与 quality_prefilter 完成，本阶段仍保留测量结果用于解释。

**不要把所有结果都叫作质量分。**技术异常不等于内容无用，规则命中不等于必须删除，CLIP 高分不等于 caption 每个细节都正确。先保留各维度的原始值和证据，再根据 task_type 组合 PASS、REVIEW 或 DROP。

# 2. 先按处理目的分类

| 类别 | 回答的问题 | 典型方法 | 典型输出 |
|-|-|-|-|
| **A. 基础有效性** | 图像能否被稳定读取和处理 | 解码、格式、尺寸、方向、通道检查 | valid、width、height、format |
| **B. 统计与技术质量** | 是否有明显视觉异常 | 亮度、对比度、熵、模糊、过曝和欠曝比例 | 原始数值、technical_visual_score |
| **C. 规则与检测** | 是否出现明确风险元素 | OCR、二维码、Logo、联系方式、水印检测 | 类型、位置、面积、置信度和证据 |
| **D. 图像语义质量** | 主体是否可见，内容是否适合任务 | 分类、检测、embedding、VLM rubric | subject_visibility、task_relevance |
| **E. 跨模态质量** | 图像与 caption 或 prompt 是否一致 | CLIP、VLM、OCR consistency | alignment、caption_correctness |
| **F. 标注正确性** | label、box、mask、keypoint 或 caption 是否正确 | 几何规则、模型复核、人工抽查 | 标注分、错误类型和定位证据 |
| **G. 风险与合规** | 是否包含安全、广告、水印、隐私或版权风险 | 多标签模型、检测器、策略规则 | 分类概率、位置、recommended action |
| **H. 数据集整体质量** | 组合后是否覆盖、平衡且无污染 | 切片统计、目标分布比较、近重复检测 | sample_ratio、P10/P50/P90、gap、action |
| **I. 决策与治理** | 结果如何被复现和安全使用 | 阈值校准、覆盖率、版本和 fingerprint | decision、reasons、evidence、versions |

# 3. 执行顺序与输入输出

1. 读取图像并应用 EXIF orientation，转换为稳定 RGB 视图。
2. 计算无模型技术统计和可解释的原始值。
3. 根据 task_type 选择适用的规则、语义、跨模态、标注和风险 scorer。
4. 保留多维分、证据、scorer 版本和适用指标；缺失适用指标会降低 metric_coverage。
5. 按类别、场景、来源、光照、视角、分辨率和风险切片生成 dataset 报告。

**最少输入。**`sample_id`、image/image_uri、`task_type`、source。图文任务增加 caption，检测任务增加 category/objects/boxes，分割任务增加 masks，关键点任务增加 keypoints，生成训练增加 prompt。

**单条输出。**保留扁平分数列用于 DataFrame 统计，同时输出 `technical_metrics`、`rule_findings`、`semantic_scores`、`cross_modal_scores`、`annotation_scores` 和 `risk_scores`。治理字段包括 `applicable_metrics`、`metric_coverage`、`overall_score`、decision、reasons、evidence、metric_catalog_version、threshold_version 和 scorer_versions。

# 4. 任务适用矩阵

| 指标族 | 分类 | 检测/分割 | 图文 | 生成训练 |
|-|-|-|-|-|
| 技术质量 | 条件适用 | 条件适用 | 条件适用 | 常用 |
| 主体可见性 | 常用 | 常用 | 常用 | 视目标而定 |
| 图文一致性 | 通常不需要 | 可选 | 必需 | 必需 |
| Label 正确性 | 必需 | 必需 | 可选 | 通常不需要 |
| Box/Mask/Keypoint | 不需要 | 按标注类型必需 | 不需要 | 不需要 |
| 美学分 | 通常不需要 | 通常不需要 | 视任务而定 | 视目标而定 |
| 广告、水印和安全 | 按策略 | 按策略 | 常用 | 常用 |

代码按 task_type 维护适用指标集合。检测样本不会因为没有 caption 或 mask 分而降低 coverage；缺少检测任务真正需要的 box 或 label scorer 才会进入 REVIEW。

# 5. 单条 Image 质量

## 5.1 B 类：统计与技术质量

| 指标 | 计算方式 | 能发现什么与边界 |
|-|-|-|
| brightness | 灰度像素均值，灰度可用 0.299R + 0.587G + 0.114B | 曝光水平；夜景低亮度可能是有效长尾 |
| contrast | 灰度像素标准差或局部对比度分位数 | 低对比异常；医学和文档图需独立阈值 |
| entropy | 按灰度直方图计算 -Σ p_i log2(p_i) | 信息变化；高熵也可能来自噪声 |
| blur_variance | 离散 Laplacian 响应的方差 | 模糊候选；少纹理干净图也可能低 |
| dark/bright_clipped_ratio | 像素接近 0 或 255 的比例 | 大面积欠曝或过曝，不代表语义无效 |
| technical_visual_score | 把 blur、contrast、entropy 和 exposure 映射到 0～1 后组合 | 仅为技术维度，不能替代语义或标注质量 |

## 5.2 C/G 类：规则、检测与风险

OCR、Logo、二维码、联系方式和水印检测应返回位置、面积、置信度和原始文本；规则用于高召回候选，不能单独判断自然场景招牌、新闻引用或版权策略。安全模型按 NSFW、暴力、自伤、仇恨符号等类别保留概率，不用一个安全均值抵消严重类别。规则和模型结果分别保留，最终生成 non_ad_score、no_watermark_score 和 content_safety_score 等可比较维度。

## 5.3 D 类：图像语义质量

| 指标 | 具体计算 | 决策含义 |
|-|-|-|
| subject_visibility_score | 主体面积、遮挡、截断和关键点可见率；无框时使用 VLM rubric | 任务要求完整主体时低分 REVIEW；遮挡训练可能需要低可见样本 |
| task_relevance_score | 图像 embedding 与目标类别/场景描述比较，或使用校准分类器 | 不匹配样本移出该任务，不必从资产库删除 |
| aesthetic_score | 在人类偏好数据上训练的 embedding 回归或排序模型 | 只用于确实追求审美的生成任务，不用于通用识别 |

## 5.4 E 类：跨模态质量

`alignment_score` 使用图像与 caption/prompt embedding 的相似度做大规模初筛，只能说明整体语义接近。`caption_correctness_score` 进一步检查对象、属性、数量、空间关系和 OCR 文本是否忠实。CLIP 低分或 CLIP/VLM 冲突样本进入 REVIEW，不能把 CLIP 高分当作细节完全正确。

## 5.5 F 类：标注质量

| 标注类型 | 单条检查 | Dataset 检查 |
|-|-|-|
| 分类 Label | 错标、标签缺失、多标签冲突、类别置信度 | 混淆矩阵、分类别错标率和标注员一致率 |
| 检测 Box | 漏框、多框、错类、过松/过紧、越界、IoU | 分类别漏标率、框面积和目标数量分布 |
| 分割 Mask | 边界、空洞、重叠、越界和覆盖率 | 分类别 mask 面积、边界误差和系统性漏标 |
| 关键点 | 缺失点、可见性状态、骨架几何异常 | 关键点缺失率、位置偏差和困难姿态覆盖 |
| Caption | 对象、属性、数量、关系、OCR 和幻觉 | 错误类型分布、语言分布和标注一致率 |

代码对应输出 label_correctness_score、box_quality_score、mask_quality_score、keypoint_quality_score 和 caption_correctness_score，并在 evidence 中保留具体 box、mask、字段或错误类型。

## 5.6 指标定义模板

新增指标必须写清：所属类别、适用任务、需要输入、具体计算、原始输出、归一化方式、阈值校准方法、能发现什么、不能判断什么、PASS/REVIEW/DROP 规则、证据字段以及 scorer/model/prompt 版本。只给模型名称或一个 0～1 分不算完整定义。

# 6. 单条决策与治理

overall_score 只用于排序和辅助观察，不能覆盖多维分。metric_coverage 的分母是该 task_type 的 applicable_metrics，而不是全量指标。scorer 缺失、模型超时或无法判断时保持 NaN 并进入 REVIEW，不得默认 PASS。只有任务已批准的高置信确定性规则才能写入 hard_drop_reasons；模型低分默认先 REVIEW。所有结果记录 metric_catalog_version、threshold_version、scorer_versions、预处理 fingerprint、reasons 和 evidence。

# 7. 模型评估、原理与服务

## 7.1 第五章中哪些质量评估需要模型

第五章定义的是质量问题，模型只是实现这些判断的一种方法。技术统计可以完全不用模型；涉及图像语义、图文关系、开放类别风险或复杂标注正确性时，通常需要模型。已有高质量标注时，部分语义和标注指标也能通过几何规则直接计算。

| 第五章指标 | 是否需要模型 | 建议 scorer 类型 | 说明 |
|-|-|-|-|
| 5.1 brightness、contrast、entropy、blur、clipped_ratio | 不需要 | 统计 | Pillow/numpy 即可计算；阈值仍需按任务和切片校准 |
| 5.2 二维码、联系方式、固定格式 | 部分不需要 | 规则 + OCR | 二维码和格式可用确定性检测；自然场景文字需要 OCR 模型 |
| 5.2 广告、水印和安全风险 | 通常需要 | 检测/分类模型 | 规则用于高召回，模型负责语境、位置和风险类别判断 |
| 5.3 subject_visibility_score | 视输入而定 | 几何规则或检测/VLM | 已有 box、mask、keypoint 时可直接计算；无标注时需要模型 |
| 5.3 task_relevance_score | 需要 | CLIP/分类模型 | 需要理解图像与目标类别、场景或任务描述的语义关系 |
| 5.3 aesthetic_score | 需要 | 偏好回归/排序模型 | 只能用于确实追求人类审美偏好的任务 |
| 5.4 alignment_score | 需要 | CLIP/双塔模型 | 判断图像与 caption 或 prompt 的整体语义相似度 |
| 5.4 caption_correctness_score | 需要 | VLM judge | 检查对象、属性、数量、空间关系、OCR 和幻觉 |
| 5.5 Label/Box/Mask/Keypoint | 规则与模型结合 | 几何规则 + 任务模型 | 越界、空 mask 等用规则；漏标、错类和语义错误需要模型或人工 |

## 7.2 需要哪些模型以及原理

| 模型类型 | 对应质量指标 | 基本原理 | 主要边界 |
|-|-|-|-|
| OCR | 广告、水印、Caption OCR 正确性 | 先检测文字区域，再识别字符序列；输出文本、位置和置信度 | 不能单独判断招牌、新闻引用是否属于广告 |
| 目标检测、分割和关键点模型 | 主体可见性、Box/Mask/Keypoint 标注质量 | 预测对象类别及空间位置，与已有标注比较漏标、错类、IoU、边界或关键点偏差 | 模型预测不是 ground truth，必须用人工校准集测量分类别误差 |
| 视觉分类模型 | 广告、安全、领域和类别风险 | 图像编码器提取特征，分类头输出各类别概率；多风险场景使用多标签分类 | 阈值必须按类别、来源和场景校准，不能只看总体 accuracy |
| CLIP/双塔模型 | alignment、task_relevance | 图像和文本编码器映射到同一向量空间，使用 cosine similarity 衡量整体语义接近程度 | 对计数、否定、空间关系和细粒度属性不够敏感 |
| 美学预测模型 | aesthetic_score | 在人工偏好数据上对图像 embedding 训练回归或排序头 | 分数反映训练人群和领域偏好，不代表事实质量 |
| VLM judge | caption correctness、复杂标注和边界语义复核 | 将图像、任务描述和固定 rubric 输入视觉语言模型，要求按固定 JSON schema 输出分数、错误类型和理由 | 理由不是事实保证；必须固定 prompt、模型和解码参数并做人工验收 |

推荐采用分层组合：统计和确定性规则先做低成本筛查；CLIP、分类器和检测器承担批量判断；VLM 只处理细粒度或冲突样本；最终困难样本进入人工 REVIEW。这样可以控制成本，也避免把单一模型输出当作最终事实。

## 7.3 模型怎么部署和提供服务

| 场景 | 部署方式 | 模型生命周期 | 适用条件 |
|-|-|-|-|
| 本地验证 | 单进程 Python | 进程启动时加载一次，循环复用 | 小样本调试、阈值验证和开发 |
| 离线批处理 | Ray Data GPU actor 或批量任务 | 每个 actor 常驻模型，按 batch 推理 | 大规模 Dataset 评估，优先选择 |
| 共享在线服务 | HTTP 服务、Ray Serve 或 Kubernetes | 服务实例常驻模型并独立扩缩容 | 多个调用方共享、需要在线 SLA 或独立发布时 |

服务输入至少包含图像和 task_type，并按任务提供 caption、task_description 或标注。输出应包含原始分、evidence、scorer_version、预处理版本和错误码。模型超时、OOM 或解析失败不得默认 PASS，应保持指标缺失并进入 REVIEW。模型 checkpoint、预处理、rubric/prompt 和阈值分别版本化；替换模型后必须重新跑校准集。

对于离线训练数据质量，默认优先使用 Ray Data actor，而不是先建设在线服务。只有存在多调用方、独立扩缩容或低延迟 SLA 时才使用 Ray Serve。HTTP demo 定义请求与响应协议；生产环境可以在不改变 scorer 接口的情况下替换为 Ray Serve 或其他平台。

## 7.4 TrainFoundry 模型评估与服务 Demo

**修改前的状态。**Image 示例只有 semantic_scorer、rule_scorer 和 annotation_scorer 回调，以及测试中的 lambda，没有真实 image 模型 adapter、校准集评估脚本或模型服务。

**当前实现。**`pipeline/examples/quality/image/models/clip_quality.py` 提供 Hugging Face CLIP adapter；`evaluation.py` 对人工校准集计算 coverage、MAE、precision、recall 和 F1；`service.py` 把常驻 scorer 暴露为 `GET /health` 和 `POST /v1/score`。测试使用 fake encoder，不下载大模型；实际运行时显式安装 transformers 和 torch，并指定模型 ID。

```bash
pip install transformers torch

uv run python -m pipeline.examples.quality.image.models.clip_quality \
  --model-id YOUR_CLIP_MODEL \
  --image ./sample.jpg \
  --caption "a red bus" \
  --task-description "street scene understanding"
```

```bash
uv run python -m pipeline.examples.quality.image.models.evaluation \
  --input ./image_quality_calibration.jsonl \
  --model-id YOUR_CLIP_MODEL \
  --label alignment_score=alignment_label \
  --label task_relevance_score=relevance_label
```

```bash
uv run python -m pipeline.examples.quality.image.models.service \
  --model-id YOUR_CLIP_MODEL \
  --device cuda --host 0.0.0.0 --port 8080
```

HTTP 请求使用 base64 图像和 metadata；metadata 中可以包含 caption 和 task_description。服务返回 scores、evidence 和 scorer_version，可以直接接入第五章的 semantic_scorer。完整参数、请求示例和生产部署建议见 image/README.md。

# 8. 生产运行检查项

- 模型进程只加载一次 checkpoint，批处理设置 batch size、并发、显存上限和超时。
- 监控吞吐、P50/P95 延迟、OOM、超时、解析失败、各指标 coverage 和 REVIEW 比例。
- 请求日志记录 input fingerprint、model/scorer/preprocess/prompt/threshold 版本，不记录不必要的原始敏感图像。
- 失败样本保持 NaN 并进入 REVIEW；重试只处理瞬时错误，不用默认高分兜底。
- 新模型先在固定人工校准集和来源外测试集对比，再灰度切换；保留旧 scorer 版本以便回滚。

# 9. Dataset 整体质量

默认按 category、scene、lighting、viewpoint、source、resolution_bucket、caption_language 和 risk_bucket 切片。每个切片输出 sample_count、sample_ratio、质量 P10/P50/P90、REVIEW/DROP 比例、目标范围、gap 和 action。进一步检查类别长尾、困难样本、场景共现偏差、地理/人群代表性、来源集中度、时间漂移以及 train/eval 近重复污染。

**目标分布。**每个任务维护版本化 target_distribution_df，至少包含 `slice_name`、`slice_value`、`target_min_ratio`、`target_max_ratio`、priority 和 source_basis。目标来自线上分布、产品需求、评测集或专家判断，不存在跨任务通用比例。

# 10. 与 TrainFoundry local demo 的对应关系

实现位于 `pipeline/examples/quality/image/local_quality.py`。`run` 接收 semantic_scorer、rule_scorer 和 annotation_scorer；callback 可以返回扁平分数字典，也可以返回包含 scores、evidence 和 scorer_version 的结构。`build_image_dataset_quality_report` 生成默认 image 切片报告。

```python
scored_df = run(
    canonical_df,
    semantic_scorer=clip_vlm_adapter,
    rule_scorer=ocr_safety_adapter,
    annotation_scorer=annotation_adapter,
)

report_df = build_image_dataset_quality_report(
    scored_df,
    target_distribution_df=targets,
    slice_columns=["category", "scene", "lighting", "source"],
)
```

# 11. 上线前验收

- 分别验证技术、规则、语义、跨模态、标注和每个安全类别，不只看 overall accuracy。
- 每个 task_type、类别、场景、来源和困难桶至少有人审校准集，报告 precision、recall 和阈值区间。
- 人工复核规则与模型冲突、CLIP 与 VLM 冲突、OCR 密集以及医学/艺术/新闻等边界样本。
- 抽查 DROP，确认不会系统性删除夜景、遮挡、低分辨率、少数人群或其他任务需要的长尾。
- 验证 scorer 缺失或超时时 metric_coverage 降低且进入 REVIEW。
- 记录模型、预处理、resize/crop、prompt、metric catalog 和阈值 fingerprint。
