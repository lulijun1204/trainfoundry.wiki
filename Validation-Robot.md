# 机器人轨迹校验：HDF5、Episode 与 Minari

[← 返回 Wiki 首页](Home)

机器人数据把观测、动作、奖励和终止信号按时间组织起来。单个数值都合法，时间轴错一位仍会让模型学到错误因果关系。

本篇以 Minari D4RL PointMaze 为例，对应 pipeline/examples/data_processing/minari_pointmaze/。

# 0. 先用一个迷宫游戏理解 Robot 数据

这里的 Robot 数据并不是一堆机器人照片，也不一定来自真实机械臂。本例 PointMaze 是一个二维迷宫环境：可以把机器人想象成迷宫中的一个小圆点。它能看到自己在哪里、目标在哪里，然后发出二维控制命令，尝试一步步移动到目标位置。

```text
起点 ●  ── 机器人连续执行动作 ──→  目标 ★

每一步都记录：
执行动作前看到了什么
采取了什么动作
动作后得到了多少奖励
是否到达终点或因时间限制停止
```

**Minari 保存的是已经发生过的交互记录。**训练时模型通常不会重新进入环境采集数据，而是阅读这些历史轨迹，学习“在某种状态下采取什么动作，更可能走向目标”。这类训练方式叫离线强化学习。

## 0.1 最先要认识的六个词

| 概念 | 小白理解 | PointMaze 中的例子 |
|-|-|-|
| **observation** | 机器人在某个时刻看到的状态 | 当前位置、速度、已经到达的位置和目标位置 |
| **action** | 机器人根据当前状态发出的控制命令 | 一个二维 float32 向量，每维在 [-1, 1] 范围内 |
| **reward** | 环境对这一步结果给出的分数 | 稀疏奖励中，未成功通常为 0，成功为 1 |
| **transition** | 机器人执行一次动作所形成的一次状态变化 | 旧状态 + 动作 → 奖励 + 新状态 |
| **episode** | 机器人从一次尝试开始到结束的完整过程 | 从迷宫起点出发，直到到达目标或超过时间限制 |
| **step** | episode 中的一步，通常对应一个 transition | 第 0 步、第 1 步、第 2 步…… |

文本数据中的一行通常可以独立理解，但 Robot 数据中的一步不能脱离前后时间关系。把 action 和错误的 observation 配在一起，就像把“向右转”错误地配到另一个路口，数值看起来都合法，含义却已经错了。

## 0.2 一次 transition 到底记录什么

假设机器人当前在位置 `[1.0, 1.5]`，目标在 `[3.0, 4.0]`。下面只是帮助理解的数据示意，不代表 action 数值等于实际位移。

| 时间顺序 | 示例值 | 含义 |
|-|-|-|
| `observation[t]` | 当前位置约为 [1.0, 1.5] | 执行动作之前的状态 |
| `action[t]` | [0.2, -0.1] | 在当前状态下发出的二维控制命令 |
| `reward[t]` | 0 | 执行这次动作后仍未成功到达目标 |
| `observation[t+1]` | 当前位置约为 [1.1, 1.45] | 环境执行动作后产生的新状态 |
| `terminated[t]` | false | 任务没有因为真正成功或失败而结束 |
| `truncated[t]` | false | 任务也没有因为时间上限等外部条件而停止 |

因此，一条 transition 不是同一时刻的一排字段，而是一小段因果过程：机器人先看到 `observation[t]`，再执行 `action[t]`，环境随后返回 `reward[t]`、结束信号和 `observation[t+1]`。

## 0.3 episode 为什么是 T 个动作，却有 T+1 个 observation

假设一次尝试只执行 3 个动作，那么时间线是：

```text
初始状态 O0
  └── 执行动作 A0 → 得到奖励 R0 和新状态 O1
        └── 执行动作 A1 → 得到奖励 R1 和新状态 O2
              └── 执行动作 A2 → 得到奖励 R2 和最终状态 O3
```

| 数组 | 长度 | 为什么 |
|-|-|-|
| `observations` | 4，也就是 T+1 | 包含初始状态 O0，以及每次动作后的 O1、O2、O3 |
| `actions` | 3，也就是 T | 总共执行了 A0、A1、A2 三次动作 |
| `rewards` | 3，也就是 T | 每次动作执行后得到一个奖励 |
| `terminations/truncations` | 3，也就是 T | 每次动作执行后判断这次尝试是否结束 |

**T/T+1 校验是 Robot 数据最重要的基础校验之一。**如果 observations 也只有 T 条，程序就缺少最后一次动作对应的 next observation；如果数组整体错开一位，模型就会学习到错误的状态—动作—结果关系。

