# 机器人轨迹过滤与去重

[← 返回 Wiki 首页](Home)

# 阅读前先看：零基础概念解释

机器人训练数据和普通表格最大的区别是：**一条样本通常不是一个静态值，而是一段随时间变化的交互过程。**机器人在每个时刻看到环境和自身状态，发出动作，环境随后变化。去重时既要比较“走过了什么路径”，也要比较“用了什么动作、花了多长时间、任务结果是什么”。

最重要的边界是：**两次示范完成同一个任务，不等于两条数据重复。**不同操作者、不同路径、不同速度、不同失败与恢复过程通常都具有训练价值。本文只自动删除重复导入和状态—动作序列几乎相同的 rollout。

## 先用一个例子串起完整流程

假设数据集中有四条“机械臂抓取杯子”的记录。A 是操作员第一次遥操作的成功轨迹；B 是 A 被重复导入后重新保存的版本，时间戳从绝对时间改成了相对时间；C 也成功抓到杯子，但绕开障碍物走了另一条路径；D 中途碰撞并由人工接管恢复。

1. 把每一行读取成一个 episode，检查 timestamps、states 和 actions 的形状、长度、有限值与时间顺序。
2. 把时间统一为从 0 秒开始，并按固定频率生成比较副本。原始数组仍然保留，不被覆盖。
3. 对重采样后的 states 和 actions 做量化，再连同任务、机器人类型、成功标签和维度计算 canonical episode hash。
4. A 与 B 若规范化后完全一致，会被判为 exact episode duplicate，并只保留一个 keeper。
5. C 虽然 task_id 相同，但路径和动作明显不同；它只能进入同任务候选 block，DTW 距离不会通过严格近重复阈值，因此继续保留。
6. D 的 outcome 与 A 不同，默认在 blocking 阶段就被隔离；碰撞和人工接管是训练标签，不会被当作普通脏数据静默删除。
7. 最终输出 kept、invalid、filtered、removed、候选 edges 和 summary，使每一次过滤或删除都可以追溯。

## 概念 1：Episode、Trajectory、Rollout 和 Demonstration

| 术语 | 通俗解释 | 使用时的重点 |
|-|-|-|
| Episode | 从一次交互开始到结束的完整样本边界 | 可以因成功、失败、超时、碰撞或人工停止而结束 |
| Trajectory | 状态、动作等变量沿时间排列形成的轨迹 | 强调序列本身和经过的路径 |
| Rollout | 让某个策略或操作者实际运行后产生的一次轨迹 | 强调“执行策略得到的数据” |
| Demonstration | 用于教机器人完成任务的一次示范 | 可能来自人类遥操作、脚本、专家策略或其他机器人 |

四个词在很多数据集中会混用。本文以 episode 作为 DataFrame 的一行和去重边界，以 trajectory 表示其中的时间序列；near-identical rollout 表示执行过程几乎相同的近重复样本。

## 概念 2：Observation、State 和 Action

**Observation** 是机器人在某个时刻能够观测到的信息，例如相机图像、深度图、触觉、关节编码器读数和语言指令。**State** 是用于描述系统当前状态的结构化数值，例如关节角、关节速度、夹爪开合、末端位置或物体位置。一个数据集可能把 state 作为 observation 的一部分，也可能提供仿真器中的完整真值 state。

**Action** 是机器人或控制器发出的命令，例如“第 3 个关节增加 0.02 弧度”“末端向前移动 1 厘米”或“夹爪闭合”。同一串数字在不同控制模式下含义可能完全不同：它可以是目标位置、速度、力矩，也可以是末端增量。因此，比较 actions 之前必须知道动作类型、单位和坐标系。

```text
时间 t0：state x0 ──执行 action a0──→ state x1
时间 t1：state x1 ──执行 action a1──→ state x2
时间 t2：state x2 ──执行 action a2──→ state x3
```

这也解释了为什么 actions 的长度可能是 `T` 或 `T - 1`。若 states 保存了初始状态和每次动作后的状态，T 个 state 之间只有 T - 1 次转移；有些记录系统则在每个时间戳都保存当时发出的 action，于是两者长度都是 T。当前代码接受这两种形式，但数据集必须明确自己的定义。

## 概念 3：Timestamp、控制频率和多传感器同步

