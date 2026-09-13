# 视频数据、标注与数据集质量

[← 返回 Wiki 首页](Home)

# 1. 目标与关键区分

Video 质量检测回答三个不同问题：单条视频是否可用、标注是否正确、整个数据集是否满足任务和分布要求。三者不能混成一个总分。技术清晰的视频可能语义不匹配；单条都合格的数据集也可能类别失衡；模型没有运行时更不能把缺失分数当作合格。

**modality** 是数据模态。本页只适用于 Video；进入流程前仍需按 modality 选择 Video 的质量规范、指标目录、阈值版本和 scorer 版本。

**任务适用性** 决定“哪些指标应该评”。动作识别、视频文本、音视频、时序定位和生成任务需要的质量维度不同。未适用的指标记为 N/A；应该评但没有结果的指标记为缺失，并降低 coverage。

# 2. 按评估方法分类

| 类别 | 回答的问题 | 典型方法 | 是否需要模型 |
|-|-|-|-|
| A 有效性 | 文件能否解码，帧和元数据是否存在 | 解码、schema、范围检查 | 否 |
| B 技术与时序统计 | 画面是否冻结、跳变、运动异常 | 帧差、冻结比例、突变比例、时序连续性 | 否 |
| C 规则与检测器 | 是否命中确定性风险或业务规则 | 黑帧、重复帧、时长/FPS 规则、关键词规则 | 通常否 |
| D 语义与事件质量 | 动作、事件和内容是否完整且合理 | 视频编码器、Video Transformer、VLM | 生产上通常需要 |
| E 跨模态质量 | 视频与标题、字幕、音频是否一致 | Video-Text、ASR、VAD、音视频对齐模型 | 需要 |
| F 标注质量 | 标签、时序片段和描述是否正确 | 规则、交叉标注、模型复核 | 混合；语义复核通常需要 |
| G 安全与合规 | 是否包含风险内容或广告 | 规则、分类器、VLM | 混合 |
| H 数据集质量 | 覆盖、分布和长尾是否符合目标 | 聚合统计与 target distribution | 否，但依赖上游分数 |
| I 治理 | 结果能否复现和审计 | 版本、证据、原因、数据血缘 | 否 |

# 3. 完整执行步骤与输入输出

1. 验证 canonical Video schema，保留 video_id、路径或帧、音频、caption、labels、segments、source 等字段。
2. 确定 task_type，并从任务矩阵得到 applicable_metrics。
3. 执行无模型统计和规则检测。
4. 按需调用语义、跨模态、标注和安全 scorer；模型失败时保留缺失，不补假分。
5. 输出 sample_quality_df，包括原始指标、分组结果、overall_quality_score、decision、reasons、evidence 和版本。
6. 按 slice 聚合为 dataset_quality_report，并与版本化 target_distribution_df 比较。

建议输入至少包含 `video_id`、`frames` 或视频路径、`task_type`。模型相关字段按任务补充，例如 caption、label、audio、segments。语义模型接收按时间顺序排列的 RGB 帧；灰度帧只用于帧差等规则统计，不能传给依赖颜色语义的模型。

# 4. 任务适用矩阵

| task_type | 重点质量维度 |
|-|-|
| action_recognition | 技术质量、时序连续性、事件完整性、标签一致性、安全 |
| video_text | 技术质量、事件完整性、caption/label 对齐、caption 正确性、安全与非广告 |
| audio_visual | 技术质量、事件完整性、音视频对齐、字幕/语音覆盖、安全 |
| temporal_localization | 时序连续性、事件完整性、segment boundary、标签一致性 |
| generation | 技术质量、时序连续性、文本对齐、事件完整性、安全与非广告 |
| generic | 采用保守的通用集合；生产任务应尽量使用明确 task_type |

矩阵必须版本化。overall score 只聚合当前任务适用且已有结果的指标；coverage 等于已有结果的适用指标数除以全部适用指标数。coverage 不足时应 REVIEW，而不是因为少数高分而 PASS。

# 5. 单条 Video 质量

## 5.1 技术与时序统计

