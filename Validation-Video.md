# 视频校验：归档、容器、编码与完整解码

[← 返回 Wiki 首页](Home)

视频校验比图片多一个关键维度：**时间**。一个视频的开头能播放，不代表中后段没有坏帧；容器信息正确，也不代表码流能完整解码。本篇以 UCF101 为例，对应 pipeline/examples/data_processing/ucf101/。

# 0. 先看懂整体流程

先不要急着理解 codec、码流和 ffprobe。

对于训练数据处理，可以先把 UCF101 看成“一批视频文件，加上一份说明哪些视频用于训练、哪些用于测试的名单”。

我们的任务不是立即训练模型，而是在训练之前确认：**下载的文件没有损坏，每个视频真的能读完，标签和训练/测试名单也没有写错。**

## 0.1 下载完成后，磁盘上到底有什么

UCF101 需要两个下载包。它们必须配套使用，缺少任何一个都不能构成完整的训练数据集。

| 下载包 | 解开后有什么 | 它解决什么问题 |
|-|-|-|
| `UCF101.rar` | 13,320 个 AVI 视频，按动作类别放在不同目录中 | 提供真正送给模型读取的视频样本 |
| `UCF101TrainTestSplits-RecognitionTask.zip` | 类别编号文件，以及三组训练名单和测试名单 | 告诉程序每个动作叫什么，以及每个视频属于训练集还是测试集 |

```text
UCF101.rar
└── UCF-101/
    └── ApplyEyeMakeup/
        ├── v_ApplyEyeMakeup_g01_c01.avi
        └── v_ApplyEyeMakeup_g01_c02.avi

UCF101TrainTestSplits-RecognitionTask.zip
├── classInd.txt
├── trainlist01.txt
├── testlist01.txt
├── trainlist02.txt / testlist02.txt
└── trainlist03.txt / testlist03.txt
```

**这里最容易混淆的一点：**RAR 和 ZIP 只是装文件的外层压缩包；AVI 才是单个视频；TXT 不是视频，而是描述类别和训练/测试划分的元数据。

## 0.2 用一个具体视频理解文件名

以 `ApplyEyeMakeup/v_ApplyEyeMakeup_g01_c02.avi` 为例：

| 片段 | 含义 | 为什么校验时要关心 |
|-|-|-|
| `ApplyEyeMakeup` | 动作类别：涂眼妆 | 目录名、文件名、classInd 和 train list 中的类别必须互相一致 |
| `g01` | 第 1 个拍摄组（group） | 同组视频通常人物和背景相近，不能拆到训练集和测试集两边 |
| `c02` | 这个拍摄组中的第 2 个片段（clip） | 它是一个独立 AVI 文件，但与同组其他片段高度相关 |
| `.avi` | 视频容器扩展名 | 只能说明预期容器，不能证明内部编码正确或所有帧都能解码 |

### 0.2.1 为什么要把长视频切成 clip

**clip 就是短视频片段。**一段较长的原始视频往往不只包含目标动作：开头可能在准备，中间才真正涂眼妆，结尾可能在聊天或离开。如果把整段视频都标成 `ApplyEyeMakeup`，模型就会同时看到很多与涂眼妆无关的画面，标签会变得不准确。

```text
一段较长的原始视频
├── 前段：整理物品，不是目标动作
├── 中段：涂眼妆 → c01
├── 中段：继续涂眼妆 → c02
└── 后段：聊天或离开，不是目标动作
```

| 切成 clip 的目的 | 对训练有什么帮助 |
|-|-|
| 动作更明确 | 尽量让一个样本主要包含被标注的动作，减少等待、聊天和镜头切换等无关内容。 |
| 长度更合适 | 短片段更容易读取和解码，也更方便从中采样固定数量的视频帧。 |
| 形成多个样本 | 一段原始视频中的多个有效时间段可以分别成为 c01、c02、c03。 |
| 方便标注和评估 | 每个 clip 都可以作为一个独立文件，拥有明确类别，并单独参与训练或评估。 |

**但多个 clip 不一定是完全独立的数据。**`g01_c01`、`g01_c02` 和 `g01_c03` 通常来自同一个原始拍摄组，可能拥有相同人物、背景和摄像机角度。因此它们虽然是不同 AVI 文件，仍应作为一个 group 整体进入训练集或测试集，不能拆到两边。

**当前代码不会再次切视频。**UCF101 发布时已经把原始视频制作成这些 clip；当前 validate 只检查现有 clip 是否安全、完整、可解码，以及分组和 split 是否正确。以后如果为了模型输入而重新截取固定时长窗口，那属于 clean + format，应产生新的数据版本。

## 0.3 为什么要分成 Step 01 和 Step 02

