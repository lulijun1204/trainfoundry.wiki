# 图像校验：ZIP、JPEG 与 COCO

[← 返回 Wiki 首页](Home)

图像数据集不是“一堆图片”这么简单。COCO 2017 由图片 ZIP 和多个任务 JSON 共同组成：图片能解码只是第一层，标注必须还能准确引用同一张图片并满足几何约束。本篇对应 pipeline/examples/data_processing/coco2017/。

# 1. COCO 数据由什么组成

| 文件 | 内容 | 为什么分开 |
|-|-|-|
| val2017.zip | JPEG 图片成员 | 大体积二进制独立打包 |
| instances_val2017.json | images、categories、bbox、segmentation | 目标检测与实例分割 |
| captions_val2017.json | images、caption annotations | 图文描述任务 |
| person_keypoints_val2017.json | images、categories、人体关键点 | 姿态估计任务 |

多个 JSON 中的 images 不是重复图片，而是各任务引用图片的索引。`image_id` 像数据库外键，必须指向 canonical image；`category_id` 必须指向 categories。

# 2. ZIP、JPEG、EXIF 分别是什么

| 概念 | 含义 | 本例关注点 |
|-|-|-|
| ZIP | 可包含多个带路径成员的压缩容器 | 成员路径、链接、加密、CRC、压缩比例 |
| JPEG | 有损图片编码格式，把像素压缩成字节流 | 编码结构能否解析、所有像素能否完整解码 |
| EXIF | 图片内嵌元数据，如相机与 Orientation | Orientation 1～8 表示显示方向；非法值说明元数据异常 |
| RGB/L | 解码后的像素模式 | RGB 是三通道彩色，L 是单通道灰度；模式应记录供模型预处理决定 |

# 3. 为什么先检查 ZIP 成员表，而不是直接解包

**路径穿越。**恶意成员名可能是 `../../config` 或绝对路径 `/etc/file`。如果解包工具直接把“目标目录 + 成员名”写盘，`..` 会退到目标目录之外，从而覆盖工程文件。代码先用 `ZipFile.infolist()` 获取纯元数据，再用 `PurePosixPath` 检查 absolute path 和 `..`，不让危险路径进入解包阶段。

**符号链接。**ZIP 成员可以伪装成 symlink，链接到目标目录外。即使成员名正常，写入链接后再写链接路径也可能越界。代码读取 `ZipInfo.external_attr` 并用 `stat.S_ISLNK` 拒绝链接成员。

**压缩炸弹。**一个很小的压缩文件可能展开成数十 GB，因为内容高度重复。直接解包会耗尽磁盘、内存或 CPU。代码比较 `file_size / compress_size`，比例超过 1000 记为 SUSPICIOUS_COMPRESSION。生产环境还应限制总展开字节数、成员数和单成员大小。

**重复成员。**ZIP 可以有两个同名路径，不同工具可能取第一个或最后一个，结果不确定。代码用 set 检测 DUPLICATE_MEMBER。加密成员需要密码，会让自动流水线不可复现，因此检查 `flag_bits & 0x1`。

# 4. Step 01：文件与图片解码

| 步骤 | 实现调用 | 为什么 | 输出 |
|-|-|-|-|
| 文件身份 | `hashlib.sha256` 分块读取；前 4 bytes 检查 PK magic | 后缀可伪造，哈希用于搬运复核 | archive_sha256、INVALID_ZIP_MAGIC |
| ZIP CRC | `zipfile.ZipFile.testzip()` | 读取各成员并对照 ZIP 保存的 CRC，发现随机损坏 | 首个损坏成员或 None |
| JPEG 结构验证 | `Image.open(stream).verify()` | 验证图片编码结构，但 verify 后 Image 不能继续使用 | 结构通过或 IMAGE_CORRUPT |
| 完整像素解码 | 重新 `Image.open` 后调用 `image.load()` | 只读文件头和尺寸发现不了尾部截断或中段坏块 | format、mode、width、height |
| 解压炸弹保护 | 把 `Image.DecompressionBombWarning` 提升为异常 | 像素尺寸过大会造成资源耗尽 | IMAGE_CORRUPT/DecompressionBomb |
| EXIF 方向 | `image.getexif().get(274)` | 274 是 Orientation tag；后续标准化需据此旋转 | 1～8、None 或 EXIF_ORIENTATION |
| JSON 语法 | `json.loads(bytes.decode("utf-8"))` | 先证明标注文件可解析，引用语义留给 Step 02 | Python dict 或 UTF-8/JSON 错误 |

