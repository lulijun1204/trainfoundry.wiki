# 图像过滤与去重

[← 返回 Wiki 首页](Home)

# 阅读前先看：零基础概念解释

这一节不要求读者了解图像算法。先把图像理解成一张由很多小格子组成的表：每个小格子叫像素，通常记录红、绿、蓝三个数字。图像去重所做的事情，就是先把文件正确地还原成这张像素表，再从“完全相同”逐步检查到“看起来是否仍是同一张图”。

## 先用一个例子串起完整流程

假设数据集中有两份照片：A 是手机拍摄的 JPEG，像素在文件里横着存，但 EXIF 标记要求显示时顺时针旋转 90°；B 是用户看到 A 后截取并重新压缩的版本。两者文件字节不同，画质也略有变化，但人眼看到的是同一画面。

1. 读取文件和 caption。caption 告诉我们文字声称图片里有什么，但它不改变图片像素。
2. 解码 A，并应用 EXIF orientation；否则程序可能把 A 当成一张横倒的图片。
3. 把 A、B 都转成约定的 RGB 像素表，并计算 pixel_hash。若只是文件 metadata 不同而像素完全相同，两者 pixel_hash 相同；若 B 被重新压缩，少量像素发生变化，pixel_hash 通常不同。
4. 对两张图分别做二维 DCT，提取代表整体明暗和大轮廓的低频信息，生成 pHash。重新压缩通常只让 pHash 改变少量 bit。
5. pHash 接近时把 A、B 作为候选 pair，再用 MAE 或 SSIM 比较规范化后的像素，决定它们是否真的足够相似。
6. 如果达到经过标注校准的阈值，选择质量、许可和来源更好的版本作为 keeper；另一条进入 removed，并保存匹配对象和全部分数。

## 概念 1：Caption——图片的文字说明

**Caption** 是与图片配对的一段文字描述，可以翻译为“图片说明”或“图注”。例如一张红色杯子的图片，caption 可以是“木桌上的一个红色咖啡杯”。它不是文件名，也不一定是类别标签，更不是图片本身。

| 概念 | 例子 | 区别 |
|-|-|-|
| 文件名 | `IMG_1024.jpg` | 用于定位文件，通常没有可靠语义 |
| 类别标签 | `cup` | 通常是一个或几个标准类别 |
| Caption | 木桌上的一个红色咖啡杯 | 自然语言描述，可以包含物体、属性、动作和场景 |

**为什么训练需要它：**图文模型会学习“文字和画面怎样对应”。训练时常把图片编码成视觉特征，把 caption 编码成文本特征，再让正确配对的两者靠近。图像生成模型则学习根据 caption 生成对应画面。

**具体处理步骤：**

1. 读取 caption，保留原文和来源。
2. 检查是否为空、是否过短或异常超长，并识别语言。
3. 清理明确的模板噪声，但不随意重写原意。
4. 可选地用 image-text 模型计算对齐分数，判断文字是否大致描述了图片。
5. 把原 caption、清理结果、语言、对齐模型版本和分数一起保存。

**重要特性：**同一张图可以有多条都正确的 caption；caption 也可能只描述画面的一部分，甚至完全错误。因此“caption 一样”不能证明图片重复，“caption 不一样”也不能证明图片不同。Caption 主要用于图文质量和语义分析，不用于替代像素证据。

## 概念 2：EXIF orientation——照片应该怎样旋转或翻转

**EXIF** 是相机或手机写在图片文件中的 metadata，可能包含拍摄时间、相机型号、焦距和方向等信息。orientation 是其中一个方向标记，常见取值为 1 到 8，表示像素需要保持原样、旋转，或镜像后再旋转。

关键点是：文件中保存的像素方向和用户看到的方向可能不同。手机为了快速保存，可能不真正旋转整张像素表，而是按传感器方向保存像素，再写入“显示时顺时针旋转 90°”的标记。相册软件通常会遵守该标记，所以人看到的是正的；某些数据处理程序若忽略它，读出来却是横倒的。