这两个步骤检查的对象不同。Step 01 把每个视频当作一个独立文件，检查“这个文件能不能安全、完整地读取”；Step 02 把所有视频和 TXT 名单放在一起，检查“这些文件有没有被正确组织成训练数据”。

| 阶段 | 要回答的问题 | 典型错误 |
|-|-|-|
| **Step 01** | 压缩包是真的吗？解包安全吗？每个 AVI 有视频流吗？能否从第一帧解码到最后一帧？ | 假扩展名、损坏压缩包、危险路径、没有视频流、视频中段存在坏帧 |
| **Step 02** | 类别编号正确吗？名单引用的视频存在吗？训练集和测试集是否重叠或泄漏？ | 标签不存在、名单拼错路径、同一视频进入两边、同一拍摄组跨集合 |
| **后续 clean + format** | 是否需要统一 codec、分辨率、帧率，或者抽帧后写成训练格式？ | 不同样本格式差异过大，训练读取效率低或模型输入不一致 |

## 0.4 一个视频在校验流程中经历什么

1. 程序先计算两个下载包的 SHA-256，记录“这一次拿到的原始文件究竟是哪一份”。
2. 读取文件开头的 magic bytes，确认名为 RAR/ZIP 的文件实际上确实是对应格式。
3. **在解包前查看压缩包成员表，拒绝 `../`、绝对路径和链接等危险成员。**
4. 把视频解到临时目录；校验结束后临时文件自动清理，不覆盖原始数据。
5. 使用 ffprobe 读取 AVI 的容器、codec、宽高、时长和帧率等元数据。
6. 使用 ffmpeg 从头到尾解码视频；画面不需要另存，只检查每一段码流是否可读。
7. 解析 classInd 和 train/test list，确认这个视频的类别、路径和集合归属正确。
8. 最后生成校验结果；如果只是 validate，原始视频和 DatasetVersion 保持不变。

**一句话记忆：**Step 01 检查“每个视频能不能用”，Step 02 检查“这些视频有没有被正确地组织起来”，clean + format 才负责“把可用数据转换成统一训练格式”。

# 1. 视频文件不是一个单一格式

| 概念 | 含义 | 类比 |
|-|-|-|
| RAR/ZIP | 装很多文件的归档容器 | 快递箱 |
| AVI | 音视频容器，组织视频流、音频流、时间戳和索引 | 箱子里一本有目录的册子 |
| codec | 编码/解码算法，如 MPEG-4、H.264 | 册子正文使用的语言 |
| frame | 某个时间点的一张图像 | 动画的一页 |
| fps | 每秒帧数 | 每秒翻多少页 |

扩展名 .avi 只说明预期容器，不说明内部 codec。模型最终消费的是解码帧，所以必须同时验证容器、流元数据和完整码流。

# 2. ffprobe 和 ffmpeg 分别是什么

**FFmpeg**是一套开源音视频工具和库。

命令行中的 **ffprobe**负责“查看”媒体：解析容器和 stream metadata，输出 codec、宽高、时长、帧率等；

**ffmpeg**负责“处理”媒体：解码、编码、转封装、过滤等。

ffprobe 通常只解析必要结构，不保证每一帧都能解码，因此不能代替完整 ffmpeg decode。

| 工具 | 当前命令 | 输入 | 输出/作用 |
|-|-|-|-|
| ffprobe | `ffprobe -v error -show_streams -show_format -of json VIDEO` | 一个 AVI 文件 | JSON：format、streams、codec_name、width、height、duration、avg_frame_rate |
| ffmpeg | `ffmpeg -v error -i VIDEO -map 0:v:0 -f null -` | 一个 AVI 文件 | 解码第一条视频流并丢弃输出；返回码/stderr 表示是否有坏帧 |

`-f null -`中的 null muxer 不写新视频，只迫使解码器走完整条码流。因此它验证数据但不产生标准化副本。

# 3. UCF101 数据组成

| 文件 | 内容 | 作用 |
|-|-|-|
| UCF101.rar | 13,320 个 AVI，目录名是动作类别 | 实际训练样本 |
| UCF101TrainTestSplits-RecognitionTask.zip | classInd.txt 与三折 train/test list | 官方标签映射和评估划分 |

## 3.1 classInd.txt：标签字典

`classInd.txt` 可以直接理解成 UCF101 的**标签字典**。它保存“动作名称”和“数字标签”之间的对应关系。模型训练时通常使用数字作为分类目标，因此程序需要先通过这份字典把动作名称转换成数字。

```text
1 ApplyEyeMakeup
2 ApplyLipstick
3 Archery
...
101 YoYo
```

例如 `1 ApplyEyeMakeup` 表示：动作类别名称是 `ApplyEyeMakeup`，对应的标签 ID 是 `1`。当程序读到目录 `ApplyEyeMakeup/` 下的视频时，就可以得到训练标签 `label=1`。

