# 视频过滤与去重

[← 返回 Wiki 首页](Home)

# 阅读前先看：零基础概念解释

这一节不要求读者了解视频编码。先记住一个核心事实：**视频不是一张很长的图片，而是沿时间排列的画面、音频和元数据的组合。**因此，视频去重不能只比较一个文件 hash，也不能只抽一张封面图；它必须回答“画面是否相同、时间顺序是否相同、相同内容覆盖了多长时间、音轨是否也相同”。

## 先用一个例子串起完整流程

假设数据集中有三条视频。A 是手机拍摄的 60 秒 MP4；B 是把 A 转码成较低分辨率、裁掉前后各 2 秒并重新配乐后的版本；C 只是从 A 中截取的一段 8 秒素材。三者的文件 bytes 都不同，但 B 的主体画面与 A 基本相同，而 C 只复用了 A 的一个局部片段。

1. 读取文件 bytes，计算 file_hash。A、B、C 的 file_hash 都不同，因为转码、裁剪和音轨变化都会改变文件内容。
2. 用探测器读取容器、视频 codec、音轨、时长、分辨率、FPS、时间戳规则和 rotation metadata。
3. 按时间戳解码并采样画面，应用旋转信息，把每个采样帧转换成统一 RGB 方向。
4. 对每个采样帧计算 pHash，再把多个代表帧放入候选 bucket。A 与 B、A 与 C 因为共享相似画面而被召回。
5. 对候选 pair 比较两条帧指纹序列，寻找连续匹配的时间路径，而不是只比较同一帧序号。
6. A 与 B 在两侧都覆盖大部分时长，因此可能判为 whole-video near duplicate；A 与 C 只在 A 的一个短区间重合，因此判为 segment reuse。
7. B 的音轨不同会被单独记录。视觉相同不自动推出音频也相同，最终策略取决于训练任务是否需要音画同时一致。
8. 整段重复时选择质量、许可和来源更好的 keeper；局部复用默认只输出重复区间，不直接删除整条长视频。

## 概念 1：Container、Stream、Codec、Frame 和 Track

一个常见的 `.mp4` 文件可以类比成一个带目录的盒子。盒子本身是 **container**，里面可以装一条视频流、一条或多条音频流、字幕流和 metadata。MP4、MOV、MKV、WebM 都是容器格式；文件扩展名主要说明盒子的组织方式，不等于里面使用了哪种压缩算法。

| 术语 | 通俗解释 | 例子或注意点 |
|-|-|-|
| Container | 装载多种媒体流和 metadata 的文件结构 | MP4、MOV、MKV；同为 MP4，内部 codec 仍可能不同 |
| Stream / Track | 容器中的一条连续媒体轨道 | 视频轨、中文音轨、英文音轨、字幕轨 |
| Codec | 把原始画面或声音压缩保存、再解压还原的规则 | 视频常见 H.264、HEVC、AV1；音频常见 AAC、Opus |
| Frame | 视频在某个时间点呈现的一张画面 | 去重时通常把帧视为图片，再计算 pHash |
| Metadata | 描述媒体如何解释和展示的附加信息 | 时长、rotation、创建时间、语言、色彩信息 |

**为什么同一画面转码后文件会完全不同：**视频 codec 通常不会把每一帧都作为完整图片保存。它可能保存一个完整关键帧，再保存后续帧相对前后画面的变化。更换 codec、码率、关键帧间隔或压缩参数，都会产生不同的 bytes；解码后，人眼看到的画面却可能几乎相同。

## 概念 2：Caption、Transcript 和 Subtitle

**Video caption** 是对视频内容的自然语言描述，例如“一个人在厨房里切西红柿”。它可能概括整条视频，也可能描述某个 clip。**Transcript** 是视频中语音的文字转写，回答“人说了什么”。**Subtitle** 是随时间展示的字幕：可能是一条可开关的字幕轨，也可能已经烧录进画面像素。