# 5. Step 02：标注为什么要做关系和几何校验

| 对象 | 校验 | 错误会导致什么 |
|-|-|-|
| image | id/file_name 唯一，文件存在，JSON width/height 等于解码尺寸，无孤儿图片 | 读错图片、坐标系不一致、版本混包 |
| category | id 唯一且 annotation 引用存在 | 标签映射错误或训练时 key error |
| bbox | [x,y,w,h] 为有限数，w/h 正数，不越界 | 裁剪区域为空、反向或超出图像 |
| polygon | 至少 3 对坐标、偶数长度、点在合理边界 | 无法形成封闭区域或 rasterize 失败 |
| RLE | size 必须等于 [height,width]，counts 类型合法 | mask 解码到错误尺寸 |
| keypoints | 按 x,y,v 三元组；v 只能 0/1/2；num_keypoints 等于可见点数 | 姿态监督错位 |
| caption | 非空字符串、无异常控制字符 | 产生空图文对或协议字符问题 |

## 5.1 这些标注分别表达什么

| 类型 | 含义与 COCO Schema | 训练用途 |
|-|-|-|
| **bbox** | 物体的矩形边界框。  <br/>格式：[x, y, width, height]。  <br/>x、y 是左上角坐标，坐标原点位于图像左上角。 | 目标检测与对象裁剪。  <br/>回答“物体大致在哪里”。 |
| **polygon** | 沿物体轮廓排列的多边形顶点。  <br/>格式：[x1, y1, x2, y2, ...]。  <br/>至少需要 3 个点，数组长度必须为偶数。 | 实例分割。  <br/>比 bbox 更精确地回答“哪些像素属于物体”。 |
| **RLE** | Run-Length Encoding，游程编码。  <br/>用 size=[height, width] 和 counts 表示二值 mask 中连续背景/前景像素的长度。  <br/>它是 mask 的压缩表示，不是新的图像格式。 | 实例分割或 crowd 区域分割。  <br/>与 polygon 表达同类目标，适合复杂、不规则或密集区域。 |
| **keypoints** | 人体或对象的关键位置。  <br/>格式：[x1, y1, v1, x2, y2, v2, ...]。  <br/>v=0：未标注；v=1：已标注但不可见；v=2：已标注且可见。 | 人体姿态估计和结构建模。  <br/>回答“关节或关键部位在哪里”。 |
| **caption** | 对整张图像的自然语言描述。  <br/>核心字段是 image_id 与 caption 字符串。 | 图像描述、图文对齐和多模态训练。  <br/>回答“这张图表达了什么”。 |

**它们不是互斥的五种文件。**bbox、polygon/RLE、keypoints 和 caption 都是附着在图像上的不同监督信号：bbox 描述范围，polygon 或 RLE 描述像素区域，keypoints 描述结构位置，caption 描述整体语义。同一张图片可以同时出现在多个 COCO 标注 JSON 中。

# 6. 两种“炸弹”不要混淆

ZIP 压缩炸弹针对压缩成员展开体积；Pillow decompression bomb 针对图片解码后的像素数量。一个 JPEG 文件只有几 MB，也可能声明极大的宽高并在解码时消耗大量内存。因此容器层和图片层都要防护。

# 7. 运行方式与边界

```bash
uv run python -m pipeline.examples.data_processing.coco2017.step_01_validate_file_format
uv run python -m pipeline.examples.data_processing.coco2017.step_02_validate_data
```

这里验证的是可读性、引用和标注几何。模糊度、美学分、NSFW、图文相似度、近重复属于后续训练质量策略；基础有效不等于高质量。