**Timestamp** 表示每个数据点发生的时间。相邻 timestamp 的差值是时间步长；其倒数可以近似理解为采样或控制频率。例如每 0.1 秒记录一次，大约是 10 Hz。

真实机器人不一定严格每 0.1 秒记录一次。操作系统调度、网络和传感器会产生 **jitter**，也就是时间间隔抖动；相机可能是 30 Hz，控制器是 100 Hz，力传感器又是 500 Hz。多传感器同步不是“数组长度相同”这么简单，而是要判断各路时间范围是否重叠、最近时间差多大、是否缺帧。

当前单机实现要求主 timestamps 是一维、至少两个值、全部有限且严格递增；时间倒退、重复或 NaN 会进入 invalid。随后用 `relative_time = timestamps - timestamps[0]` 转成相对 episode 起点的秒，避免绝对时钟不同影响比较。

## 概念 4：Embodiment、Schema、单位和坐标系

**Embodiment** 指机器人的具体“身体形态与控制能力”，包括机械结构、关节数量、夹爪、传感器和控制接口。两个机器人都在做抓取，也不意味着它们的 state/action 数组可以逐维比较。

**Schema** 是每一维数据的说明书。它应该回答：这一维叫什么、单位是什么、在哪个坐标系下、表示位置还是速度、动作采用什么控制模式。例如数值 `1.0` 可能表示 1 米、1 厘米、1 弧度或归一化控制量；没有 schema 时，数值相近没有可靠含义。

| 容易混淆的内容 | 为什么不能直接比较 | 正确处理 |
|-|-|-|
| 度与弧度 | 同一角度的数值不同 | 按版本化规则统一单位 |
| 米与厘米 | 数值相差 100 倍 | 统一长度单位并保存转换表 |
| 基座坐标与相机坐标 | 原点和轴方向不同 | 只有已知外参时才转换 |
| 不同关节顺序 | 数组第 i 维含义不同 | 按 schema 重排或隔离比较 |
| 四元数 q 与 -q | 数值符号相反但表示同一旋转 | 归一化并采用符号等价的距离 |

当前代码把 embodiment、task、success、state/action 维度、重采样参数和量化参数放入 schema fingerprint。它还没有实现通用的单位和坐标转换，因此不同来源只有在调用方已经保证数值语义一致时才适合做数值近重复比较。

## 概念 5：Success、Termination、Truncation、Failure 和人工接管

**Success** 表示任务目标是否完成。**Termination** 表示 episode 因环境定义的终止条件结束，例如成功、碰撞或进入失败状态。**Truncation** 表示因外部限制停止，例如达到最大步数或录制时间，并不一定代表任务失败。

Failure episode、碰撞、急停、人工接管和恢复动作不是天然的脏数据。它们可能用于安全策略、reward model、失败预测和恢复行为训练。本文把无法解释的结构或数值记为 INVALID，把不符合当前训练 profile 的样本记为 FILTERED，把仍保留但需要说明的失败或安全事件记为 ANNOTATED。

成功与失败轨迹即使 state/action 很接近，也不应自动互相删除。当前 blocking key 和 canonical hash 都包含 success，因此 outcome 不同的 episode 默认隔离。

## 概念 6：为什么需要重采样和插值

两次执行同一动作可能速度不同、记录频率不同。A 每秒记录 10 次，B 每秒记录 20 次，直接按数组下标比较会把不同真实时间的位置放在一起。**Resampling** 是先建立统一时间网格，再估计每个网格时刻的数值。

当前实现的步骤是：

1. 把 timestamps 转成从 0 开始的相对时间。
2. 根据 `resample_hz` 和 duration 计算目标步数，并受 `max_resample_steps` 限制。
3. 在 0 到 duration 之间生成均匀的 target_time。
4. 对每个 state 和 action 数值维度做线性插值。
5. 得到只用于比较的 resampled_states 和 resampled_actions；原始序列仍保留。

**插值不是无条件正确。**连续位置和速度通常可以线性插值；夹爪开关、模式 ID 等离散动作更适合最近邻或保持前值；角度跨越正负边界要用周期感知插值。当前代码把所有数值 state/action 都按线性方式处理，因此包含离散动作或周期变量的数据需要先在上游转换，或扩展字段级插值策略。

## 概念 7：Canonical Episode Hash 和浮点量化