| 概念 | 主要回答 | 与去重或过滤的关系 |
|-|-|-|
| Caption | 视频里发生了什么 | 用于文本质量和视频—文本对齐，不替代视觉去重 |
| Transcript | 视频中的人说了什么 | 用于 ASR 数据质量、语言和语音内容重复分析 |
| Subtitle | 某个时间点应显示什么文字 | 软字幕可能只改变容器；烧录字幕会直接改变画面像素 |

两个视频可以画面相同但 caption 不同，也可以使用相同 transcript 却配上完全不同的画面。因此，文字、视觉和音频证据应分别计算和保存，再由具体训练任务决定如何组合。

## 概念 3：Duration、FPS、Timestamp、Time Base 和 PTS

**Duration** 是播放时长。**FPS** 是每秒显示多少帧；30 FPS 可以粗略理解为一秒约 30 张画面。但真实视频不一定是固定 FPS：手机、录屏和网络视频可能使用可变帧率，不同秒内包含的帧数并不一致。

播放器真正依赖的是每帧的展示时间。**PTS** 即 presentation timestamp，表示这一帧应该在时间轴的哪个刻度展示；**time_base** 表示一个刻度等于多少秒。因此可用 `展示时间（秒）= PTS × time_base` 把帧放回真实时间轴。

**为什么不能只按帧序号采样：**如果 A 是 30 FPS，B 被转成 24 FPS，那么“A 的第 300 帧”和“B 的第 300 帧”分别接近第 10 秒和第 12.5 秒，画面自然对不上。按第 10 秒、第 20 秒这样的真实时间戳采样，才能比较相同播放位置。时间戳异常、倒退或大范围缺失也意味着视频可能损坏，需要进入过滤审计。

## 概念 4：Probe、Decode、Rotation 和 Canonical Frame

**Probe** 是“先看目录，不把整部视频都展开”：快速读取容器和各媒体流的基本信息。**Decode** 是按照 codec 规则真正还原画面或声音。只有 decode 成功，程序才能得到可比较的像素；能读取文件头不代表整条视频都能完整解码。

手机视频也可能把方向保存在 rotation metadata 中，而不是把每个画面的像素真正旋转。播放器会按这个标记显示正方向；处理程序若忽略它，同一画面可能一个竖直、一个横倒，导致尺寸、pHash 和相似度全部错误。

**Canonical frame** 是为了比较而得到的统一帧表示。典型步骤是：

1. 根据 PTS 定位目标时间。
2. 用指定 decoder 解码该时间附近的帧。
3. 应用 rotation metadata，还原用户实际看到的方向。
4. 转换到统一 RGB 或灰度和值域。
5. 在计算 pHash 时按固定插值算法缩放；原视频本身不被覆盖修改。
6. 保存 timestamp、原始尺寸、是否旋转、解码是否成功和规则版本。

“Canonical”不表示把所有视频强行裁剪成同一比例，也不表示自动去水印、锐化或补帧。它只把会造成无意义比较差异的表示方式固定下来。

## 概念 5：采样帧、关键帧、Shot 和 Clip

逐帧解码和比较成本很高。60 秒、30 FPS 的视频大约有 1800 帧；100 万条视频直接全帧两两比较不可行，所以候选阶段通常只抽取少量**采样帧**。

**关键帧**是编码意义上的参考帧，主要服务于压缩和跳转，不一定是内容上最有代表性的画面。只抽关键帧可能受编码设置影响，因此本文默认按真实时间戳覆盖首尾并均匀采样，必要时结合关键帧加速解码。

**Shot** 是一次连续拍摄或两次明显转场之间的镜头；**clip** 是为处理方便切出的时间片段，可以由 shot 构成，也可以是固定长度窗口。长视频先切 clip，可以防止一段很短的共享片头支配整条视频的指纹。

候选阶段使用稀疏采样快速排除无关视频；候选复核阶段再增密采样。这相当于“先粗查，再精查”，不能把稀疏采样没有看到重复误写成完整视频不存在重复。