## 0.4 PointMaze 的 observation 为什么是一个 Dict

PointMaze 不只需要记录一串普通数字，它要把不同语义的状态分开保存。因此 observation 是一个字典结构：

| 字段 | 含义 | 为什么需要 |
|-|-|-|
| `observation` | 机器人自身状态 | 本例中包含位置和速度；前两维表示当前位置 |
| `achieved_goal` | 机器人当前实际到达的位置 | 应该与自身状态中的当前位置一致 |
| `desired_goal` | 希望机器人到达的目标位置 | 用于判断任务是否成功，并计算奖励 |

同一个事实可能在不同字段中重复表达，这是为了让通用的目标条件强化学习接口更方便使用。重复表达也意味着可以相互对账：例如 `achieved_goal` 应该等于 `observation` 的位置部分，否则说明字段错位或数据损坏。

## 0.5 数据在磁盘上怎样组织

```text
数据集目录/
├── metadata.json          # 数据集说明书
└── main_data.hdf5         # 真正的大型数组
    ├── episode_0/
    │   ├── observations/
    │   ├── actions
    │   ├── rewards
    │   ├── terminations
    │   └── truncations
    ├── episode_1/
    └── ...
```

`metadata.json`像包装盒上的说明书，记录数据集 ID、版本、episode 数量、step 数量和 space 等信息；`main_data.hdf5`像真正装货物的箱子，保存每个 episode 的数值数组。两者都能单独读取并不代表组合正确，所以还要检查它们描述的是不是同一份数据。

## 0.6 Step 01、Step 02 和后续标准化分别做什么

| 阶段 | 主要问题 | 输出 |
|-|-|-|
| **Step 01** | 文件是真的吗、完整吗、安全吗？JSON 和 HDF5 能否读取？HDF5 内部数组是否存在底层损坏？ | 文件级校验结果，不改变原始文件 |
| **Step 02** | episode 的字段和时间轴正确吗？  <br/>shape、dtype、数值范围、结束信号和 PointMaze 语义是否一致？ | 数据级校验结果，不产生新 DatasetVersion |
| **clean + format** | 是否需要过滤坏 episode、统一 schema、调整 dtype，或写成统一训练格式？ | 新的数据版本，不能覆盖原始数据 |

**一句话记忆：**Robot 数据不是一堆互相独立的行，而是许多“尝试过程”；每次尝试由按时间排列的 transition 构成。文件级校验确认箱子没有坏，数据级校验确认每一步的因果关系没有错。

# 1. 从 episode 和 transition 开始

```text
observation[t] + action[t]
          ↓ 环境执行动作
reward[t] + terminated[t]/truncated[t] + observation[t+1]
```

**transition**是一次状态转移；**episode**是从开始到结束的一串 transition。如果 episode 有 T 个动作，就有 T 个 reward 和 boundary flag，但有 T+1 个 observation：初始状态一个，每个动作后又产生一个 next observation。

# 2. HDF5 和 Minari 是什么

| 概念 | 含义 | 本例中的表现 |
|-|-|-|
| HDF5 | 适合大型数值数组的层级容器格式，像“目录 + 数组” | 根目录下有 episode_0、episode_1… |
| Group | HDF5 内的目录节点 | episode_N、observations、infos |
| Dataset | 带 shape 和 dtype 的多维数组 | actions、rewards、achieved_goal |
| Attribute | 附着在文件/group 上的小型元数据 | total_steps、space JSON、reward 统计 |
| Chunk | HDF5 内部的分块存储单元 | 决定局部读取和压缩粒度，不是训练 batch |
| Minari | Farama 的离线强化学习数据集标准 | 规定 episode 字段、Gymnasium spaces 和 T/T+1 关系 |

## 2.1 HDF5 到底是什么

HDF5 是一种专门保存大量数值数组的二进制文件格式，常见扩展名是 `.hdf5` 或 `.h5`。可以先把它理解成：**一个文件里面同时拥有“文件夹结构”和“NumPy 数组”**。

普通目录需要用很多文件保存不同数组；HDF5 可以把这些目录和数组都装进一个文件中。因此磁盘上虽然只有一个 `main_data.hdf5`，打开它以后却能像浏览目录一样访问不同 episode 和字段。

```text
main_data.hdf5
├── episode_0                  # Group，类似文件夹
│   ├── observations           # Group
│   │   ├── observation        # Dataset，真正的数组
│   │   ├── achieved_goal      # Dataset
│   │   └── desired_goal       # Dataset
│   ├── actions                # Dataset
│   ├── rewards                # Dataset
│   ├── terminations           # Dataset
│   └── truncations            # Dataset
├── episode_1
└── episode_2
```