机器人数据通常是浮点数组。同一个值经过保存、加载或不同硬件计算后，可能出现 `0.3000000` 与 `0.3000001` 这样的微小差异。如果直接对浮点 bytes 计算 SHA-256，它们会得到完全不同的 hash。

当前实现先按 `hash_quantization` 量化：

```text
quantized_value = round(original_value / quantization)

例如 quantization = 0.001：
1.0002 → 1000
0.9998 → 1000
```

随后对重采样并量化后的 states、actions，以及 schema 信息计算 SHA-256，得到 **episode_hash**。只有这些 canonical 内容完全相同，才判 EXACT_EPISODE_DUPLICATE。

量化解决的是“极小浮点表示差异”，不是一般相似度。它有格点边界：1.00049 与 1.00051 可能落在不同格子，而更远的两个值也可能因阈值设置过粗落在同一格子。因此 quantization 必须按单位、传感器噪声和误删风险校准；近重复仍需用轨迹距离复核。

## 概念 8：Blocking 和桶内两两候选

假设有 N 个 episode，全部两两执行 DTW 需要 `N × (N - 1) / 2` 次昂贵比较。**Blocking** 是先把只有可能相互比较的数据放入同一个 block，从而排除明显不可比的组合。

当前代码的 blocking key 包含：

- embodiment；
- task_id；
- success outcome；
- state 维度；
- action 维度。

只有 blocking key 完全相同的 episode 才进入近重复比较。每个 block 内生成**全部无序 pair**，不是只挑一个 anchor。例如 block 中有 A、B、C，会比较 `(A,B)`、`(A,C)` 和 `(B,C)`。

当前实现是 block 内完整两两展开，还没有使用文档后文提到的 descriptor 或 SimHash 做第二层近似分桶。因此超大 block 仍可能退化为接近 N²；生产使用时应监控 max_block_size，并按 scene、object、初始状态或目标状态继续细分。

## 概念 9：逐点距离、Duration Ratio 和 DTW

**Pointwise L1** 是把两条轨迹统一到相同数量的位置后，对对应 state/action 各维的绝对差求平均。它容易理解，但要求进度大致同步：一条轨迹稍快、另一条稍慢时，对应下标可能不是同一个动作阶段。

**DTW** 全称 Dynamic Time Warping，即动态时间规整。可以把两条轨迹想成两条可以局部拉伸的时间带。算法在“保持时间顺序”的前提下，允许 A 的一个时间点对应 B 的一个或多个邻近时间点，从而处理执行速度变化。

```text
轨迹 A：接近杯子 ── 接近杯子 ── 闭合夹爪 ── 抬起
轨迹 B：接近杯子 ── 闭合夹爪 ── 抬起

DTW 可以把 A 中两个较慢的“接近杯子”步骤
对齐到 B 中一个较快的“接近杯子”步骤。
```

当前代码先把 state 和 action 拼接，对每个维度按两条候选轨迹的标准差缩放，再用平均绝对差作为局部 cost。DTW 只能在 Sakoe-Chiba 风格窗口内移动，避免路径无限绕行；累计 cost 最后除以较长序列长度，得到 normalized dtw_cost。

**Duration ratio** 是较短时长除以较长时长。即使 DTW 能把一条很短的局部动作对齐到长轨迹，也不应轻易称为整段 near-identical rollout。因此当前判定同时要求：

```text
duration_ratio ≥ min_duration_ratio
并且
dtw_cost ≤ near_dtw_threshold
```

DTW 距离小只说明规范化后的 state/action 轨迹接近。它不能自动证明相机画面、语言指令、力觉、碰撞事件或真实任务结果相同；需要这些模态时应作为额外证据分别保存。

## 概念 10：同任务示范、近重复轨迹和多样性

| 关系 | 典型情况 | 默认处理 |
|-|-|-|
| Exact duplicate | 规范化、量化后的 state/action 与 schema 完全相同 | 保留一个 keeper，其余删除 |
| Near-identical rollout | 时长接近，DTW cost 很小，只存在轻微噪声或速度变化 | 严格阈值复核后删除或降权 |
| Repeated demonstration | 同一任务，但操作者、路径、速度或环境扰动不同 | 通常保留；需要时做配额或权重平衡 |
| Similar task | 语言、物体或场景类似，但不是同一次控制过程 | 只用于聚类、分层和覆盖分析 |
| Failure / recovery | 失败、碰撞、接管或恢复行为 | 单独标注并按训练目标保留 |