**为什么去重前必须应用：**假设 A 用“横着的像素 + orientation=6”保存，B 已经真的把像素旋转为竖图并删除了 EXIF。人眼看 A、B 相同，但不处理 orientation 时，两张像素表方向不同，pixel_hash、pHash 和尺寸都会被算错。

**执行步骤：**

1. 打开原文件，但暂时不要丢弃 metadata。
2. 读取 EXIF orientation；没有该字段时按正常方向处理。
3. 按字段要求执行对应的旋转或镜像操作，这一步常称为 `exif_transpose`。
4. 得到用户实际应该看到的像素方向，再转换成统一 RGB/RGBA。
5. 保存原始 orientation 和是否已应用，防止后续环节再次旋转。

**常见错误：**只交换 width/height 而不旋转像素；先删除 EXIF 再读取方向；同一流水线重复应用两次 orientation。正确原则是：原文件只读保留，规范化副本只应用一次，并记录规则版本。

## 概念 3：Pixel hash——规范化像素的精确指纹

**Hash** 可以理解为很长内容的固定长度指纹。**pixel_hash 不是对 JPEG/PNG 文件本身计算，而是对解码、EXIF 方向修正和颜色模式统一后的像素表计算。当前实现使用 SHA-256。**

**计算步骤：**

1. 把图片解码成 canonical 像素数组，例如 `height × width × 3` 的 RGB 数字。
2. 把 mode、width 和 height 写入待计算内容，避免不同形状被错误解释。
3. 按固定顺序连接全部像素 bytes。
4. 对这些内容计算 SHA-256，得到 pixel_hash。

| 指纹 | 对什么计算 | 能发现什么 | 不能发现什么 |
|-|-|-|-|
| file_hash | 原始文件全部 bytes | 完全相同的文件 | 相同画面的不同 PNG/JPEG 编码 |
| pixel_hash | 规范化后的完整像素 | metadata 或编码不同，但像素完全相同 | 重新压缩、缩放、亮度变化等近重复 |
| pHash | 图像低频视觉结构 | 看起来仍是同一画面的近重复候选 | 不能单独保证两张图一定重复 |

### 为什么会这样：三种指纹的底层原理

三种指纹的区别，本质上不是“用了三种不同名字的 hash”，而是**先决定保留图片的哪一层信息，再对那一层信息生成指纹**。file_hash 保留文件层信息，pixel_hash 保留完整像素层信息，pHash 只保留压缩后的低频视觉结构。保留的信息越完整，判断越精确，但对微小变化越敏感；丢弃的信息越多，越能容忍变化，也越可能把不同图片召回为候选。

**file_hash：为什么只能发现完全相同的文件。**程序把 JPEG、PNG 等文件从第一个 byte 到最后一个 byte 全部送入 SHA-256。SHA-256 是确定性函数：输入 bytes 完全相同，输出一定相同；在工程上可以把两个文件 SHA-256 相同视为文件相同。它同时具有“雪崩效应”：输入哪怕只改变一个 bit，输出也通常会大范围改变，因此不能用两个 SHA-256 有多少位相同来衡量文件相似度。

图片文件不只包含画面像素，还包含编码格式、压缩参数、EXIF、ICC 色彩配置、缩略图和其他 metadata。同一张画面换一个 JPEG 压缩质量、删除拍摄时间，或从 PNG 重新保存为 JPEG，文件 bytes 都会改变，所以 file_hash 会不同。它回答的是“这两份文件是否逐 byte 相同”，不是“这两张图看起来是否相同”。

**pixel_hash：为什么能忽略 metadata 和部分编码差异。**程序先用解码器把 JPEG/PNG 的文件 bytes 还原为像素矩阵，再应用 EXIF orientation，并统一颜色模式、宽高和 byte 排列。此时被计算 SHA-256 的对象不再是原文件，而是 `mode + width + height + canonical pixel bytes`。因此，只要两个不同文件最终解码出完全相同的规范化像素，它们的 pixel_hash 就相同；文件名、EXIF、PNG 压缩级别等不参与比较。