**frame_delta** 是相邻帧平均绝对差，用于衡量变化强度。**frozen_frame_ratio** 是低于冻结阈值的相邻帧比例。**abrupt_transition_ratio** 是高于突变阈值的比例。**temporal_coherence_score** 根据相邻帧变化的稳定性映射到 0 到 1。它们不理解视频内容，但便宜、稳定，适合全量运行。

同时记录 duration、FPS、分辨率、帧数、音频存在性和解码错误。阈值应按来源、编码方式和任务校准，不能把短视频、镜头切换或静态教学视频一概判坏。

## 5.2 规则与风险检测

规则适合检查黑帧、空音频、非法时长、异常 FPS、重复帧、元数据冲突和确定性风险词。规则命中应输出 rule_id、证据位置、阈值版本和原因。规则无法可靠判断复杂动作是否完成，也无法判断字幕是否准确。

## 5.3 语义与事件质量

**event_completeness_score** 判断关键事件是否从开始到结束被完整记录。local demo 在没有模型时提供轻量 proxy；生产上应使用视频编码器、时序分类器或 VLM，并用人工标注集校准。**label_alignment_score** 判断视频内容是否支持动作或类别标签。

这里需要模型，因为相似帧差只能说明像素变化，不能理解“拿起杯子是否完成”或“人物是否真的在跑步”。模型输出仍是证据之一，不应替代任务定义和人工复核。

## 5.4 跨模态质量

**caption_alignment_score** 比较视频语义与 caption；**av_alignment_score** 检查声音事件、说话时段和画面事件是否同步。ASR 可产生 transcript，VAD 可给出 speech coverage，Video-Text 或 Audio-Visual 模型再做语义和时间对齐。

## 5.5 标注质量

标签标注检查类别是否被视频支持；时序标注检查 segment 的起止点、覆盖范围和边界稳定性；caption/transcript 检查事实、主体、动作和时间关系；音频标注检查说话人或声音事件是否对齐。结构和范围可用规则，语义正确性通常需要模型或人工复核。

对应输出包括 `segment_boundary_score` 和 `caption_correctness_score`。标注分数必须与内容分数分组保存，避免把“视频很好但标签错了”压成无法解释的平均数。

## 5.6 安全与合规

`safety_score` 表示内容安全，`non_ad_score` 表示非广告倾向。高召回模型可用于筛查，确定性规则可直接拦截明确违规，边界样本进入 REVIEW。保存命中标签、时间位置、模型版本和证据摘要。

## 5.7 统一指标模板

| 字段 | 说明 |
|-|-|
| metric_name / group | 稳定名称与所属分组 |
| applicable_tasks | 适用任务集合 |
| method | 统计、规则、模型或人工 |
| score / threshold | 原始值、归一化值与决策阈值 |
| scorer_version | 规则、模型或 prompt 的固定版本 |
| evidence / reason | 可定位、可复核的证据与原因 |
| missing_policy | 缺失时 REVIEW、阻断或降级策略 |

# 6. 决策与治理

输出按 `technical_metrics`、`temporal_metrics`、`semantic_scores`、`cross_modal_scores`、`annotation_scores` 和 `risk_scores` 分组。最终 decision 为 PASS、REVIEW 或 REJECT；reasons 说明低分和缺失项；evidence 保存模型或规则依据。

每次运行记录 metric_catalog_version、threshold_version、scorer_version、输入 fingerprint 和代码版本。模型升级时先在固定评测集上对比，再生成新版本，不要覆盖旧结果。

# 7. 模型评估、原理与服务

## 7.1 第五章中哪些方法需要模型

5.1 的基础统计和 5.2 的确定性规则不需要模型。5.3 的事件完整性与语义标签一致性通常需要模型；5.4 的视频文本和音视频对齐需要模型；5.5 的结构校验不需要模型，但语义正确性需要模型或人工；5.6 可组合规则与安全分类器。

## 7.2 需要哪些模型，以及原理

| 模型 | 原理 | 用于什么 |
|-|-|-|
| Frame-pooled CLIP | 逐帧编码 RGB 图像，按时间平均向量，再与文本向量算余弦相似度 | 低成本 caption/label 对齐 baseline |
| 3D CNN / Video Transformer | 联合建模空间与时间，学习动作和事件变化 | 动作识别、事件完整性、时序质量 |
| Video-Text 双塔或 VLM | 把视频与文本映射到同一语义空间，或由多模态模型按 rubric 判断 | caption、label、事实一致性 |
| ASR + VAD | 识别语音文本并定位有声时段 | transcript、speech coverage、字幕检查 |
| Audio-Visual 对齐模型 | 比较音频事件与视觉事件的语义和时间位置 | av_alignment_score |
| 安全分类器 | 输出风险类别概率，可融合帧、音频和文本 | safety_score、non_ad_score |

