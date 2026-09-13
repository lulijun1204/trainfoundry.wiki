# 多模态过滤与去重总览

[← 返回 Wiki 首页](Home)

Text、Image、Video 和 Robot 数据去重与过滤的通用理论说明。本文聚焦“通常用什么方法、为什么分层处理、怎样形成可审计决策”；工程实现、参数和实验记录放在各模态子文档。

# 一页结论

| 模态 | 去重主方法 | 过滤主方法 | 最重要的边界 |
|-|-|-|-|
| Text | 规范化 hash；  <br/>n-gram MinHash/SimHash；embedding ANN | 长度、语言、重复、模板、PII/安全、质量分类 | 语义相关不等于可互相替代；注意 benchmark contamination |
| Image | 文件/像素 hash；pHash；CLIP/DINO ANN；几何复核 | 解码、尺寸、模糊、曝光、水印、安全、图文对齐 | 同类物体不是重复；美学与文字占比取决于任务 |
| Video | keyframe hash；clip embedding；audio fingerprint；时序对齐 | 时长/FPS、运动、转场、抖动、音画、caption、安全 | 必须区分整段重复与局部片段复用 |
| Robot | episode hash；metadata blocking；DTW/Fréchet；trajectory embedding | schema/同步、物理边界、卡死/碰撞、任务结果、覆盖度 | 多次示范通常有训练价值，不能“一簇只留一条” |

# 1. 目标、边界与基本原则

| 概念 | 目标 | 输出 |
|-|-|-|
| 去重 | 降低重复样本造成的训练权重偏置、过拟合、评测泄漏和存储浪费，同时保留任务覆盖度与长尾分布；不是“删得越多越好” | 可被另一条样本代表的记录进入 removed |
| 过滤 | 识别不可解析、不可训练、不安全、低质量或与目标任务不匹配的数据 | 低质量记录进入 filtered；不得与重复删除混记 |

## 重复的三个层级

| 层级 | 定义与例子 | 一般处理 |
|-|-|-|
| Exact duplicate | 字节或规范化内容完全相同 | 通常可自动删除 |
| Perceptual / near duplicate | 裁剪、压缩、改写、转码或时间偏移后仍高度相同 | 经严格复核后通常可自动删除 |
| Semantic similarity | 表达相同概念，但内容不完全等价 | 用于聚类采样、降权或多样性控制；不能默认当重复 |

## 跨模态四条原则

1. 先做模态特定的规范化，再计算 hash、指纹或 embedding。
2. 候选召回与最终判定分成两阶段：召回偏重 recall，复核控制 precision。
3. keeper 选择必须稳定、可解释并版本化。
4. 任何删除都保存直接相似证据；训练、验证、测试集之间另做 contamination 检查，通常优先保留评测集或权威来源，从训练集移除匹配项。

# 2. 跨模态通用处理框架

```text
解析与完整性校验
→ 模态特定规范化
→ 质量指标与安全过滤
→ exact hash 去重
→ 指纹或 embedding
→ LSH / ANN / metadata blocking 候选召回
→ pair verification
→ 图聚类或直接匹配
→ 稳定 keeper 选择
→ kept / filtered / removed / edges / summary
```

## 为什么不做 N²

| 模态 | 低成本索引/分桶 | 候选复核 |
|-|-|-|
| Text | MinHash、SimHash、embedding ANN | Jaccard、编辑或语义相似度 |
| Image | perceptual hash、视觉 embedding ANN | 像素/局部特征、几何一致性、重叠区域 |
| Video | keyframe hash、clip embedding、audio fingerprint | 帧序列、片段定位与时序对齐 |
| Robot | robot/task/scene 元数据分桶、trajectory embedding | 状态动作距离、视觉序列与多模态对齐 |

## 阶段契约

| 阶段 | 要回答的问题 | 典型输出 |
|-|-|-|
| 规范化 | 哪些表面差异不应改变样本身份 | canonical representation、规则版本 |
| 过滤 | 样本能否安全、有效参与目标训练 | 质量指标、reason codes |
| 召回 | 如何避免 N² 并尽量不漏重复 | candidate pairs、bucket/index evidence |
| 复核 | 候选是否达到“可互相代表”的阈值 | similarity、verification method |
| 决策 | 删谁、留谁、是否允许传递聚类 | matched、keeper、cluster |