但 pixel_hash 仍然使用 SHA-256，所以它判断的是像素是否逐值相等，而不是像素是否“差不多”。JPEG 重新压缩会经过有损量化，许多像素可能从 128 变成 127 或 129；缩放会重新采样并改变尺寸；亮度调整会改变大量像素值。即使人眼几乎看不出区别，待计算的 bytes 已经不同，pixel_hash 通常就完全不同。把两个 pixel_hash 当普通整数求接近程度也没有意义，因为 SHA-256 的输出不保留输入之间的距离关系。

**pHash：为什么能发现近重复。**pHash 不对完整像素直接做密码学 hash，而是主动丢弃容易变化的细节：先转灰度、缩放到固定尺寸，再做二维 DCT；随后只取代表整体明暗分布和大轮廓的低频系数，并以中位数为界转成一串 0/1。JPEG 噪声、轻微亮度变化和缩放插值主要改变局部细节或系数的具体数值，却常常不改变这些低频系数之间的高低关系，所以最终只有少量 bit 不同。

比较 pHash 时使用 Hamming distance，即统计两个 bit 串有多少位不同。距离越小，只表示两张图的低频视觉结构越接近。它不像 SHA-256 那样要求完全相等，而是把“差了几位”作为候选相似度。

**为什么 pHash 不能单独保证重复。**一张完整彩色图片可能包含数百万个数值，而常见 pHash 最终只有 64 bit。灰度转换丢掉颜色，缩放和低频截取丢掉纹理、文字与小物体，二值化又丢掉系数的精确大小。这是一个多对一的有损压缩过程：许多不同图片可能得到相同或接近的 pHash。例如，相同大轮廓但文字不同的海报、构图接近的简单图标，都可能成为假阳性；另一方面，旋转、明显裁剪或遮挡会改变整体结构，也可能让同源图片的 pHash 距离变大。

| 变化 | file_hash | pixel_hash | pHash |
|-|-|-|-|
| 只删除 EXIF，解码像素不变 | 通常不同 | 相同 | 通常相同 |
| JPEG 重新压缩 | 不同 | 通常不同 | 通常接近 |
| 整体构图接近，但细节或文字不同 | 不同 | 不同 | 可能接近，存在假阳性 |

因此工程上采用分层判断：file_hash 和 pixel_hash 相同可以作为强精确证据；pHash 只负责快速召回近重复候选，再结合完整 Hamming distance、MAE、SSIM，必要时加几何对齐或人工标注阈值完成最终判定。

**特性：**pixel_hash 很快、确定性强，适合自动硬删除；但它非常严格，只改一个像素通常就会得到完全不同的 SHA-256。这里“hash 看起来差很多”不代表图片差很多，所以近重复需要 pHash、MAE 或 SSIM。

## 概念 4：二维 DCT——把像素转换成不同频率的图像成分

**DCT** 全称 Discrete Cosine Transform，即离散余弦变换。它不会理解“猫”“杯子”等语义，而是把一张像素表表示成许多不同变化速度的二维波形之和。

可以把它类比成音乐：一段声音可以拆成低音和高音；一张图片也可以拆成低频和高频。低频表示大面积、缓慢变化的明暗和整体轮廓，高频表示边缘、细纹理、噪声和压缩细节。二维的意思是同时考虑水平方向和垂直方向的变化。

**在 pHash 中的执行步骤：**

1. 转成灰度：每个像素只保留一个亮度值，减少颜色带来的干扰。
2. 缩放到固定大小，例如 32×32，让不同分辨率可以比较。
3. 先沿一个方向做 DCT，再沿另一个方向做 DCT，得到 32×32 的频率系数矩阵。
4. 左上角是低频区域；最左上角的 DC 系数主要表示整张图的平均亮度。
5. 取左上 8×8 系数，用排除 DC 后的中位数作分界：高于中位数记 1，否则记 0，形成 64-bit pHash。

两张近重复图片只要整体构图和大轮廓相近，低频系数的相对关系通常接近，所以 pHash 的 Hamming distance 较小。轻微 JPEG 噪声主要影响高频细节，pHash 对它通常比 pixel_hash 稳定。

