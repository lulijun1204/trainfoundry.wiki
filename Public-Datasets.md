# 公开数据集与接入策略

[← 返回 Wiki 首页](Home)

**目标：**用少量但有代表性的数据覆盖 Pretrain、SFT、DPO、图片/视频加工和机器人轨迹，验证接入、校验、去重、版本、Shard、DataLoader 与血缘，不追求下载规模。

# 一、先明确“开源数据集”的边界

公开可下载不等于所有内容都具有统一的开源许可证。网页抓取、图片 URL 和 YouTube 视频类数据集，通常只发布索引、标注或抓取结果；底层内容仍可能受原站点条款、版权、隐私和删除请求约束。项目中必须分别记录数据集许可证、单个内容对象的来源与使用状态。

建议每个数据源至少记录：source_id、homepage、download_url、dataset_revision、license、permitted_use、region、contains_pii、retention_policy、downloaded_at、checksum。

# 二、各领域知名公开数据集总览

## （一）文本与大模型数据

| 数据集 | 定位 | 典型规模/格式 | 工程关注点 |
|-|-|-|-|
| [Common Crawl](https://commoncrawl.org/get-started) | 网页级 Pretrain 原始来源 | WARC 原始响应、WAT 元数据、WET 纯文本；单次快照可达数百 TB | 流式解析、网页清洗、语言识别、去重、合规和删除传播 |
| C4 | T5 使用的 Common Crawl 清洗语料 | 从 Common Crawl 构建的大规模英文及多语言文本 | 从 Raw Web 到 Curated Corpus 的规则、质量损失和可复现性 |
| [FineWeb / FineWeb-Edu](https://huggingface.co/datasets/HuggingFaceFW/fineweb) | 现代 LLM Pretrain 网页语料 | FineWeb 约 15T tokens；Parquet | 大规模过滤、去重、质量分类、数据配比；ODC-By 1.0 |
| [The Pile](https://github.com/EleutherAI/the-pile) | 多来源语言模型训练混合 | 约 825 GiB、22 个来源 | Dataset Mixture、来源权重、不同子集许可证和污染风险 |
| [WikiText-2 / WikiText-103](https://huggingface.co/datasets/Salesforce/wikitext) | 干净、稳定的语言模型基准 | 文本字段和固定 Train/Validation/Test Split | 适合本地验证 Tokenize、Shard、DataLoader 和版本复现 |
| RedPajama / DataComp-LM | 开放 LLM 训练数据配方与基准 | 多来源混合或候选池 | 数据配方、过滤器对模型效果的影响、Data-centric Benchmark |
| [Databricks Dolly 15K](https://huggingface.co/datasets/databricks/databricks-dolly-15k) | SFT 指令数据 | 15,011 条 instruction/context/response/category | SFT Schema、任务分布、格式校验；CC BY-SA 3.0 |
| [Anthropic HH-RLHF](https://huggingface.co/datasets/Anthropic/hh-rlhf) | 偏好对齐数据 | chosen/rejected 对，约 16 万训练样本 | DPO/Reward Model 数据结构、偏好一致性、安全与长度偏置 |

## （二）图片与图文数据

| 数据集 | 定位 | 典型规模/格式 | 工程关注点 |
|-|-|-|-|
| MNIST / CIFAR-10/100 | 图像分类入门基准 | 数万张小图片和类别标签 | 下载简单，但不足以覆盖真实媒体管道 |
| [ImageNet-1K](https://www.image-net.org/download.php) | 经典大规模图像分类 | 约 128 万训练图片、1000 类 | 行业知名度最高之一；需要申请并接受研究使用条款 |
| [MS COCO](https://cocodataset.org/) | 检测、分割、关键点和图像描述 | 约 33 万图片、80 个对象类别；COCO JSON | Asset/Sample/Annotation 拆分、框/Mask/Caption、多任务数据版本 |
| [Open Images V7](https://storage.googleapis.com/openimages/web/index.html) | 超大规模分类、检测和关系标注 | 约 900 万图片、千万级 Boxes 与标签 | 长尾、多标签、部分下载、对象存储和大规模标注管理 |
| [Conceptual Captions 3M/12M](https://ai.google.com/research/ConceptualCaptions/) | 图文 Pretrain | 图片 URL + Caption | 链接失效、下载重试、图文一致性、内容版权和 URL 去重 |
| LAION-400M/5B | 大规模图文对与 CLIP 训练 | URL、文本和 Embedding/相似度元数据 | URL 数据集不是图片归档；合规、安全过滤和失效链接 |
| Visual Genome | 对象、属性、关系与区域描述 | 图片及密集场景图标注 | 复杂 Annotation Schema、关系图和多任务关联 |
| [Oxford-IIIT Pet](https://robots.ox.ac.uk/~vgg/data/pets/) | 小型检测和分割数据 | 约 800 MB，37 类、Box 与 Trimap | 可快速验证图片解码、标注解析和 pHash；CC BY-SA 4.0 |

## （三）视频数据

| 数据集 | 定位 | 典型规模/格式 | 工程关注点 |
|-|-|-|-|
| [UCF101](https://www.crcv.ucf.edu/research/data-sets/ucf101/) | 经典动作识别 | 13,320 个视频、101 类、3 组官方 Split | 视频解码、抽帧、Clip、Group Split 和可复现划分 |
| HMDB51 | 经典动作识别 | 约 6,700 个视频、51 类 | 常与 UCF101 并列作为小型视频基准 |
| [Kinetics-400/600/700](https://github.com/cvdfoundation/kinetics-dataset) | 大规模动作识别 | 最多约 65 万个十秒视频 URL | URL 失效、版本交叉污染、大规模下载和 Clip 校验 |
| [Something-Something V2](https://www.qualcomm.com/developer/software/something-something-v-2-dataset) | 细粒度人手与物体交互 | 220,847 个视频、174 类、约 19.4 GB | 时序建模、标签一致性；仅限研究使用 |
| [ActivityNet](https://activity-net.org/) | 长视频动作分类与时间定位 | 约 2 万视频、200 类、648 小时 | 长视频切段、时间区间标注和缺失视频治理 |
| YouTube-8M | 超大规模视频分类 | 视频 ID 和预提取特征为主 | Feature Dataset 与原始视频 Asset 的区别 |
| MSR-VTT | 视频文本检索与描述 | 短视频 Clip + 多条 Caption | 视频文本 Sample、负样本和多模态评测 |

## （四）机器人与离线强化学习数据

| 数据集 | 定位 | 典型格式 | 工程关注点 |
|-|-|-|-|
| [D4RL / Minari](https://minari.farama.org/datasets/D4RL/index.html) | Offline RL 经典基准 | Episode/Transition：observation、action、reward、termination | Trajectory 完整性、时序切分、Episode 级 Split 和离线策略评测 |
| [robomimic](https://robomimic.github.io/docs/datasets/overview.html) | 机器人模仿学习与离线学习 | 统一 HDF5，含低维状态或图像观察 | Demonstration、Sequence Dataset、不同操作者质量和多任务训练 |
| [Open X-Embodiment](https://github.com/google-deepmind/open_x_embodiment) | 跨机器人、跨任务的大规模具身数据 | RLDS / TensorFlow Datasets | 异构机器人 Schema 对齐、动作空间归一化、Dataset Mixture |
| [BridgeData V2](https://rail-berkeley.github.io/bridgedata/) | 真实机械臂操作轨迹 | 约 6 万条轨迹，包含图像、状态、动作和语言 | 多摄像头时序对齐、轨迹切分和语言条件策略 |
| DROID | 真实机器人多场景操作 | 多传感器轨迹与自然语言任务 | 采集设备差异、时间同步、操作者和环境元数据 |
| RLBench | 仿真机器人多任务学习 | 状态、RGB-D、动作和示范轨迹 | 仿真数据生成、任务版本和 Sim-to-Real |
| LIBERO / CALVIN | 长程、多任务机器人学习 | 轨迹、视觉观察、语言指令 | 任务级 Split、持续学习和长序列评测 |

# 三、代表性数据集组合

下面 7 项覆盖不同模态与数据合同，每项承担不同的数据工程验证目标，避免重复堆量。

| 优先级 | 数据集 | 本地取样范围 | 验证范围 |
|-|-|-|-|
| P0 | WikiText-2 Raw | 完整下载；生成后约 18 MB | 稳定文本基线、Split、Tokenize、Shard、DataLoader |
| P0 | Common Crawl WET | 只下载最新快照的 1 个 WET 分片 | 真实 Web 接入、流式解析、清洗、去重、合规元数据 |
| P0 | Dolly 15K | 完整 15,011 条，约 13 MB | SFT Schema、任务分布、格式和长度质量 |
| P0 | Anthropic HH-RLHF | helpful-base 子集或完整仓库 | Chosen/Rejected、DPO 与 Reward Model 数据准备 |
| P0 | COCO 2017 Validation | 5,000 张图，约 778 MiB；标注约 241 MiB | 图片 Asset、COCO Annotation、坏图、pHash、Manifest |
| P1 | UCF101 | 完整约 6.46 GiB；处理时先选 2～5 类 | 视频解码、抽帧、切 Clip、Group Split、吞吐和存储成本 |
| P1 | D4RL PointMaze UMAZE（Minari） | 1,000,000 steps | 机器人 Episode/Transition Schema、时序完整性和 Sequence DataLoader |

**预计磁盘：**保留压缩原件、解压副本和中间结果时建议预留 20 GB。UCF101 可以最后下载；在资源受限时，只用 20～100 个视频验证流程。

# 四、下载方式

## （一）目录和依赖

```bash
mkdir -p data/raw/text data/raw/image data/raw/video data/raw/robot
python -m pip install datasets huggingface_hub minari
```

## （二）WikiText、Dolly 和 HH-RLHF

下面脚本通过 Hugging Face Datasets 下载并以 JSONL 落盘。它适合作为“Source API 接入”的 Raw 输入；同时记录数据集名称、配置、Split 和下载时间。

```python
from datetime import datetime, timezone
from pathlib import Path
import json
from datasets import load_dataset

root = Path("data/raw/text")
root.mkdir(parents=True, exist_ok=True)

jobs = [
    {
        "source_id": "wikitext_2_raw",
        "repo": "Salesforce/wikitext",
        "config": "wikitext-2-raw-v1",
        "kwargs": {},
    },
    {
        "source_id": "dolly_15k",
        "repo": "databricks/databricks-dolly-15k",
        "config": None,
        "kwargs": {},
    },
    {
        "source_id": "hh_rlhf_helpful_base",
        "repo": "Anthropic/hh-rlhf",
        "config": None,
        "kwargs": {"data_dir": "helpful-base"},
    },
]

registry = []
for job in jobs:
    ds = load_dataset(job["repo"], job["config"], **job["kwargs"])
    target = root / job["source_id"]
    target.mkdir(exist_ok=True)
    for split, rows in ds.items():
        rows.to_json(target / f"{split}.jsonl", force_ascii=False)
    registry.append({
        **job,
        "splits": list(ds.keys()),
        "downloaded_at": datetime.now(timezone.utc).isoformat(),
    })

(root / "source_registry.json").write_text(
    json.dumps(registry, ensure_ascii=False, indent=2),
    encoding="utf-8",
)
```

## （三）Common Crawl：只取一个 WET 分片

脚本从官方 collinfo.json 自动选择最新快照，再从 wet.paths.gz 选择第一个 WET 文件，避免把快照 ID 写死。WET 已提取纯文本；如果要练原始 HTML 和 HTTP Header，把 wet.paths.gz 改为 warc.paths.gz。

```python
from pathlib import Path
import gzip
import io
import json
import urllib.request

root = Path("data/raw/text/common_crawl")
root.mkdir(parents=True, exist_ok=True)

collections = json.load(
    urllib.request.urlopen("https://index.commoncrawl.org/collinfo.json")
)
crawl_id = collections[0]["id"]
paths_url = (
    f"https://data.commoncrawl.org/crawl-data/{crawl_id}/wet.paths.gz"
)

compressed_paths = urllib.request.urlopen(paths_url).read()
with gzip.GzipFile(fileobj=io.BytesIO(compressed_paths)) as f:
    first_path = f.readline().decode("utf-8").strip()

download_url = f"https://data.commoncrawl.org/{first_path}"
output = root / Path(first_path).name
urllib.request.urlretrieve(download_url, output)

print({"crawl_id": crawl_id, "url": download_url, "output": str(output)})
```

## （四）COCO 2017 Validation

```bash
curl -L -C - \
  http://images.cocodataset.org/zips/val2017.zip \
  -o data/raw/image/val2017.zip

curl -L -C - \
  http://images.cocodataset.org/annotations/annotations_trainval2017.zip \
  -o data/raw/image/annotations_trainval2017.zip
```

`-C -` 表示断点续传。先保留 ZIP 原件和 checksum，再解压到 Processed/Canonical 目录；不要把解压目录当作唯一 Raw 副本。

## （五）UCF101

```bash
curl -L -C - \
  https://www.crcv.ucf.edu/data/UCF101/UCF101.rar \
  -o data/raw/video/UCF101.rar

curl -L -C - \
  https://www.crcv.ucf.edu/data/UCF101/UCF101TrainTestSplits-RecognitionTask.zip \
  -o data/raw/video/UCF101TrainTestSplits.zip
```

视频包约 6.46 GiB。UCF101 源自 YouTube，项目中将使用状态标为 local_research_only / license_needs_review，不应把“公开下载”直接等同于可商用。

## （六）D4RL / Minari 机器人轨迹

```bash
minari download D4RL/pointmaze/umaze-v2
```

```python
import minari

dataset = minari.load_dataset("D4RL/pointmaze/umaze-v2")
print(dataset.total_steps)
print(dataset.total_episodes)

episode = dataset[0]
print(episode.observations.keys())
print(episode.actions.shape)
print(episode.rewards.shape)
```

D4RL 原项目的数据生态已经迁移到 Minari。概念层可沿用 D4RL 的经典 Offline RL Benchmark，工程实现应使用仍在维护的 Minari 格式和下载器。

## （七）下载完成后的统一校验

```bash
find data/raw -type f -exec shasum -a 256 {} \; \
  > data/raw/SHA256SUMS
```

下载完成不等于接入完成。每个数据源还要输出：文件数、总字节数、checksum、成功/失败数、Schema、样本数、Split、许可证快照和下载程序版本。Raw 文件只追加不覆盖；解压、格式转换和筛选结果写入新的 Processed/Canonical 路径。

# 五、推荐执行顺序

1. 先下载 WikiText、Dolly、HH-RLHF 和 COCO Validation，约 1～2 GB，可以立即开始 Schema 和接入开发。
2. 再下载一个 Common Crawl WET 分片，专门验证流式解析、坏记录、去重和合规字段。
3. 后台下载 UCF101；先抽取少量类别做视频 Clip 流程，不必等待全量完成。
4. 最后下载 D4RL/Minari，验证机器人轨迹与普通独立 Sample 的差异。

> **统一接入主线：**我没有为了数量下载大量数据，而是选择了 Web 文本、稳定文本、SFT、Preference、图片、视频和机器人轨迹七种不同数据形态，用同一套 Source Registry、Asset/Sample、质量、版本、血缘和 Manifest 体系接入；不同模态只替换解析器、质量规则和 DataLoader。

# 六、各数据集的数据组成与 Schema

本节从训练数据处理视角解释总览中的每个数据集。表中的 Schema 是最常用发布版本的核心字段；大规模数据集常有多个版本或镜像，字段名可能变化，入湖前仍需固定 release/config，并把实际 Arrow/JSON/HDF5 Schema 注册到 DatasetVersion。

## （一）文本与大模型数据

| 数据集 | 物理组成 | 样本单位 | 核心 Schema 与含义 |
|-|-|-|-|
| Common Crawl | .warc.gz：抓取响应  <br/>.warc.wat.gz：解析元数据  <br/>.warc.wet.gz：抽取纯文本  <br/>按 crawl 和 shard 组织 | 一个 WARC record  <br/>文本训练通常只取 conversion record | **WARC-Target-URI**：来源 URL  <br/>**WARC-Date**：抓取时间  <br/>**WARC-Record-ID**：记录标识  <br/>**Content-Type**：正文类型  <br/>**Content-Length**：正文字节数  <br/>**body**：网页抽取文本 |
| C4 | Common Crawl 清洗产物  <br/>TFDS / Hugging Face shard  <br/>train / validation  <br/>不同语言与清洗 config | 一个清洗后的网页文档 | **text**：训练正文  <br/>**url**：原网页  <br/>**timestamp**：抓取时间  <br/>**config**：语言或清洗版本；具体镜像可能附加语言元数据 |
| FineWeb / FineWeb-Edu | 大量 Parquet shard  <br/>按 Common Crawl dump 划分  <br/>Edu 是教育质量评分/筛选派生版本 | 一个去重、过滤后的网页文档 | **text**：正文  <br/>**id**：文档标识  <br/>**dump**：CC 快照  <br/>**url / date / file_path**：来源与血缘  <br/>**language / language_score**：语言及置信度  <br/>**token_count**：GPT-2 口径 token 数  <br/>**edu score**：教育质量，字段名随 release 变化 |
| The Pile | 22 个来源组件  <br/>JSONL / Zstandard shard  <br/>可按 component 独立发布 | 一个来源文档 | **text**：文档内容  <br/>**meta.pile_set_name**：来源组件  <br/>**meta.\***：组件特有字段，如 URL、时间、论文或仓库 ID  <br/>训练时必须保留 component 以支持 mixture 配比 |
| WikiText-2 / WikiText-103 | 固定 train / validation / test  <br/>原始文本、Parquet 或 JSONL | 常见 loader 的一行文本  <br/>标题也是文本行  <br/>空行承担文章分隔语义 | **text**：原始 WikiText 文本  <br/>**source_split**：所属划分（标准化补充）  <br/>**source_line**：原始行号（标准化补充）  <br/>**is_heading**：是否标题  <br/>**character_count**：字符数 |
| RedPajama / DataComp-LM | RedPajama：多来源或 CC 文档、质量信号、去重产物  <br/>DataComp-LM：候选池、过滤配置和评测配方  <br/>通常为大规模分片 | 一个预训练文档 | **text / raw_content**：正文  <br/>**source**：来源  <br/>**URL / dump / time**：血缘  <br/>**language**：语言  <br/>**quality / dedup signals**：质量与去重信号  <br/>不同 release 字段差异大，必须以实际 Schema 为准 |
| Databricks Dolly 15K | 单个或少量 JSONL / Parquet  <br/>约 1.5 万条人工指令样本 | 一条 SFT 指令—回答样本 | **instruction**：用户任务  <br/>**context**：可选背景材料  <br/>**response**：目标回答  <br/>**category**：任务类别  <br/>拼 prompt 时要正确处理空 context |
| Anthropic HH-RLHF | train / test shard  <br/>Helpful、Harmless 等 config  <br/>每条记录保存一个偏好对 | 同一上下文下的一对 chosen / rejected 对话 | **chosen**：偏好回答所在的完整对话  <br/>**rejected**：被拒绝回答所在的完整对话  <br/>训练 DPO / RM 时应验证共享前缀，并从分叉位置提取回答 |

## （二）图片与图文数据

| 数据集 | 物理组成 | 样本单位 | 核心 Schema 与含义 |
|-|-|-|-|
| MNIST / CIFAR-10/100 | 官方二进制 batch  <br/>或框架转换后的图片 / Arrow  <br/>固定 train / test | 一张小图片和一个分类标签 | **image**：像素张量  <br/>**label**：类别 ID  <br/>**fine_label**：CIFAR-100 的 100 类标签  <br/>**coarse_label**：CIFAR-100 的 20 个超类  <br/>**metadata**：类别 ID 到名称的映射 |
| ImageNet-1K | train / val / test 图片归档  <br/>训练图片按 WordNet synset 目录组织  <br/>验证集配独立标签映射  <br/>部分版本含 XML bbox | 一张图片和一个单分类标签 | **image / path**：图片资产  <br/>**synset / wnid**：WordNet 类别标识  <br/>**class_index**：训练类别 ID  <br/>**bbox**：可选目标框  <br/>目录名本身是逻辑标签，不能在标准化时丢失 |
| MS COCO | train / val / test 图片 ZIP  <br/>instances JSON  <br/>captions JSON  <br/>person_keypoints JSON | Asset：一张图片  <br/>Sample：图片级任务或一个 annotation | **images**：id、file_name、width、height  <br/>**categories**：id、name  <br/>**annotations**：通过 image_id / category_id 关联  <br/>**instances**：bbox、area、segmentation、iscrowd  <br/>**captions**：caption  <br/>**keypoints**：(x,y,v) 序列、num_keypoints |
| Open Images V7 | 图片或图片 URL  <br/>图片级标签 CSV  <br/>bbox / mask CSV  <br/>关系与 localized narratives  <br/>类别字典 | 一张图片可对应多个标签、框、mask 和关系边 | **ImageID**：图片主键  <br/>**LabelName**：类别 MID  <br/>**Confidence**：标签置信度  <br/>**XMin / XMax / YMin / YMax**：归一化框  <br/>**RelationshipLabel**：实体间关系  <br/>**mask**：通过 ImageID 关联实例 mask  <br/>不同 CSV 必须按 ImageID 联接 |
| Conceptual Captions 3M/12M | TSV / metadata  <br/>图片 URL  <br/>自动清洗 caption  <br/>通常不直接分发图片文件 | 一个 URL—caption 图文对 | **image_url**：远端资产位置  <br/>**caption**：图像描述  <br/>**download status / hash / split**：部分版本附带  <br/>标准化后建议补 local_uri、HTTP 状态、content_digest、宽高和实际媒体类型 |
| LAION-400M/5B | Parquet metadata shard  <br/>图片 URL、文本、CLIP 和安全元数据  <br/>核心发布不是图片归档 | 一个候选图文对 | **URL / TEXT**：图片位置和文本  <br/>**WIDTH / HEIGHT**：探测尺寸  <br/>**similarity**：CLIP 相似度  <br/>**NSFW**：安全预测  <br/>**LICENSE**：来源许可声明  <br/>**hash / language**：常见扩展字段  <br/>下载后必须重新验证实际图片 |
| Visual Genome | 图片分包  <br/>image metadata JSON  <br/>regions / objects / attributes JSON  <br/>relationships / QA JSON  <br/>scene graph、synset、alias | 一张图片及其密集场景图  <br/>也可展开为 region、object 或 relationship 样本 | **image_id**：多文件联接主键  <br/>**object**：object_id、names / synsets、x / y / w / h  <br/>**attribute**：对象属性  <br/>**relationship**：subject、predicate、object  <br/>**region**：phrase 和 bbox  <br/>**QA**：question / answer  <br/>多份 JSON 必须做引用一致性校验 |
| Oxford-IIIT Pet | images.tar.gz  <br/>annotations.tar.gz  <br/>trainval / test 列表  <br/>头部 ROI XML  <br/>trimap mask | 一张宠物图片  <br/>可同时用于分类、检测和分割 | **image_name**：图片标识  <br/>**class_id**：37 个品种类别  <br/>**species**：猫 / 狗  <br/>**breed_id**：品种 ID  <br/>**bbox**：XML 中的头部 ROI  <br/>**trimap**：前景、背景、边界像素  <br/>标签应以 annotation 为准 |

## （三）视频数据

| 数据集 | 物理组成 | 样本单位 | 核心 Schema 与含义 |
|-|-|-|-|
| UCF101 | 按类别目录组织的 AVI  <br/>classInd.txt  <br/>3 组 trainlist / testlist | 一个短视频 clip 和一个动作类别 | **Class**：动作类别  <br/>**gXX**：同背景/视角 group  <br/>**cXX**：组内 clip  <br/>**classInd**：类别 ID 映射  <br/>**trainlist**：path + label  <br/>**testlist**：path  <br/>同一 group 不得跨 train / test |
| HMDB51 | 按 51 类组织的视频归档  <br/>3 组 split 文本 | 一个短视频 clip 和一个动作类别 | **video_name**：视频标识  <br/>**class**：目录类别  <br/>**tag=1**：本折 train  <br/>**tag=2**：本折 test  <br/>**tag=0**：本折未使用  <br/>不能把 tag=0 误当测试集 |
| Kinetics-400/600/700 | annotation CSV / JSON  <br/>YouTube 标识与时间区间  <br/>部分镜像提供已裁剪视频 tar shard | 约 10 秒的动作 clip | **youtube_id**：来源视频  <br/>**time_start / time_end**：裁剪区间  <br/>**label**：动作类别  <br/>**split**：train / val / test  <br/>**version**：K400 / K600 / K700，应纳入主键 |
| Something-Something V2 | 以 ID 命名的 WebM / 视频  <br/>labels JSON  <br/>train / validation / test JSON | 一段人手—物体交互视频 | **id**：视频 ID  <br/>**template**：带占位符的动作模板  <br/>**placeholders**：实际物体文本  <br/>**label**：展开后的自然语言标签  <br/>分类通常使用 template 类别 |
| ActivityNet | 视频 URL / 文件  <br/>版本化 annotation JSON  <br/>train / validation / test subset | 一个长视频  <br/>定位任务可展开为 activity segment | **video_id**：主键  <br/>**duration / resolution / url**：媒体信息  <br/>**subset**：数据划分  <br/>**annotations[].label**：动作类别  <br/>**annotations[].segment**：[start,end] 秒级区间  <br/>segment 必须落在 duration 内 |
| YouTube-8M | TFRecord 预提取特征  <br/>video-level shard  <br/>frame / segment-level shard  <br/>不是原始视频 | 一个视频特征序列和多个标签 | **context.id**：视频 ID  <br/>**context.labels**：多标签 ID  <br/>**feature_lists.rgb**：每秒 1024 维量化视觉特征  <br/>**feature_lists.audio**：每秒 128 维音频特征  <br/>**video-level**：时间聚合特征  <br/>不能对其执行原始像素解码校验 |
| MSR-VTT | 短视频 MP4  <br/>annotation JSON  <br/>官方 train / val / test  <br/>每个视频多条 caption | 一个视频—多 caption 的多模态样本 | **videos.video_id**：视频主键  <br/>**videos.category**：类别  <br/>**videos.url**：来源信息  <br/>**sentences.video_id**：关联视频  <br/>**sentences.caption**：描述  <br/>**sentences.sen_id**：句子 ID  <br/>video 与 sentence 是一对多关系 |

## （四）机器人与离线强化学习数据

| 数据集 | 物理组成 | 样本单位 | 核心 Schema 与含义 |
|-|-|-|-|
| D4RL / Minari | D4RL：扁平 transition HDF5  <br/>Minari：main_data.hdf5  <br/>按 episode group 组织  <br/>保存环境与 space metadata | 一级单位：Episode  <br/>内部单位：Transition | **observations**：长度 T+1，含初始和最终状态  <br/>**actions**：长度 T  <br/>**rewards**：长度 T  <br/>**terminations**：环境自然终止  <br/>**truncations**：时间限制等截断  <br/>**infos**：可选信息  <br/>termination 与 truncation 不能合并 |
| robomimic | 统一 HDF5  <br/>根 data/demo_0、demo_1…  <br/>可包含低维或图像观察  <br/>根 metadata 保存环境信息 | 一条 demonstration trajectory | **actions**：动作序列  <br/>**obs/\***：当前观察  <br/>**next_obs/\***：下一观察  <br/>**rewards**：奖励  <br/>**dones**：结束标记  <br/>**states**：模拟器状态  <br/>**num_samples**：轨迹步数  <br/>**env_args / model_file**：环境元数据 |
| Open X-Embodiment | 多个机器人来源数据集  <br/>统一 TFDS / RLDS shard  <br/>保留 dataset_name 和来源 metadata | Episode  <br/>内部是 steps 序列 | **steps.observation**：图像 / 本体状态  <br/>**action**：机器人动作  <br/>**reward / discount**：强化学习信号  <br/>**is_first / is_last / is_terminal**：边界语义  <br/>**language_instruction**：任务文本  <br/>**episode_metadata**：来源  <br/>统一维数不等于统一物理语义 |
| BridgeData V2 | RLDS / TFRecord  <br/>或原始 trajectory 文件  <br/>多视角图片、状态、动作和语言 | 一个任务 demonstration episode | **observation.images**：多摄像头帧  <br/>**state / proprio**：机器人状态  <br/>**action**：末端位姿 / 夹爪控制  <br/>**language_instruction**：任务文本  <br/>**step flags**：序列边界  <br/>需固定相机名、控制频率、动作坐标系和 absolute / delta 语义 |
| DROID | 训练版：RLDS  <br/>Raw：metadata JSON  <br/>Raw：trajectory.h5  <br/>Raw：多个 MP4 / SVO 相机录像 | 一个机器人操作 episode | **observation**：gripper、joint / cartesian state、相机图像  <br/>**action**：7 维机器人动作  <br/>**reward / discount**：训练信号  <br/>**is_first / is_last / is_terminal**：边界  <br/>**language_instruction\***：最多多条语言描述  <br/>**episode_metadata**：原始路径  <br/>Raw 版还需对齐视频与低维轨迹 |
| RLBench | task / variation / episode 目录  <br/>低维 observation pickle  <br/>多相机 RGB / depth / mask  <br/>自然语言 variation descriptions | 一个任务 variation 下的 demonstration episode | **joint_positions / velocities**：关节状态  <br/>**gripper state**：夹爪状态  <br/>**end-effector pose**：末端位姿  <br/>**camera observations**：多视角视觉  <br/>**variation_number**：任务变体  <br/>**description**：语言任务  <br/>相机标定、深度编码和 mask ID 是解码关键 |
| LIBERO / CALVIN | LIBERO：每任务 HDF5 + BDDL / 语言定义  <br/>CALVIN：逐 transition NPZ + 语言 annotation  <br/>均有 train / validation 组织 | LIBERO：demonstration episode  <br/>CALVIN：transition 或按任务区间重建的 sequence | **RGB / depth observation**：视觉输入  <br/>**robot / proprio state**：机器人状态  <br/>**action**：动作  <br/>**done / boundary**：序列边界  <br/>**language instruction**：任务文本  <br/>**LIBERO**：task / demo / state  <br/>**CALVIN**：rgb_static、rgb_gripper、robot_obs、scene_obs、rel_actions  <br/>训练前必须统一动作坐标系 |

## （五）统一入湖时的推荐主键

| 数据形态 | 建议一级样本主键 | 建议保留的关联键 |
|-|-|-|
| 文本 | document_id | source、URL、crawl/release、shard、record/line offset |
| 图片 | image_id | asset_uri、annotation_id、category_id、caption/keypoint/relationship ID |
| 视频 | video_id 或 clip_id | source_video_id、start/end、class_id、group_id、split/version |
| 机器人 | episode_id | step_index、task_id、robot/embodiment、camera_id、timestamp、action_space_version |

原则上不要把“文件”直接等同于“训练样本”：一个 WET 文件包含大量网页 record，一个 COCO JSON 包含大量 annotation，一个长视频可以切出多个 clip，一个机器人 HDF5 又包含多个 episode 和 transition。文件级校验通过后，仍需按上述样本主键逐条完成数据级校验。