机器人学习依赖多样性。如果把“抓取杯子”的所有轨迹合成一簇只留一条，模型会失去不同初始位置、不同路径、纠错和失败恢复的经验。去重的目标是移除重复存储，不是让每个任务只剩一个标准答案。

## 概念 11：Direct、Graph 和 Keeper

**Direct 模式**按确定性 keeper 顺序处理已验证的 pair：如果较优记录已经保留，和它直接匹配的较差记录可以删除。每次删除都指向直接提供证据的 matched episode。

**Graph 模式**把通过阈值的 pair 当作边，连通的 episode 组成 component，再从 component 中选择一个 keeper。它会产生传递关系：A 与 B 接近、B 与 C 接近时，即使 A 与 C 没有直接通过阈值，也可能进入同一 component。因此 graph 模式更激进，审计中必须同时记录直接 matched_sample_id 和最终 kept_sample_id。

**Keeper** 是重复组中最终保留的代表样本。当前代码优先 test、validation，再到 train；随后优先 annotation 更少、输入顺序更早、sample_id 更稳定的记录。理论文档还建议把许可、来源、schema 完整度和传感器质量加入 keeper 规则，生产使用时应显式配置并版本化。

## 小结：这些概念在流水线中的位置

```text
一行 DataFrame = 一个 episode
→ 校验 timestamps / states / actions 的形状、长度和有限值
→ 相对时间 + 固定频率重采样
→ 质量指标与 INVALID / FILTERED / ANNOTATED 分类
→ 量化 states/actions + schema → episode_hash 精确去重
→ embodiment / task / success / 维度 blocking
→ block 内生成全部无序 episode pair
→ state + action 的 pointwise L1 / DTW + duration ratio 复核
→ direct 或 graph 决策
→ keeper / removed / edges / summary 审计
```

读后文时可以始终追问三件事：**正在比较什么数组、这些数组是否具有相同语义、相似证据是否足以支持删除。**只有三者都明确，机器人轨迹去重才不会误删本来有价值的行为多样性。

本文定义机器人 episode/trajectory 训练数据在单机 DataFrame 场景下的过滤、重复导入检测、近乎逐帧相同轨迹识别、覆盖度控制与审计。Robot 数据的多次示范通常有训练价值；默认只硬删除重复导入和几乎相同的 rollout，不把“同一任务”直接等同于重复。

# 1. 目标与重复层级

| 层级 | 例子 | 默认决策 |
|-|-|-|
| Exact file/import duplicate | 同一 episode 被重复导入，或不同容器保存相同规范化数组 | 自动删除 |
| Near-identical rollout | 只发生时间重采样、极小数值噪声或无意义切片差异 | 严格复核后删除或降权 |
| Repeated demonstration | 同一任务、不同操作者/路径/环境扰动 | 通常保留；可按簇限额或权重平衡 |
| Similar task | 语言、场景或物体相似但轨迹不同 | 只用于分层、采样和覆盖分析 |
| Failure/safety episode | 碰撞、失败、人工接管、恢复行为 | 不默认过滤；单独标注，服务安全、reward 与鲁棒性训练 |

# 2. 统一 episode 输入契约

一行 DataFrame 表示一个 episode。大数组可内联，也可通过本地路径引用；首版优先支持 NumPy 数组和 NPZ/Parquet 可加载引用。

| 字段 | 要求 | 说明 |
|-|-|-|
| sample_id | 必填且唯一 | 稳定 episode ID |
| timestamps | 必填 | 长度 T，单位和时钟来源必须明确 |
| states | 推荐 | T×Ds；关节、末端位姿等，schema 描述每一维 |
| actions | 必填 | T×Da 或 T-1×Da；动作语义、单位和坐标系必须明确 |
| observations | 可选 | 相机、深度、力/触觉等 URI 或数组及各自时间戳 |
| instruction/task | 推荐 | 语言指令和规范化 task_id 分开保存 |
| embodiment/scene | 推荐 | robot、控制频率、对象、场景、初始/目标状态 |
| success/termination | 推荐 | 成功、失败、超时、人工接管、碰撞等原始标签 |
| split/source/license | 推荐 | 污染检查、keeper 与许可 |