**边界：**DCT 不是 AI 模型，也不理解语义；不同的简单图案可能产生接近的 pHash，裁剪或大面积遮挡也可能明显改变低频结构。因此 pHash 的作用是高效召回候选，不应独自承担高风险删除。

## 概念 5：MAE 与 SSIM——对候选图片做像素级复核

pHash 找到候选后，可以把两张图片对齐到相同尺寸，再用 MAE 或 SSIM 做更细的比较。两者都要求输入图片已经采用一致的方向、尺寸、颜色空间和值域。

### MAE：平均每个像素差了多少

**MAE** 全称 Mean Absolute Error，即平均绝对误差。它对每个对应像素计算绝对差，再求平均：`MAE = mean(|A - B|)`。

如果像素值范围是 0 到 255，MAE=0 表示完全相同；MAE=3 表示平均每个通道相差约 3 个灰度级。也可以先除以 255，把结果归一化到 0 到 1。MAE 越小越相似。

**优点：**简单、快速、容易解释。**缺点：**对平移、裁剪和轻微错位非常敏感；图片整体只移动一个像素，视觉上几乎相同，MAE 也可能明显变大。

### SSIM：亮度、对比度和局部结构是否相似

**SSIM** 全称 Structural Similarity Index Measure，即结构相似性指标。它不是逐个像素只看差值，而是在许多局部窗口中比较三类信息：平均亮度、对比度以及明暗结构的变化关系，最后汇总成整体分数。

SSIM=1 表示完全一致；实际常见结果多在 0 到 1 之间，越接近 1 越相似。它通常比 MAE 更符合人对亮度或对比度轻微变化的感受，但仍不擅长处理明显平移、旋转和大裁剪。

### 如何执行复核

1. 只处理已经由 pHash 等方法召回的 candidate pair，避免全数据集两两计算。
2. 应用 EXIF orientation，并统一 RGB 或灰度和值域。
3. 保持长宽比地缩放或选择明确的对齐方式；记录插值算法，不能偷偷拉伸。
4. 计算 MAE；需要更符合局部结构感知时再计算 SSIM。
5. 结合 pHash distance、MAE、SSIM 和是否存在裁剪等证据执行阈值判定。

| 情况 | pixel_hash | pHash | MAE | SSIM |
|-|-|-|-|-|
| 完全相同像素 | 相同 | 通常相同 | 0 | 1 |
| JPEG 重新压缩 | 不同 | 通常接近 | 通常较小 | 通常较高 |
| 整体亮度略变 | 不同 | 可能接近 | 会上升 | 通常仍较高 |
| 平移或明显裁剪 | 不同 | 可能变化 | 可能很大 | 可能下降；需几何对齐方法 |
| 同类物体的不同照片 | 不同 | 有时偶然接近 | 通常较大 | 通常较低；不应当重复删除 |

**阈值不能照搬：**不能写死“SSIM 大于某值就一定重复”或“MAE 小于某值就一定重复”。正确做法是从自己的数据源抽样 pair，人工标注 exact / same-image-near / related / unrelated，再根据误删风险选择阈值。

## 小结：五个概念在流水线中的位置

```text
图片路径/bytes + caption
→ 读取 EXIF orientation 并还原正确视觉方向
→ 解码为 canonical pixels
→ pixel_hash：查找像素完全相同
→ 二维 DCT → pHash：召回可能的近重复
→ MAE/SSIM：复核候选 pair
→ keeper / removed 决策与审计

caption 走另一条图文质量支路：
caption 清理、语言检测、图文对齐评分
→ 与视觉去重证据分别保存
```

本文定义图像训练数据在单机 DataFrame 场景下的过滤、精确去重、感知近重复检测、保留样本选择与审计产物。原则来自父文档：过滤与去重分开记录；候选召回与最终判定分开；只根据直接证据删除；所有规则、模型和阈值必须版本化。

# 1. 目标与边界