## 概念 6：视频中的几类指纹

| 指纹 | 对什么计算 | 能发现什么 | 不能单独保证什么 |
|-|-|-|-|
| file_hash | 原始视频文件的全部 bytes | 逐 byte 完全相同的文件 | 同内容的不同转码、容器或 metadata |
| normalized_stream_hash | 固定规则解码后的完整规范化音视频流摘要 | 文件编码不同但规范化内容完全一致 | 若只读取稀疏帧，就不能冒充完整流精确 hash |
| frame pHash | 某个采样时刻画面的低频视觉结构 | 缩放、轻压缩等变化后的相似画面候选 | 整条视频相同，也不能证明音频相同 |
| clip signature | 一个 clip 内多个帧指纹的聚合摘要 | 快速召回可能相似的片段或视频 | 不能代替帧序列的时间对齐 |
| audio fingerprint | 音频随时间变化的频谱或稳健特征 | 转码、音量变化下仍相近的声音候选 | 画面相同，也不能仅凭同一背景音乐删除视频 |

这里最容易混淆的是“完整流 hash”和“采样摘要”。如果程序只在 10 个时间点各取一帧，即使 10 帧都相同，也只能说明抽样位置相同；两帧之间仍可能包含不同内容。因此，只有覆盖完整规范化数据的 hash 才能作为精确重复证据。

## 概念 7：Candidate Bucket——为什么先召回候选

假设有 N 条视频，全部两两比较需要 `N × (N - 1) / 2` 个 pair。100 万条视频约有 5000 亿对，绝大多数明显无关。候选索引会把代表帧 pHash 切段或提取多个 bucket key；只要两个视频在某个代表帧或某段指纹上命中相同 bucket，就进入候选集。

**同一 bucket 内生成全部无序 pair，而不是只连接一个 anchor。**例如 bucket 中有 A、B、C，会产生 `(A,B)`、`(A,C)` 和 `(B,C)`。同一个 pair 可能跨多个帧、多个 segment 重复命中，程序会合并 pair 并累计 bucket_hits，随后再计算完整帧 pHash 距离和时序证据。

bucket 只负责高召回地缩小范围，不负责最终删除。不同视频可能因为黑屏、台标、相同片头或简单构图进入同一 bucket；超大 bucket 仍会产生大量 pair，因此需要报告最大 bucket，并配置过滤、细分或上限策略。

## 概念 8：Hamming 距离、距离矩阵、时间平移和 DTW

**Hamming distance** 是两个等长 bit 串中不同 bit 的数量。两个 frame pHash 都是 64 bit 时，距离 0 表示指纹完全相同，距离越小通常表示低频视觉结构越接近，但它仍只是感知候选证据。

一条视频会产生一串带时间戳的 frame pHash。若 A 有 m 个采样帧、B 有 n 个采样帧，可以计算一个 `m × n` 距离矩阵：第 i 行、第 j 列表示 A 的第 i 个采样帧与 B 的第 j 个采样帧有多大差异。

**为什么需要时间平移：**B 可能比 A 多了 3 秒片头。如果只比较相同位置，A 的第 10 秒会被拿去和 B 的第 10 秒比较，实际对应画面却在 B 的第 13 秒。距离矩阵中，真正的连续匹配会形成一条偏离主对角线的低距离带，搜索这条带就能估计时间偏移。

**DTW** 全称 Dynamic Time Warping，即动态时间规整。它允许对齐路径局部变快或变慢，适合处理轻微变速、掉帧、重复帧和不同 FPS。执行时通常：

1. 计算两条采样帧序列的 Hamming 距离矩阵。
2. 在矩阵中寻找累计代价较小、时间方向单调的路径。
3. 用窗口限制路径不能任意绕行，避免把无关的零散相似帧强行拼在一起。
4. 输出匹配帧数、连续匹配时长、两侧时间区间、距离统计和路径。