# 3. 单机完整流程

```text
load_episode_dataframe
→ validate_schema_batch
→ normalize_episode_batch
→ compute_episode_metrics
→ apply_filter_and_annotation_rules
→ split_exact_duplicates
→ metadata_blocking
→ compute_trajectory_descriptors
→ generate_pairwise_candidates_within_blocks
→ verify_with_resampled_distance / DTW
→ hard dedup or diversity balancing decision
→ choose_keeper
→ assemble kept / filtered / removed / edges / clusters / summary
```

# 4. 步骤 1：结构与同步校验

| 检查 | 算法 | 处理 |
|-|-|-|
| 数组结构 | 维度、dtype、长度与 schema 一致；检测 NaN/Inf | 无法解释的数据过滤 |
| 时间戳 | 有限、严格或非严格单调；重复率、间隔中位数和抖动 | 轻微重复可规范化；倒退或严重异常过滤 |
| 多传感器同步 | 每路时间范围重叠率、最近邻时间差、缺帧率 | 按任务阈值过滤或标注 |
| episode 边界 | 非空、最小步数、最大时长、终止标记位置 | 异常边界过滤 |
| schema 元数据 | 每个维度的名称、单位、坐标系、动作类型和 embodiment | 缺失时不得跨来源做数值近重复 |

# 5. 步骤 2：规范化

1. 时间统一为相对 episode 起点的秒；保留原始时间戳。
2. 按 schema 转换状态和动作的单位；角度统一弧度，长度统一米，但必须保留转换表和版本。
3. 只有在已知外参和坐标语义时才转换坐标系；未知时按来源/embodiment 隔离比较。
4. 去重比较副本按固定频率重采样：连续量线性插值，离散量最近邻或保持前值；原始序列不覆盖。
5. 对周期角使用 wrap-aware difference；四元数先归一化并处理 q 与 -q 等价。
6. 数值 hash 前按配置量化，浮点 NaN 表示、字节序、shape、dtype 和 schema fingerprint 一起进入 canonical bytes。

# 6. 步骤 3：过滤、异常与标注

| 维度 | 指标 | 默认语义 |
|-|-|-|
| 物理边界 | joint/state/action 是否超出 schema limit | 明显非法值过滤；边界值保留指标 |
| 连续性 | 速度、加速度、jerk 的稳健分位数和异常跳变数 | 传感器跳变过滤；真实冲击需结合事件标签 |
| 控制饱和 | 动作位于上下限的连续比例 | 标注 SATURATION；不默认删除 |
| 卡死 | 连续窗口内状态变化与动作变化都低于阈值 | 长时间卡死可过滤或截断 |
| 碰撞/安全 | 事件、力矩/力阈值、急停 | 单独标注；安全训练 profile 可保留 |
| 人工接管 | 接管区间和比例 | 单独标注；不得当普通失败静默删除 |
| 任务结果 | success、termination、goal distance | 成功/失败分别统计；是否过滤由训练目标决定 |
| 视觉/音频质量 | 复用 Image/Video 指标 | 按 observation 路配置，不覆盖轨迹结论 |

实现区分 INVALID、FILTERED 和 ANNOTATED。INVALID 表示 schema 或数值不可解释；FILTERED 表示不符合当前训练 profile；ANNOTATED 表示仍保留但带有失败、安全或质量标签。

# 7. 步骤 4：精确去重

第一层按 source file hash、episode_id、session_id 和切片范围识别重复导入。第二层按 canonical episode hash 比较规范化后的 timestamps、states、actions、任务结果（如 success/failure）、有效 observation 引用及 schema fingerprint。canonical hash 相同可判 EXACT_EPISODE_DUPLICATE；如果配置选择不包含视觉数据，必须把 similarity_scope 明确记为 state_action_only。任务结果不同的 episode 不得仅因状态动作相同而互相删除。

# 8. 步骤 5：候选分桶

近似轨迹只在可比较的 block 内生成候选。默认 blocking key 包含 embodiment、state/action schema、task_id 和 outcome class（如 success/failure），以及可选 scene/object/initial-goal bucket。缺少 schema 或单位时禁止跨来源比较；结果类别不同的轨迹默认隔离，避免把失败、安全或恢复样本当作成功示范的重复项。