| 类别 | 本实现如何处理 |
|-|-|
| 不可用或低质量 | 进入 filtered，保留完整原记录、指标和 reason codes |
| Exact duplicate | 文件字节相同或规范化像素完全相同，可自动删除 |
| Perceptual near duplicate | 缩放、轻微压缩、亮度变化等仍是同一画面，经 pHash 候选和复核后删除 |
| Semantic similarity | 同类物体、同场景或构图相似不等于重复；只用于聚类、采样或人工复核 |

首版单机实现不把审美分数、安全模型分数或 CLIP 相似度直接作为硬删除真值。若调用外部模型，必须保存模型标识、版本、分数和阈值。

# 2. 输入契约

| 字段 | 要求 | 说明 |
|-|-|-|
| sample_id | 必填且唯一 | 稳定字符串 ID；未提供时由来源 URI 与 ordinal 稳定生成 |
| image | 必填 | 本地路径、URI 或 bytes；首版单机优先支持本地路径 |
| caption | 可选 | 图文训练时参与语言、长度和对齐审计 |
| split/source/license | 可选但推荐 | 用于跨 split 污染检查、keeper 和许可策略 |
| record_json | 内部生成 | 保留完整输入记录，任何删除都可追溯 |

# 3. 单机完整流程

```text
load_input_dataframe
→ decode_and_normalize_batch
→ compute_image_metrics
→ apply_filter_rules
→ split_exact_duplicates(file_hash / pixel_hash)
→ compute_phash
→ build_hamming_candidates
→ verify_perceptual_pairs
→ direct or graph decision
→ choose_keeper
→ assemble kept / filtered / removed / edges / summary
```

候选比较不是全数据集 N²。pHash 先按前缀或多段 hash 分桶，同 bucket 内生成全部无序 pair；同一 pair 跨桶合并后再计算完整 Hamming 距离。超大 bucket 必须报告并允许配置上限或继续细分，不能静默截断。

# 4. 步骤 1：解码与规范化

1. 读取原始字节并计算 SHA-256，得到 file_hash；它只判断同一文件。
2. 用图像解码器完整解码；失败、截断或像素数超过安全上限时记录原因，不让异常中断整个 batch。
3. **应用 EXIF orientation，把视觉方向固定下来**；记录原始格式、mode、宽高、帧数和 EXIF 是否存在。
4. 将像素转换到版本化的 canonical mode。默认静态图使用 RGB；带透明通道时按明确配置保留 RGBA，或以固定背景合成，不能依赖库默认值。
5. pixel_hash 对 canonical mode、width、height 和连续像素 bytes 一起计算 SHA-256，避免不同形状但字节串碰巧相同。

规范化不得默认裁剪、拉伸、锐化或去水印，因为这些操作会改变训练样本。动画图像在图像管线中默认过滤或转交 Video 管线。

# 5. 步骤 2：质量指标与过滤规则

| 指标/规则 | 算法 | 默认决策 |
|-|-|-|
| 可解码性 | 完整 decode 并访问像素 | 失败：FILTER_DECODE_ERROR |
| 尺寸 | width、height、pixel_count、aspect_ratio | 低于最小边、超过像素上限或长宽比越界时过滤 |
| 亮度 | 灰度均值与暗/亮像素占比 | 极端欠曝或过曝可过滤；阈值按任务校准 |
| 清晰度 | 灰度 Laplacian 方差 | 低于阈值标记 BLUR；OCR/低清复原任务可关闭 |
| 信息量 | 灰度直方图 Shannon entropy、近纯色像素占比 | 极低熵或近纯色可过滤 |
| 透明度 | alpha 有效像素比例 | 几乎全透明时过滤 |
| caption | 空值、长度、语言；外部 image-text scorer 可选 | 图文任务单独产生 caption reason，不与视觉质量混记 |
| 安全/许可 | 接收外部模型或元数据策略结果 | 首版框架记录结果，不内置未经校准的通用真值 |

过滤结果必须支持一个样本同时命中多个 reason code；过滤发生在近重复计算之前，避免坏图污染索引。

# 6. 步骤 3：精确去重

依次处理 **file_hash 和 pixel_hash**。file_hash 相同表示原文件完全一致；

**pixel_hash 相同表示解码、方向修正和颜色模式规范化后的画面完全一致。**