| 文件 | 可以怎样理解 | 示例 |
|-|-|-|
| `classInd.txt` | 标签字典：标签名称 → 标签 ID | `ApplyEyeMakeup → 1` |
| `trainlist01.txt` | 训练样本清单：哪些视频用于训练，以及它们的标签 ID | `ApplyEyeMakeup/...avi 1` |
| `testlist01.txt` | 测试样本清单：哪些视频用于测试 | `ApplyEyeMakeup/...avi` |

校验时需要确认：类别 ID 和类别名称没有重复；训练名单里的标签 ID 存在；视频路径中的类别名称与标签 ID 对应同一个字典项。否则模型可能把“涂眼妆”视频错误地当成另一个动作类别。

视频与 split 必须来自同一版本。RAR 可读但 split 引用了不存在的视频，或者视频未被任何 split 覆盖，都属于数据集逻辑错误。

# 4. Step 01：安全检查归档，再探测和解码视频

| 步骤 | 为什么 | 实现 | 输出 |
|-|-|-|-|
| SHA-256 | 记录两个原始归档的字节身份 | `hashlib.sha256` 分块更新 | archive_sha256 |
| magic bytes | 扩展名可伪造；RAR4/RAR5、ZIP 有固定文件头 | 读取 8 bytes 比对 RAR magic；ZIP 比对 PK magic | 格式是否匹配 |
| 列 RAR 成员 | 解包前发现危险路径、重复成员，并建立期望视频集合 | `shutil.which("bsdtar")`；`subprocess.run([bsdtar,"-tf",path])` | 成员路径列表 |
| 检查路径穿越 | `../`或绝对路径可写到临时目录外 | `PurePosixPath` 检查 absolute 和 `..` | UNSAFE_MEMBER |
| ZIP CRC/链接 | 发现 split 压缩包损坏或 symlink 风险 | `ZipFile.testzip`、`stat.S_ISLNK` | ZIP_CRC_ERROR/SYMLINK_MEMBER |
| 受控临时解包 | ffprobe/ffmpeg 需要可寻址的视频文件；临时目录避免污染数据湖 | `tempfile.TemporaryDirectory`；`bsdtar -xf ... -C DIR` | 临时 AVI 路径，作用域退出自动清理 |
| probe | 读取容器与视频流元数据 | `subprocess.run` 调 ffprobe，`json.loads` 解析 | container、codec、width、height、duration |
| 完整 decode | 发现中后段坏帧、损坏 packet、时间戳错误 | `subprocess.run` 调 ffmpeg null output | fully_decoded_videos 或 VIDEO_DECODE_FAILED |

**为什么临时解包前仍要看成员表？**TemporaryDirectory 只保证结束后清理，不会自动阻止 `../`越界。安全检查解决“解到哪里”，临时目录解决“何时清理”，两者不能互相替代。

# 5. Step 02：标签、split 与数据泄漏

| 检查 | 原因 | 实现 |
|-|-|-|
| classInd | 类别 id 应从 1 连续且名称唯一 | 逐行 `split(maxsplit=1)`，维护 name/id set |
| 引用存在 | split 中每个路径必须在 RAR 成员集合 | set difference |
| 覆盖完整 | 每一折 train ∪ test 应覆盖全部视频 | 引用 set 与视频 set 比较 |
| 路径重叠 | 同一视频不能同时用于训练和测试 | `set(train) & test` |
| group leakage | UCF101 的 gXX 往往同背景、同拍摄序列；拆到两侧会让测试虚高 | 正则提取 class + gXX，检查 side set |
| 内容泄漏 | 不同文件名也可能是完全相同的视频副本 | 临时解包后逐文件 SHA-256，比较 train/test 摘要交集 |

**数据泄漏是什么？**测试集本应模拟模型没见过的数据。如果同一内容或高度相关的同组视频出现在训练集，模型可能记住背景而不是学习动作，最终指标看似很好但无法泛化。

# 6. 为什么“能播放”不够

播放器常会容忍少量损坏、跳过坏帧，人工抽看也只覆盖很短时间。训练作业批量随机取帧，**坏帧**可能在数小时后才触发失败。全量 null decode 把问题前置到入湖校验阶段，代价是需要读取和解码所有视频，CPU 成本明显高于 ffprobe。

# 7. 运行方式与边界

```bash
uv run python -m pipeline.examples.data_processing.ucf101.step_01_validate_file_format
uv run python -m pipeline.examples.data_processing.ucf101.step_02_validate_data
```

基础校验不规定统一分辨率、帧率或时长阈值，因为不同训练任务接受范围不同。转码到统一 codec/分辨率属于 clean + format，应产生新版本，不能覆盖原始归档。