**阈值校准：**按模态、数据源和下游任务分层抽样候选 pair，人工标注 exact / near / related / unrelated，绘制 precision-recall，再结合小规模下游训练选择阈值；不要复制其他数据集的经验值。

# 3. Text：文本去重与过滤

| 维度 | 常用方法 | 适用范围与风险 |
|-|-|-|
| Exact 去重 | 先统一 Unicode、换行、已知占位符和首尾空白，再计算 SHA-256 | 规范化规则变化会改变样本身份，必须版本化 |
| Near 去重 | word/character n-gram；MinHash + LSH 召回高 Jaccard pair；SimHash + Hamming 近邻处理加权特征 | 适合文字重叠和局部改写；需要阈值复核 |
| Semantic 相似 | 文本 embedding + ANN | 可发现改写和同义内容，但易把“主题相同”误判为“可替代”；通常用于第二路候选、聚类或多样性采样，不单独硬删除 |
| 粒度 | file、function、document、paragraph、conversation | 代码、网页、文档和对话必须选择符合训练目标的单位 |
| 基础过滤 | 空文本；字符/词数上下限；字母数字比例；重复行/n-gram；乱码与截断 | 阈值需按语言与来源设置 |
| 来源与结构过滤 | HTML、导航、模板密度；语言及置信度；许可策略 | 不要把网页模板噪声当正文 |
| 安全与质量过滤 | PII、恶意/成人内容；规则特征、perplexity、质量分类器、与高质量参考语料的相似度 | 模型分数包含偏好，应保存模型和版本 |
| 评测污染 | 训练样本与评测题、答案及其近似改写做跨集合比对 | 过滤后仍需单独执行 benchmark decontamination |
| Keeper | 优先来源可信、字段完整、正文更完整、质量更高、许可更明确的版本 | 若保留输入第一条，必须保证输入排序稳定并写入配置 |

# 4. Image：图像去重与过滤

| 维度 | 常用方法 | 适用范围与风险 |
|-|-|-|
| Exact 去重 | 分别计算原文件 hash、解码后像素 hash、去除 EXIF 后的规范化编码 hash | 区分“同文件”和“同画面” |
| Perceptual 去重 | pHash、dHash、wHash；Hamming 距离 | 召回缩放、轻微压缩、亮度变化和小幅裁剪后的近重复 |
| Embedding 召回 | CLIP、DINO 等视觉 embedding + ANN；余弦相似度 | 召回语义或外观近邻，但同类对象的不同图片不是重复 |
| 高精度复核 | 局部特征匹配、几何验证、重叠区域比较 | 用于高风险硬删除，降低 embedding 假阳性 |
| 有效性 | 可解码、宽高/像素数、长宽比、颜色通道、文件大小 | 先排除损坏与不符合训练输入的数据 |
| 视觉质量 | 模糊/清晰度、过曝欠曝、低熵纯色图、压缩伪影、噪声、裁剪异常、水印 | 阈值需与下游分辨率和增强策略一致 |
| 内容与图文质量 | NSFW、暴力、隐私、人脸、版权来源；OCR 文字占比、caption 长度/语言、image-text 对齐 | 安全、许可和图文一致性应分开记录 |
| 美学分数 | 审美模型或人工偏好分数 | 只代表特定标注偏好，适合分层采样，不是普适质量真值 |
| Keeper | 优先高分辨率、低压缩、无水印、来源/许可明确、caption 完整、安全分类可靠的版本 | OCR、文档理解或低清复原任务需重新解释文字占比和清晰度规则 |

# 5. Video：视频去重与过滤