每组按 keeper 顺序保留一条，其余进入 removed，decision_reason 分别记录 EXACT_FILE_DUPLICATE 或 EXACT_PIXEL_DUPLICATE。

# 7. 步骤 4：感知 hash 与候选召回

**默认 pHash**：canonical 图像转灰度，缩放到 32×32，执行二维 DCT，取左上 8×8 低频区域，以去除 DC 分量后的中位数二值化形成 64-bit hash。参数包括 resize_size、hash_size、是否排除 DC 和插值方式，全部进入 fingerprint。

候选索引将 64-bit hash 切成若干段，每段以 (segment_index, segment_bits) 为 bucket key。只要两条图像任一段相同就进入候选；每个 bucket 内生成全部无序 pair，再跨 segment 去重并统计 bucket_hits。该索引用于召回，最终仍计算完整 64-bit Hamming distance。

## 为什么它像 MinHash + LSH

这个判断是对的：两者的**候选召回骨架**非常相似，都是“先生成固定长度指纹，再把指纹分段，同一段完全相同的记录进入同一 bucket，最后只对 bucket 内候选计算完整距离”。但这里没有使用 MinHash，因此更准确的名称是**pHash 分段候选索引**，也可以理解为面向 Hamming 距离的 LSH-like 方法或 Multi-Index Hashing。

| 处理环节 | 文本 MinHash LSH | 图像 pHash 分段索引 |
|-|-|-|
| 原始比较对象 | 文本 shingles 组成的集合 | 规范化后的图像像素 |
| 固定长度指纹 | MinHash signature | 二维 DCT 生成的 64-bit pHash |
| 目标相似度 | 近似 Jaccard similarity | 完整 pHash 的 Hamming distance |
| 候选召回 | 某个 band 完全相同 | 某个 segment 完全相同 |
| bucket 内处理 | 生成全部无序候选 pair | 生成全部无序候选 pair |
| 最终判定 | 计算或复核真实集合相似度 | 计算完整 Hamming distance，并可继续用 MAE/SSIM 复核 |

**关键区别：**MinHash 的每个签名值来自集合上的随机哈希，用于估计 Jaccard similarity；pHash 的每个 bit 来自图像灰度低频系数与中位数的比较，用来描述整体视觉结构。因此这里只是借用了类似 LSH banding 的“分段—分桶—召回”结构，不能把 pHash 本身称为 MinHash。

**一个 4 段示例。**假设把 64-bit pHash 切成 4 个连续的 16-bit segment。图片 A、B 的第一段完全相同，而其他段有少量 bit 不同，那么两者会以第一段的 `(segment_index, segment_bits)` 进入同一个 bucket，并形成候选 pair。召回后程序仍比较全部 64 bit；如果完整 Hamming distance 为 3，而阈值为 5，才通过 pHash 距离判定。

```text
A: [相同的16 bit] [第2段] [第3段] [第4段]
B: [相同的16 bit] [有少量差异] [有少量差异] [有少量差异]
                 ↓
第一段 bucket 相同 → 召回候选 pair (A, B)
                 ↓
计算完整 64-bit Hamming distance → 阈值判定
```

**为什么分段能减少计算量。**若有 N 张图片，全量两两比较需要 `N × (N - 1) / 2` 次距离计算。分段后，只枚举各 bucket 内的 pair，候选数量约为所有 bucket 的 `k × (k - 1) / 2` 之和，其中 k 是相应 bucket 的成员数。绝大多数无关图片不会共享 segment，因此不会进入完整距离计算。不过这是候选优化而不是最坏复杂度消失：如果某个 bucket 极大，桶内 pair 仍可能接近 N²，所以必须监控最大 bucket，并配置细分或上限策略。

**分段召回的确定性保证。**假设 64 bit 被切成 m 个不重叠 segment，两张图片的完整 Hamming distance 为 d。每个不同 bit 最多污染一个 segment，因此当 `d < m` 时，至少有一个 segment 没有任何不同 bit，两张图片一定会在该 segment 相遇。若希望对所有 `distance ≤ T` 的 pair 提供这一保证，应满足 `m > T`。