单机首版为每条重采样轨迹计算 descriptor：步数/时长、起止状态、状态与动作的均值/标准差/分位数、路径长度、动作能量和低频下采样向量。descriptor 可用量化 key 或随机投影 SimHash 分桶。每个 block/bucket 内生成全部无序 pair，跨 bucket 合并。

超大 block 不能直接无界展开。必须报告 max_block_size，并支持按 scene、initial/goal state 继续细分；若仍超限，进入 REVIEW 或显式的 approximate candidate policy，不能静默丢弃候选。

# 9. 步骤 6：轨迹复核

| 证据 | 算法 | 说明 |
|-|-|-|
| 同长度距离 | 重采样后逐步加权 L1/L2；按维度 scale 归一化 | 适合只有微小噪声的近重复 |
| 时间对齐 | 带 Sakoe-Chiba window 的 DTW | 允许执行速度变化；输出 normalized cost 与 path length |
| 路径几何 | 末端轨迹 Fréchet distance 或路径覆盖距离 | 关注空间路径而非时间速度 |
| 动作一致性 | 动作序列 DTW/余弦距离、符号一致率 | 防止状态相近但控制策略不同被误删 |
| 视觉一致性 | 关键帧 pHash/embedding 序列，可选 | 多模态高风险复核；分数单独保存 |
| 语言与任务 | task_id 精确一致；instruction embedding 只作辅助 | 同义指令不证明 rollout 重复 |

只有 state、action、时间/路径和必要 observation 证据同时满足配置阈值，才判 NEAR_IDENTICAL_ROLLOUT。仅任务相同或 descriptor 相似时进入 diversity cluster，不执行硬删除。

# 10. 决策、keeper 与覆盖度

硬去重 keeper 优先级：评测 split；许可和来源可信度；schema/校准完整；传感器同步更好；缺帧更少；任务标签完整；成功或失败状态符合目标 profile；最后按 ordinal、sample_id 稳定打破平局。

Repeated demonstration 使用每簇限额、来源/操作者/场景分层配额或 sample_weight，不默认“一簇一条”。失败、恢复和安全事件单独设最低保留配额。任何平衡策略都输出原始簇大小、保留数量和权重，避免把数据分布变化隐藏在去重结果里。

# 11. 输出与审计

| 产物 | 关键字段 |
|-|-|
| kept | 原 episode 引用、schema fingerprint、指标、标签、sample_weight |
| invalid/filtered | 完整原记录、全部指标、reasons、profile |
| removed | removed/matched/kept ID、scope、hash 或轨迹距离、阈值、完整原记录 |
| edges | 候选 pair、blocking evidence、descriptor/DTW/Fréchet/action/visual 分数、verified |
| clusters | hard_duplicate_cluster 与 diversity_cluster 分开；配额和权重 |
| summary | episode/step/hour 数量对账、成功失败分布、过滤原因、候选与 block 统计、覆盖变化 |

# 12. 配置与阈值校准

配置包含字段映射、schema、单位与坐标转换、重采样频率、物理边界、同步/缺帧/卡死阈值、canonical hash 范围、blocking key、descriptor、DTW window 和各路距离权重、hard dedup gate、diversity quota、keeper 与 profile。

校准样本必须覆盖重复导入、不同切片、时间重采样、轻微噪声、同任务不同路径、不同操作者、成功与失败、接管与恢复。分别报告 hard-dedup pair precision/recall、误删示范数、每任务/场景/操作者覆盖率、成功失败比例变化和下游训练影响。

# 13. 单机代码组织与验收

```text
pipeline/examples/dedup/robot/
├── models.py
├── core.py
├── local_trajectory.py
└── README.md
```

验收至少覆盖：时间戳倒退；NaN/Inf；单位和坐标不一致隔离；四元数符号等价；重复导入；量化后的 exact duplicate；三成员 bucket 两两候选；DTW 速度变化；同任务不同路径不被硬删；失败/接管保留 profile；稳定 keeper；episode、step 和总时长对账。

# 14. 参考资料

- [Open X-Embodiment](https://arxiv.org/abs/2310.08864)：跨机器人数据标准化与多 embodiment 训练。
- [DROID](https://arxiv.org/abs/2403.12945)：真实场景机器人示范与多样性。
- [多模态过滤与去重总览](Deduplication-Overview)。