| 维度 | 常用方法 | 适用范围与风险 |
|-|-|-|
| Exact 去重 | 原文件 hash；规范化解码后的音视频流 hash | 区分同一容器文件与同一内容的不同转码 |
| 候选召回 | 均匀采样 keyframes；frame perceptual hash/image embedding；聚合 clip/video embedding + ANN | 先低成本找到可能相似的视频或片段 |
| 时序复核 | frame-to-frame 相似度序列、temporal alignment、duplicated-segment localization | 允许片头片尾裁剪、时间平移、变速、转码、字幕覆盖和局部片段复用；必须区分整段与局部重复 |
| 音频证据 | audio fingerprint，与视觉和元数据融合 | 处理画面相同/音轨不同或音频复用 |
| 有效性 | 容器、codec、解码完整性、时长、FPS、分辨率、长宽比、音轨、时间戳 | 长视频通常先做 shot/scene segmentation，再在 clip 粒度处理 |
| 视觉与运动质量 | 模糊、噪声、闪烁、黑帧、过度抖动、拼接转场、重复帧、大面积文字/屏幕录制；静止、低光流、运动不连续 | 运动过滤主要服务动态模型，不适合所有视频任务 |
| 内容与多模态质量 | NSFW、暴力、隐私、音频噪声、音画同步、audio-visual correspondence、caption 与视频语义对齐 | 分别保存视觉、音频、文本各路分数 |
| Keeper | 优先清晰、帧率稳定、转码损失少、无水印、音画同步、caption 准确的版本 | 视频生成、动作识别、ASR、检索的质量定义不同；讲座对动作模型价值低，对 ASR 可能很高 |

# 6. Robot：机器人轨迹去重与过滤

基本单位通常是 episode/trajectory，由多相机图像、状态、动作、力/触觉、语言指令、时间戳和任务结果组成。没有类似文本 MinHash 的单一通用标准；先区分“同一采集文件”“同一次 rollout”“重复示范”和“相似任务轨迹”。

| 维度 | 常用方法 | 适用范围与风险 |
|-|-|-|
| Exact 去重 | episode ID、采集 session、源文件清单、规范化内容 hash | 删除重复导入；识别同一 episode 的不同格式或不同切片版本 |
| 候选分桶 | robot embodiment、task/instruction、scene、object、initial/goal state | 先限制合理比较范围，避免跨机器人和跨任务误判 |
| 低维轨迹复核 | 统一坐标系和采样率后，使用 Dynamic Time Warping、Fréchet distance、**统计特征距离** | 时间重采样、坐标变换和动作空间转换会改变相似度，必须版本化 |
| 视觉/多模态轨迹 | 关键帧或 clip embedding；融合 observation、action、language 的 trajectory embedding | 用于更复杂的相似示范与任务轨迹召回 |
| 结构过滤 | schema、episode 边界、时间戳单调性、传感器同步、采样间隔、缺帧、NaN/Inf、校准信息 | 先保证多传感器序列可解释和可重放 |
| 物理过滤 | joint/state/action 范围、速度/加速度突变、控制饱和、长时间卡死、夹爪状态、碰撞、安全事件 | 异常不一定删除；安全训练可能需要保留并单独标注 |
| 任务过滤 | instruction 与行为对齐、成功/失败标签、终止条件、初始/目标状态、人工接管、异常恢复 | 视觉和音频质量继续复用 Image/Video 规则 |
| 有效重复 | 同一任务的多次成功示范、不同路径/操作者/环境扰动；失败轨迹 | 对 offline RL、reward learning、安全和鲁棒性训练可能有价值；通常只删重复导入和几乎逐帧相同的 rollout，其余做簇内限额或权重平衡 |

# 7. 四类数据的方法对照

| 模态 | 规范化对象 | 候选召回 | 精确复核 | 核心过滤 |
|-|-|-|-|-|
| Text | Unicode、换行、token/shingle | MinHash LSH、SimHash、embedding ANN | Jaccard、编辑/语义相似度 | 长度、语言、重复、模板、PII/安全、质量分类 |
| Image | 解码像素、尺寸、颜色、元数据 | pHash Hamming、CLIP/DINO ANN | 像素/局部特征、几何一致性 | 解码、分辨率、模糊、曝光、水印、安全、图文对齐 |
| Video | 解码流、shot/clip、时间轴 | keyframe hash、clip embedding、audio fingerprint | 帧序列与 temporal alignment | 时长/FPS、运动、转场、抖动、音画、caption、安全 |
| Robot | episode、坐标系、采样率、多传感器时间轴 | metadata blocking、trajectory embedding | DTW/Fréchet、状态动作与视觉序列对齐 | schema/同步、物理边界、卡死/碰撞、任务结果、覆盖度 |