### 2.1.1 File、Group、Dataset、Attribute 和 Chunk

| HDF5 概念 | 可以类比成 | 在 Minari 中的例子 |
|-|-|-|
| **File** | 整个文件柜 | `main_data.hdf5`，是操作系统看到的一个文件 |
| **Group** | 文件柜中的文件夹 | `episode_0`、`observations` |
| **Dataset** | 文件夹中的数值表格或数组 | `actions`、`rewards`，带有 shape 和 dtype |
| **Attribute** | 贴在文件或文件夹上的小标签 | `total_steps`、episode ID、统计值等小型元数据 |
| **Chunk** | 大数组在磁盘上的小分块 | 让程序可以读取一部分数组并支持压缩；它不是模型训练的 batch |

**注意 Dataset 这个词的两种含义。**TrainFoundry 中的 Dataset 表示整个逻辑训练数据集；HDF5 中的 Dataset 只是一个数组对象。例如 `episode_0/actions` 是 HDF5 Dataset，但它并不是一整个 TrainFoundry Dataset。

### 2.1.2 shape 和 dtype 在说什么

假设 `episode_0/actions` 的信息是：

```text
shape = (500, 2)
dtype = float32
```

这表示该 episode 有 500 个动作，每个动作由 2 个数字组成，每个数字使用 float32 存储。HDF5 不只保存数值，还明确保存数组维度和数据类型，所以读取程序能够判断 action 是否符合 Gymnasium space。

### 2.1.3 为什么不全部写成 JSON

| 能力 | JSON | HDF5 |
|-|-|-|
| 主要适合 | 少量、便于人阅读的结构化信息 | 大规模、多维数值数组 |
| 数值存储 | 数字以文本形式保存，体积较大、解析较慢 | 以二进制 dtype 保存，更紧凑 |
| 局部读取 | 通常需要解析较大范围的文本 | 可以只读取某个 episode、数组切片或 chunk |
| shape/dtype | 需要额外约定 | 数组对象本身就带有 shape 和 dtype |

因此 Minari 使用 `metadata.json` 保存适合阅读和发现的数据集说明，用 `main_data.hdf5` 保存真正的大型 observation、action 和 reward 数组。

### 2.1.4 Python 如何读取 HDF5

```python
import h5py

with h5py.File("main_data.hdf5", "r") as file:
    actions = file["episode_0/actions"]
    print(actions.shape)
    print(actions.dtype)
    first_action = actions[0]
```

`file["episode_0/actions"]`看起来像访问文件路径，得到的却是一个数组对象。读取 `actions[0]` 时只取第一个动作，并不需要先把整份 HDF5 文件全部装入内存。

### 2.1.5 HDF5 不是数据库，也不是压缩包

HDF5 有目录结构，但它不是 MySQL 或 SQLite：不能用 SQL 查询，也不适合多人同时修改。它也不是 ZIP/RAR：重点不是装任意文件，而是高效组织带 shape、dtype 的数值数组。它更接近“带目录结构的二进制 NumPy 数组文件”。

**为什么文件级校验要完整读取数组？**能够打开 HDF5 并看到目录，只能证明文件头和对象索引基本可读；某个底层 chunk 仍可能损坏。校验代码会遍历 Dataset，并逐块读取实际数据，把潜伏在数组内容中的损坏提前暴露出来。

外部的 metadata.json 便于目录级发现，main_data.hdf5 保存真实数组和根属性。两份描述必须对账，否则可能是 metadata 与数据文件来自不同下载版本。

# 3. Step 01：文件级校验

| 步骤 | 为什么 | 调用 | 输入 → 输出 |
|-|-|-|-|
| 普通文件与 symlink | 避免路径被替换到数据根外或读取不受控对象 | `Path.is_file/is_symlink`、`stat.S_ISREG` | 路径 → 安全文件或 UNSAFE_FILE_TYPE |
| SHA-256 与 magic | 记录字节身份，并证明真实格式是 HDF5 | `hashlib.sha256`；要求 8-byte HDF5 signature | 文件 → digest + format verdict |
| 严格 JSON | metadata 必须可重复解释 | `read_text(encoding="utf-8")` + `json.loads` | metadata dict 或解析错误 |
| 打开 HDF5 | 让 HDF5 库验证 superblock 和对象结构 | `h5py.File(path, "r")` | 只读 container |
| 禁止 soft/external link | soft link 可指向容器中另一位置；external link 可偷偷依赖另一 HDF5 文件，搬运后失效或越出数据边界 | `group.get(name, getlink=True)`，识别 `h5py.SoftLink/ExternalLink` | 自包含文件或 link issue |
| 完整读取 dataset | 只列目录不能发现底层 chunk 损坏 | `visititems`；chunked dataset 用 `iter_chunks()` 逐块读取 | dataset_count、logical_bytes、shape/dtype 画像 |
| metadata 对账 | 证明 JSON 和 HDF5 描述同一数据集 | 比较 total episodes/steps、space JSON、版本与 dataset id | 一致或 METADATA_MISMATCH |