DTW 找到的是一种最佳时间对应关系，不等于“两个视频一定重复”。若窗口过宽或阈值过松，相同片头、黑帧或重复背景也可能被错误连接，所以仍需覆盖率、连续时长和画质证据共同判断。

## 概念 9：Whole-video Duplicate、Segment Reuse 和 Coverage

**Coverage** 表示匹配区间占各自视频多大比例。需要分别计算左右两侧，因为同一段匹配对长视频和短视频的意义不同：

```text
A：10 分钟完整课程
B：从 A 中截取的 20 秒片段

匹配时长 = 20 秒
coverage_A ≈ 3.3%
coverage_B = 100%
```

B 几乎全部来自 A，但 A 只有很小一部分被复用，因此这是 segment reuse，不应仅因为 B 与 A 匹配就把 10 分钟的 A 当成整段重复删除。

| 类别 | 典型证据 | 默认处理 |
|-|-|-|
| Whole-video exact duplicate | 完整文件或完整规范化流相同 | 选择一个 keeper，其余可自动删除 |
| Whole-video near duplicate | 两侧 coverage 都高，连续匹配且距离合格 | 按转码质量、许可、来源等选择 keeper |
| Segment reuse | 只有局部连续区间匹配，至少一侧 coverage 低 | 输出双方起止时间；默认保留整条视频 |
| Semantic similarity | 主题、人物或动作相似，但不是同一拍摄内容 | 用于聚类和采样，不作为重复删除依据 |

## 概念 10：黑帧、冻结帧、运动、转场和音频证据

**黑帧或纯色帧**可以通过亮度、暗像素比例和图像熵识别。**冻结帧**指画面长时间几乎不变，可用相邻采样帧的 pHash 距离或像素差统计。**运动量**描述画面随时间变化的程度，可用缩略帧差或光流近似。**转场**会造成帧间差分突然升高，转场过多可能表示视频被碎片化剪辑。

这些指标没有脱离任务的统一好坏标准。讲座和监控视频可能天然低运动；幻灯片视频可能包含大量静止帧；动作生成数据却需要连续明显运动。因此，LOW_MOTION、HIGH_FROZEN_FRAME_RATIO 等规则默认应由任务 profile 显式启用，而不是全局硬删除。

音频也必须按任务解释。静音对 ASR 数据可能是质量问题，对无声动作数据却完全正常；相同背景音乐不代表画面重复，画面相同但重新配音也不代表音频重复。视觉指纹、音频指纹、transcript 和音画对齐分数应分别保留，不能把任何单一路证据冒充完整视频真值。

## 小结：这些概念在流水线中的位置

```text
视频路径或 bytes + caption / transcript
→ file_hash：查找完全相同文件
→ probe：读取容器、codec、轨道、时间轴和 rotation
→ 按 PTS 解码并生成 canonical frames
→ 质量、运动和音频指标：执行任务相关过滤
→ frame pHash / clip signature / audio fingerprint：召回候选
→ bucket 内生成全部无序视频 pair
→ Hamming 距离矩阵 + 时间平移或 DTW：时序复核
→ coverage：区分 whole-video 与 segment reuse
→ keeper / removed / duplicated_segments 决策与审计
```

最重要的边界是：**文件相同、画面相同、声音相同、整段相同和局部片段相同是五个不同问题。**文档后续每一步都在为其中某个问题生成证据，最终决策必须说明使用了哪一种证据、覆盖了哪个时间范围，以及哪些差异仍未被验证。

本文定义视频训练数据在单机 DataFrame 场景下的过滤、整段与局部近重复检测、keeper 选择和审计。视频不是一张大图：判定必须同时考虑容器、解码流、帧序列、时间轴和音频，并明确重复范围是 whole-video 还是 segment。

# 1. 目标与边界