**决策差异：**Text 和 Image 常可对 near duplicate 做硬删除；Video 必须注明重复的是整段还是局部片段；Robot 通常保留同任务的多条示范，只清除重复导入或近乎逐帧相同的数据。

# 8. 工程决策、审计与评估

| 主题 | 必须记录或执行 |
|-|-|
| 过滤审计 | 完整原记录或不可变来源引用、规范化版本、全部质量指标、命中规则、阈值、decision_reason |
| 删除审计 | removed_sample_id、matched_sample_id、kept_sample_id、cluster_id、similarity、similarity_type、阈值、候选召回证据、完整来源；Graph 聚类区分直接证据 matched 与最终 keeper |
| Keeper 策略 | 计算前确定来源/许可可信度、质量分、分辨率或时长、字段完整性、caption/指令质量、稳定 ID；跨 split 通常优先测试/验证集，从训练集移除匹配项 |
| 可复现 | 规则、模型、embedding checkpoint、索引参数、随机种子和代码版本全部进入 fingerprint |
| 去重验收 | 抽样评估 pair precision、cluster purity、漏检率、跨 split 泄漏；不能只看删除率 |
| 过滤验收 | 按来源、语言、人口属性、任务和设备统计保留率，检查系统性偏差 |
| 最终阈值 | 结合小规模训练效果、长尾覆盖、安全指标与人工审计；CLIP、美学、安全和成功分类器都编码标注/模型偏好，应输出分数和版本，不包装成客观真值 |

# 9. 子文档目录

父文档保存跨模态理论；每个子文档独立维护实现、参数、运行记录和审计结果。

```text
0802 多模态去重与过滤
├── Text：去重与过滤实现（已完成）
├── Image：去重与过滤实现（文档与单机代码已完成）
├── Video：去重与过滤实现（文档与单机代码已完成）
└── Robot：去重与过滤实现（文档与单机代码已完成）
```

- [文本去重](Deduplication-Text)
- [图像去重](Deduplication-Image)
- [视频去重](Deduplication-Video)
- [机器人轨迹去重](Deduplication-Robot)

# 10. 参考资料

| 模态 | 资料 | 关注点 |
|-|-|-|
| Text | [Deduplication in a massive clinical note dataset](https://arxiv.org/abs/1704.05617) | MinHash + LSH 文本近似去重与聚类 |
| Text | [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) | Common Crawl 质量过滤、MinHashLSH 和评测污染 |
| Image/Text | [DataComp](https://arxiv.org/abs/2304.14108) | 大规模 image-text 数据筛选与下游评估 |
| Image/Text | [Who’s in and who’s out?](https://arxiv.org/abs/2405.08209) | CLIP filtering 的偏差与安全局限 |
| Video | [Panda-70M](https://arxiv.org/abs/2402.19479) | 视频切分、多模态 caption 教师与质量选择 |
| Video | [ACAV100M](https://arxiv.org/abs/2101.10803) | 基于音画对应关系的视频自动筛选 |
| Video | [CogVideoX](https://arxiv.org/abs/2408.06072) | 运动、转场、画质、文字占比与美学过滤 |
| Robot | [Open X-Embodiment](https://arxiv.org/abs/2310.08864) | 跨机器人数据标准化与多 embodiment 训练 |
| Robot | [DROID](https://arxiv.org/abs/2403.12945) | 真实场景机器人示范数据与多样性 |

训练集、验证集、测试集之间还要单独做 contamination 检查，并通常优先保留评测集或权威来源，避免把相似样本留在训练集而污染评估。