**Fletcher32 是什么？**它是 HDF5 可选的 chunk checksum，用于发现 chunk 字节损坏。当前数据未启用时只记录 `dataset.fletcher32 == False`，不能据此判坏；因为文件仍可通过完整读取和外部 SHA-256 建立证据。

# 4. Gymnasium space 为什么重要

space 是环境对 observation/action 的类型合同。PointMaze action 是 float32、shape [2]、每维范围 [-1,1]；observation 是 Dict，包含 achieved_goal、desired_goal 和 observation。一个数组虽然能读取，但 shape 或 dtype 错了，模型网络和环境接口就无法稳定对接。

代码先 `json.loads` 读取 space，再递归核对 Dict key；Box leaf 用 NumPy 比较 `shape[1:]`、`np.dtype` 和上下界。`np.isfinite` 检查 NaN/Inf，因为它们会污染 loss，并经梯度传播扩散。

# 5. Step 02：episode 时间轴校验

| 检查 | 原因 | 实现 |
|-|-|-|
| episode 名称/id | 防止重复、覆盖或不可追踪轨迹 | 正则 `episode_(\d+)` 与 attr id 对比 |
| 必需字段 | 缺 action/reward 等就无法构造 transition | 检查 observations/actions/rewards/terminations/truncations |
| T/T+1 | 错一位会把 action 与错误的状态或 reward 配对 | 所有 action leaf 长度相同为 T；obs/info 必须 T+1；reward/flags 必须 T |
| boundary | episode 只能在最后一步结束；中途 boundary 会把两段轨迹错误拼接 | `np.any(flags[:-1])`；末步 terminated 与 truncated 恰好一个为 true |
| 汇总属性 | 快速索引字段不能与真实数组矛盾 | 重算 total_steps 和 reward min/max/mean/std/sum；可选缓存全缺不判坏 |
| 精确重复 | 重复轨迹改变数据分布和有效样本权重 | 按有序 leaf、dtype、shape、连续 bytes 更新 SHA-256 |

# 6. terminated 与 truncated 为什么必须区分

**terminated**表示任务在环境语义上结束，例如到达目标；**truncated**表示被时间上限或外部条件截断，任务本身未必结束。强化学习计算 target 时，terminated 通常不再 bootstrap，truncated 往往仍可使用 next state 估值。把二者合成一个 done 会产生错误训练目标。

# 7. PointMaze 任务语义校验

| 关系 | 为什么 | NumPy 实现 |
|-|-|-|
| achieved_goal == state 前两维 | 两处都代表机器人当前位置，矛盾说明字段错位 | `np.allclose(..., rtol=0, atol=1e-8)` |
| desired_goal == infos/goal | 观测和 info 应描述同一目标 | `np.allclose` |
| reward ∈ {0,1} | PointMaze 使用稀疏成功奖励 | `np.isin` |
| reward[t] == success[t+1] | reward 是执行 action[t] 后对 next state 的评价，不是执行前状态 | `np.array_equal(rewards.astype(bool), success[1:])` |

# 8. 内存与输出

实现逐 episode 读取：`np.asarray(dataset[()])`只把当前轨迹的 leaves 放入内存，处理完即进入下一条；全量扫描 1,000,000 transitions 不等于一次性加载全部。输出是 DataValidationSummary：有效/拒绝 episode、总 transition、长度和 return 分布、成功率、action 范围、重复数及 bounded issue samples。

# 9. 运行方式与边界

```bash
uv run python -m pipeline.examples.data_processing.minari_pointmaze.step_01_validate_file_format
uv run python -m pipeline.examples.data_processing.minari_pointmaze.step_02_validate_data
```

其他 robot 数据还可能需要时间戳单调性、相机/力传感器同步、控制频率、标定参数、机器人关节范围和 embodiment schema。这些是任务插件，不应硬编码成所有 Minari 数据都必须满足的规则。