| 类别 | 本实现如何处理 |
|-|-|
| 不可用/低质量 | 进入 filtered，保留解码状态、时长、FPS、画质与运动指标 |
| Exact duplicate | 文件 hash 相同；可选规范化音视频流 hash 相同 |
| Whole-video near duplicate | 转码、缩放、片头片尾变化后主体相同，经采样指纹和时序复核后删除 |
| Segment reuse | 只记录重复时间区间；默认不因短片段复用删除整条视频 |
| Semantic similarity | 主题或动作相似只用于聚类与采样，不默认硬删除 |

# 2. 输入契约

| 字段 | 要求 | 说明 |
|-|-|-|
| sample_id | 必填且唯一 | 稳定字符串 ID |
| video | 必填 | 本地路径、URI 或 bytes；首版单机优先本地路径 |
| caption/transcript | 可选 | 用于文本质量、语言和跨模态对齐扩展 |
| split/source/license | 推荐 | 用于污染检查和 keeper |
| record_json | 内部生成 | 保留完整输入 |

# 3. 单机完整流程

```text
load_input_dataframe
→ probe_video_batch
→ decode_sampled_frames
→ compute_quality_and_motion_metrics
→ apply_filter_rules
→ split_exact_file_duplicates
→ compute_frame_phashes / clip_signature / optional audio fingerprint
→ build_bucket_candidates
→ verify_temporal_alignment
→ classify whole-video or segment duplicate
→ choose_keeper
→ assemble kept / filtered / removed / edges / segments / summary
```

# 4. 步骤 1：探测、解码与规范化

1. 读取原文件 bytes 计算 SHA-256；调用探测器读取 container、codec、duration、time_base、frame_count、FPS、width、height、rotation、音轨和错误信息。
2. 以 presentation timestamp 为时间轴，不依赖不稳定的解码序号；应用 rotation metadata。
3. 按真实时间戳采样，默认覆盖首尾并在中间均匀采样；长视频可先按固定窗口或 shot 切成 clip。
4. 每个采样帧复用 Image 的 canonical RGB、pHash 和质量指标，保存 timestamp 与 decode_success。
5. 可选 normalized_stream_hash 对固定解码参数产生的帧/音频摘要计算 hash；参数和解码器版本必须进入 fingerprint。

# 5. 步骤 2：过滤规则

| 维度 | 算法 | 典型 reason |
|-|-|-|
| 完整性 | probe/decode 是否成功，时间戳是否单调，可解码帧比例 | DECODE_ERROR、TRUNCATED_STREAM、TIMESTAMP_ERROR |
| 基本规格 | duration、FPS、width/height、aspect_ratio、frame_count | DURATION_OUT_OF_RANGE、LOW_RESOLUTION、FPS_OUT_OF_RANGE |
| 黑帧/纯色 | 采样帧暗像素比例、亮度、entropy | HIGH_BLACK_FRAME_RATIO、LOW_INFORMATION |
| 清晰度 | 采样帧 Laplacian 方差的中位数与低清帧比例 | HIGH_BLUR_RATIO |
| 冻结/重复帧 | 相邻采样帧 pHash 距离或像素差低于阈值的比例 | HIGH_FROZEN_FRAME_RATIO |
| 运动 | 相邻缩略帧绝对差或光流幅度的稳健统计 | LOW_MOTION；只对需要动态内容的任务启用 |
| 抖动/转场 | 全局运动突变、帧间差分尖峰比例 | EXCESSIVE_SHAKE、EXCESSIVE_CUTS |
| 音频 | 是否存在、静音比例、响度和解码状态 | 按 ASR/音画任务启用，不作为通用视频硬规则 |
| 安全/许可/对齐 | 接收外部 scorer 与元数据策略 | 分别记录模型版本和阈值 |

讲座、监控、动作生成、ASR 和视频检索对静止、字幕与音频的要求不同；所有任务相关规则默认关闭，必须由 profile 显式启用。

# 6. 步骤 3：精确去重

file_hash 相同可直接判为 EXACT_FILE_DUPLICATE。normalized_stream_hash 相同表示在固定解码、旋转和采样规则下内容一致，可判为 EXACT_STREAM_DUPLICATE；若只对稀疏帧计算摘要，则它仍是候选证据，不能冒充完整流 hash。