## 7.3 怎么部署和提供服务

小规模离线验证可在进程内加载模型。批量数据处理建议使用 Ray Data actor：每个 worker 只加载一次模型，批量解码和推理，并把 checkpoint revision 写入结果。在线或多业务共享时使用 HTTP/gRPC 或 Ray Serve，提供健康检查、批处理、超时、限流和版本路由。

服务输入应是受控的帧、对象存储引用或已验证视频，不直接信任任意本地路径。失败返回可识别错误，并在质量流程中转为缺失与 REVIEW。生产服务还需要监控延迟、错误率、score drift 和 coverage。

## 7.4 TrainFoundry 中已有的 demo

现在已有真实代码，不只是接口占位：

- `video/models/frame_text.py`：FramePooledCLIPScorer。
- `video/models/evaluation.py`：在人工标注 JSONL 上计算 coverage、MAE、precision、recall 和 F1。
- `video/models/service.py`：GET /health 与 POST /v1/score 的最小 HTTP 服务。
- `video/local_quality.py`：模型回调、任务矩阵、分组结果和 dataset report。

```bash
uv run python -m pipeline.examples.quality.video.models.frame_text --model-id YOUR_CLIP_MODEL --frames-json frames.json --caption "a person opens a door"
uv run python -m pipeline.examples.quality.video.models.evaluation --input calibration.jsonl --model-id YOUR_CLIP_MODEL --label caption_alignment_score
uv run python -m pipeline.examples.quality.video.models.service --model-id YOUR_CLIP_MODEL --host 127.0.0.1 --port 8081
uv run python pipeline/examples/quality/video/local_quality.py
```

# 8. 生产落地检查

- [ ] 为每个 task_type 确认 applicable_metrics 和权重

- [ ] 按来源与任务准备人工校准集，并包含失败样本

- [ ] 固定模型 checkpoint、预处理、prompt 和阈值版本

- [ ] 验证 RGB、帧顺序、采样率、音视频时间戳一致

- [ ] 配置超时、重试、缓存、降级与 REVIEW 策略

- [ ] 监控 coverage、延迟、错误率、分数漂移与 slice gap

# 9. 数据集整体质量与目标分布

`target_distribution_df` 是每个任务版本化维护的目标分布表，定义 slice_name、slice_value、target_min_ratio、target_max_ratio、priority 和 source_basis。目标来自线上分布、产品需求、评测集和专家判断，不存在跨任务通用比例。

推荐切片包括 category、action、scene、source、duration_bucket、fps_bucket、motion_bucket、caption_language 和 risk_bucket。报告至少输出 actual_ratio、target gap、样本数、质量 P10/P50/P90、coverage、低质量率和 decision。priority 控制缺口修复顺序，source_basis 解释目标依据。

# 10. 代码对应关系

| 文档概念 | 代码位置 |
|-|-|
| 单条统计、规则和任务聚合 | pipeline/examples/quality/video/local_quality.py |
| 任务矩阵与默认 slices | TASK_SCORE_COLUMNS、DEFAULT_VIDEO_SLICE_COLUMNS |
| 数据集报告 | build_video_dataset_quality_report |
| CLIP 模型适配器 | video/models/frame_text.py |
| 离线评估 | video/models/evaluation.py |
| HTTP 服务 | video/models/service.py |
| 使用说明 | video/README.md |

# 11. 验收标准

- 同一输入、同一版本可复现相同结果。
- 每条样本能看到适用指标、缺失指标、分组结果、证据和原因。
- 模型未运行时不产生虚假高分，coverage 能触发 REVIEW。
- 不同 task_type 使用不同指标集合。
- 数据集报告能发现目标分布缺口和低质量 slice。
- 模型 demo、评估脚本和 HTTP 服务可以独立运行并有测试覆盖。