**为什么仍可能漏召回。**当 `d ≥ m` 时，不同 bit 可能刚好分散到每个 segment。例如切成 4 段、每段各差 1 bit，完整距离只有 4，却没有任何一段完全相同，因此不会进入候选集。增加 segment 数量会提高小距离 pair 的召回保证，但 segment 变短后，无关图片随机命中同一 bucket 的概率也会升高，候选量随之增加；减少 segment 数量则相反。segment 数量需要结合 Hamming 阈值、数据分布和可接受的候选规模校准。

**bucket_hits 的含义。**同一 pair 可能在多个 segment 中同时相遇。实现会先对 pair 去重，再记录命中的 bucket 数量。bucket_hits 可以作为辅助审计信号，但不能代替完整 Hamming distance，因为它还会受到切段位置和 segment 长度影响。

# 8. 步骤 5：候选复核

| 层级 | 证据 | 用途 |
|-|-|-|
| 基础复核 | pHash Hamming distance ≤ phash_max_distance | 识别缩放、轻压缩和轻微亮度变化 |
| 像素复核 | 统一尺寸后的 MAE/SSIM，可配置 | 降低 pHash 对简单图案的假阳性 |
| 裁剪复核 | 局部特征与几何一致性，可选扩展 | 处理裁剪、边框和小面积覆盖；不作为首版硬依赖 |
| 语义近邻 | CLIP/DINO embedding + ANN，可选扩展 | 只做第二路召回或多样性分析，不默认硬删除 |

# 9. 去重决策与 keeper

direct 模式只删除存在直接合格边的记录；graph 模式对合格边求 connected components。默认 keeper 优先级为：评测 split 优先于训练 split；许可和来源可信度更高；有效像素更多；清晰度更高；压缩损失更少；caption 更完整；最后按 ordinal、sample_id 稳定打破平局。所有字段和方向必须写入配置。

跨 split 重复通常保留测试/验证集，从训练集移除匹配项。语义相似簇不执行“一簇只留一张”，以免损害类别、构图和长尾覆盖。

# 10. 输出与审计

| 产物 | 关键字段 |
|-|-|
| kept | 原记录、规范化元数据、质量指标、hash、keeper_rank |
| filtered | sample_id、完整原记录、全部指标、filter_reasons |
| removed | removed/matched/kept_sample_id、cluster_id、similarity_type、distance、reason、完整原记录 |
| edges | pair、bucket_hits、pHash distance、可选像素/embedding 分数、verified |
| summary | 输入、过滤、exact、near、保留数；候选数；最大 bucket/component；各 reason 分布；运行时间 |

# 11. 配置与阈值校准

核心配置包含 image_column、id_column、decode_pixel_limit、min_width/min_height、aspect_ratio 范围、blur/brightness/entropy 阈值、pHash 参数、分段方式、Hamming 阈值、复核方法、算法模式和 keeper 策略。默认值只用于启动实验，不能直接宣称适合所有数据集。

校准时按来源、分辨率和任务抽样候选 pair，标注 exact / same-image-near / related / unrelated，报告 pair precision、recall 和误删类型；再检查类别、来源、人口属性与长尾分布的保留率。

# 12. 单机代码组织与验收

```text
pipeline/examples/dedup/image/
├── models.py
├── core.py
├── local_hash.py
└── README.md
```

首版以 pandas DataFrame 为主，不引入执行引擎工厂。验收至少覆盖：EXIF 方向；RGB/RGBA；坏图；file/pixel exact duplicate；三成员 bucket 完整两两 pair；跨 bucket pair 合并；pHash 阈值边界；稳定 keeper；跨 split 决策；审计数量对账和相同配置重跑一致。

# 13. 参考资料

- [DataComp](https://arxiv.org/abs/2304.14108)：大规模图文数据筛选与下游评估。
- [Who’s in and who’s out?](https://arxiv.org/abs/2405.08209)：CLIP filtering 的偏差与安全边界。
- [多模态过滤与去重总览](Deduplication-Overview)。