# 7. 步骤 4：候选指纹

为每条视频生成有时间位置的 **frame pHash** 序列。候选召回可使用多个代表帧的分段 pHash bucket、整个序列的聚合 SimHash，或可选 clip embedding ANN。每个 bucket 内生成全部无序视频 pair，跨 bucket 合并并累计命中证据。

音频指纹作为独立证据：视觉相同但音轨不同、或音频相同但画面不同都不能仅凭单路证据自动判为整段重复。

# 8. 步骤 5：时序复核与重复范围

1. 构建两条**采样帧**序列的 Hamming 距离矩阵。
2. 允许时间平移的对角线搜索，或使用带窗口约束的 DTW；输出最佳对齐路径、matched frame 数和覆盖区间。
3. 计算 pair_coverage_left、pair_coverage_right、median_distance、duration_ratio 和连续匹配时长。
4. 两侧覆盖率都达到 whole_video_min_coverage，且距离与时长比例合格时，判 WHOLE_VIDEO_NEAR_DUPLICATE。
5. 只有局部连续区间合格时，写入 duplicated_segments；默认保留两条视频，除非业务明确配置 segment_drop_policy。

首版不要求昂贵的全帧逐对比较。候选生成使用稀疏采样，复核阶段可以对候选 pair 增密采样；采样间隔、DTW 窗口和覆盖阈值全部可配置。

# 9. 去重决策与 keeper

默认 keeper 优先级：评测 split；许可与来源可信度；更高有效分辨率；更稳定 FPS；更少黑帧/模糊/转码损失；无水印；音画同步；caption 或 transcript 更准确；最后按 ordinal、sample_id 稳定打破平局。

整段重复可用 direct 或 graph 模式。局部片段复用单独输出区间，不与整段删除混记。跨 split 匹配通常从训练集删除整段重复项，并对局部污染提供可复核报告。

# 10. 输出与审计

| 产物 | 关键字段 |
|-|-|
| kept | 原记录、probe 元数据、质量/运动指标、指纹摘要 |
| filtered | 完整原记录、所有指标和 filter_reasons |
| removed | removed/matched/kept ID、whole-video 证据、覆盖率、距离、原因 |
| edges | 候选 pair、bucket/audio hits、对齐指标、verified、duplicate_scope |
| segments | left/right start/end、持续时间、对齐分数、证据类型 |
| summary | 各类数量、总时长、过滤原因、候选数、最大 bucket、重复时长、吞吐 |

# 11. 配置与阈值校准

配置包含 video_column、probe/decode backend、时长/FPS/分辨率限制、采样 FPS 或帧数、画质与运动阈值、frame pHash 参数、候选分桶、时序复核方法、whole/segment coverage 阈值、音频策略、算法模式和 keeper。

校准集必须覆盖转码、裁头裁尾、变速、字幕/水印覆盖、分辨率变化、相同片头、局部素材复用和同主题不同视频。分别报告 whole-video precision/recall、segment localization IoU、误删总时长和按来源/任务的保留率。

# 12. 单机代码组织与验收

```text
pipeline/examples/dedup/video/
├── models.py
├── core.py
├── local_hash.py
└── README.md
```

验收至少覆盖：坏容器；rotation；可变 FPS；无音轨；短视频；全黑/冻结；同文件；同内容不同转码；裁头裁尾；三成员 bucket 两两候选；整段与局部重复分流；稳定 keeper；审计数量和总时长对账。

# 13. 参考资料

- [Panda-70M](https://arxiv.org/abs/2402.19479)：视频切分、caption 和质量选择。
- [ACAV100M](https://arxiv.org/abs/2101.10803)：音画对应关系筛选。
- [CogVideoX](https://arxiv.org/abs/2408.06072)：运动、转场、画质、文字占比与美学过滤。
- [多模态过滤与去重总览](Deduplication-Overview)。
