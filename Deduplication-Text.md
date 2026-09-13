# 文本过滤与去重

[← 返回 Wiki 首页](Home)

# 1. 本阶段目标与边界

本阶段只实现文本数据的归一化、质量过滤和近似去重。输入必须先通过文件有效性与数据有效性校验；本阶段改变样本内容表达或样本集合，因此输出新的 DatasetVersion，并以 FILTERED_FROM 记录版本血缘。图片、视频和 Robot 数据暂不进入本阶段。

实现提供三个执行引擎：local、Spark local 和 Ray local；提供两个去重算法：直接 Band 去重和参考 BigCode 的 Graph Dedup。执行引擎只决定任务怎样调度，算法参数、保留规则、输出 Schema 和随机种子保持一致，使六种组合可以在同一输入上做结果对账。

# 2. 统一处理顺序

```text
校验通过的 DatasetVersion
→ 读取并解析用户指定的文本列
→ 文本归一化
→ 质量指标计算与过滤
→ 精确去重
→ MinHash 指纹
→ LSH Band 候选召回
→ Direct Band 或 Graph Dedup
→ 产出保留数据、过滤数据、重复删除数据及相似关系
→ 物化新的 TRAINING_READY DatasetVersion
```

**归一化必须先于去重。**MinHash、精确摘要和相似度都基于归一化文本计算，避免 Unicode 表示、外围空白或已知数据源占位符造成伪差异。原始文本和来源定位仍保留，便于审计与回放。

过滤和去重使用不同的 decision_reason。质量不符合训练策略的记录进入 filtered_records；被另一条相似记录代表的记录进入 removed_duplicates。任何记录都不能被静默丢弃。

# 3. 输入契约与多格式兼容

算法不直接依赖 JSONL、Parquet、Lance 或 WARC 等物理格式。SourceAdapter 先把输入转换成 Arrow RecordBatch，去重算子再从用户指定的字段读取文本。所有非文本字段原样保留。

| 参数 | 示例 | 约定 |
|-|-|-|
| text_column | text / content / payload.body | 必填；支持普通列名和点分隔的嵌套字段路径；解析结果必须为 string |
| id_column | sample_id | 可选；未指定时用 source URI、分片和行位置生成稳定 sample_id |
| split_column | source_split | 可选；去重默认跨全部 split 执行，输出时保留原 split |
| quality_column | quality_score | 可选；用于重复簇代表样本选择 |
| source_columns | url, source_line | 可选；指定审计时重点展示的来源字段，但输出仍保留完整原记录 |

对于 WikiText 标准化后的 Lance，text_column 为 text；对于 Common Crawl WET，先由 WARC/WET SourceAdapter 提取 conversion 正文并标准化为结构化记录，再进入同一算子。输入缺列、字段为 null 或非字符串属于配置或数据错误，应记录错误并按策略终止或隔离。

# 4. 文本归一化

归一化由显式、可版本化的 NormalizationPolicy 控制。首版默认规则保持语义稳定，不默认执行 lowercase、NFKC、数字替换或标点删除。

| 规则 | 首版默认 | 说明 |
|-|-|-|
| Unicode | NFC | 合并规范等价表示；与现有 WikiText 标准化一致 |
| 记录边界空白 | strip | 删除正文首尾空白，不改正文内部结构 |
| 换行 | CRLF/CR 统一为 LF | 稳定跨平台摘要与 shingle |
| 数据源专用规则 | 插件化 | 例如 WikiText 的 @-@、@,@、@.@ 占位符恢复 |
| 连续空白折叠 | 关闭 | 代码、表格和格式敏感文本可能依赖空白 |
| 大小写折叠 | 关闭 | 按数据集和训练目标显式启用 |
| NFKC | 关闭 | 可能改变兼容字符语义，只作为可选规则 |

输出同时保留 original_text、normalized_text 或其不可变来源引用，并写入 normalization_fingerprint。后续重跑只有在规则、参数和实现版本均一致时才允许复用结果。

# 5. 文本过滤

过滤发生在归一化之后，先计算质量指标，再按 FilterPolicy 给出 KEEP、REJECT 或 REVIEW。首版采用可解释规则，不把语言模型打分作为硬依赖。

| 规则 | 指标或方法 | 首版行为 |
|-|-|-|
| 空文本 | normalized_text.strip() | REJECT；EMPTY_AFTER_NORMALIZATION |
| 长度 | character_count、word_count | 上下限由用户配置；过短或过长分别记录原因 |
| 字母数字比例 | alphanumeric_count / character_count | 低于阈值时 REJECT 或 REVIEW |
| 重复行 | 重复非空行比例 | 识别模板、导航和抓取噪声 |
| 重复 n-gram | 重复 word n-gram 比例 | 识别循环生成和关键词堆砌 |
| 语言 | language、confidence | 仅配置 detector 和目标语言时启用 |
| Common Crawl 噪声 | boilerplate、URL/菜单密度 | 作为来源插件，不强加给 WikiText |

filtered_records 必须保存完整原记录、normalized_text、全部指标、触发的 rule_id、阈值、decision 和规则版本。REVIEW 默认不自动删除，是否进入去重由策略控制。

# 6. MinHash 与 LSH 公共阶段

精确去重先对 normalized_text 计算 SHA-256，相同摘要只保留一条。其余文本切成 word n-gram shingles，再计算固定 seed 下的 MinHash signature。signature 分成 B 个 band，每个 band 有 R 行；只有相同 band_index 和 band_hash 的记录才成为候选。

首版基线参数为 num_perm=256、ngram_size=5、threshold=0.8、seed=42；参数全部可配置。BigCode/The Stack 使用过 256 permutations、5-gram 和 0.7 阈值，但该阈值针对代码语料，不能未经抽样校准直接作为自然语言默认值。B、R 可以由 threshold 自动求解，也允许显式指定，且必须满足 B × R 不超过 num_perm。

LSH 只负责候选召回，不对全量 N 条记录执行 N² 比较。当前实现会在每个 bucket 内展开全部无序 pair：大小为 m 的 bucket 生成 m × (m-1) / 2 条候选边；同一 pair 在多个 band 命中后合并为一条，并累计 band_hits。随后对候选边计算完整 MinHash signature 的相等位置比例，得到 estimated_jaccard；可选 exact_jaccard=true 时再读取双方 shingle 集合做精确复核。

# 7. 算法版本一：Direct Band Dedup

Direct Band 版本不构建全局图，也不执行传递闭包。每个 LSH bucket 内按 `(ordinal, sample_id)` 形成稳定顺序，并生成全部无序成员 pair。候选记录通过 configured similarity gate 后，后序样本可被标记为与某条已保留样本直接重复；一条记录有多个合格匹配时，选择相似度最高、ordinal 更小且 sample_id 稳定的 matched_sample。

```text
group by (band_index, band_hash)
→ sort members by (ordinal, sample_id)
→ emit all m × (m-1) / 2 unordered member pairs
→ merge the same pair across bands and count band_hits
→ estimate or verify similarity
→ aggregate all verified direct matches for each record
→ keep one best direct match
→ remove record without connected-component closure
```

该版本容易解释、内存占用小，而且删除记录一定有一条直接相似的 matched_sample。限制是不能合并跨 band 的传递关系：A 与 B 相似、B 与 C 相似而 A 与 C 不直接命中时，可能形成两个局部结果。实现必须在全部 bucket 完成后统一决策，不能边扫描边删除，否则结果会依赖输入顺序。

## 7.1 Local LSH 当前实现：完整执行步骤

本节对应 `pipeline/examples/dedup/text/local_lsh.py` 的当前代码。Local 版本是单进程、内存内的 pandas DataFrame 基准实现；入口是 `run(input_df, config)`。它不是对全部样本执行 N × N 相似度比较，而是先用 MinHash LSH 召回稀疏候选，再对候选边计算相似度并执行直接删除决策。

```text
物理输入
→ load_input_dataframe
→ input_df
→ normalize_filter_batch
→ normalized_df
→ split_exact_duplicates
→ exact_unique_df + filtered_df + exact_removed_df
→ add_signatures_batch
→ 带 shingles/signature 的 exact_unique_df
→ lsh_parameters + band_rows_from_batch
→ band_df
→ pairwise_edges_from_bands
→ pairwise_edge_df
→ score_edges
→ candidate_edge_df
→ verified_edges
→ duplicate_edge_df
→ direct_removed
→ near_removed_df + final_keeper
→ assemble_result
→ kept / filtered / removed / edges / summary
```

### 步骤 0：读取输入并建立 input_df

`load_input_dataframe` 支持 JSONL、JSON、CSV、Parquet 和 Lance。它先把物理记录读成结构化对象，再按用户传入的 `text_column` 取文本；字段路径支持点分隔，例如 `payload.body`。目标字段缺失、为 null 或不是字符串时直接报错，不会静默转成字符串。

| input_df 列 | 生成方法 |
|-|-|
| ordinal | 输入记录从 0 开始的稳定行序号 |
| sample_id | 指定 id_column 时使用该字段的字符串值；否则计算 SHA-256(source URI + ordinal)，取前 24 个十六进制字符并加 sample\_ 前缀 |
| record_json | 完整原记录的稳定 JSON：键排序、紧凑分隔符、保留 Unicode，用于删除和过滤审计 |
| original_text | 用户指定文本列的原始字符串 |

加载完成后检查 `sample_id` 唯一性；重复 ID 会报错。后续所有 keeper、matched 和 removed 关系都使用该稳定 ID。

### 步骤 1：normalize_filter_batch——归一化、指标和过滤原因

该函数逐行复制 input_df，并按固定顺序生成 `normalized_text`。顺序本身是算法契约，因为调整顺序可能改变精确哈希、shingle 和最终去重结果。

1. **换行归一化**：默认开启。先把 CRLF（`\r\n`）替换为 LF（`\n`），再把剩余 CR（`\r`）替换为 LF。
2. **Unicode 归一化**：默认 NFC，可配置为 NFC、NFD、NFKC 或 NFKD。默认 NFC 会把规范等价的组合字符统一，例如 `e + combining acute` 与 `é` 得到同一表示。
3. **顺序字符串替换**：按 `NormalizationPolicy.replacements` 的配置顺序执行 `text.replace(before, after)`。默认无替换。
4. **空白折叠**：默认关闭。启用后执行 `" ".join(text.split())`，所有连续空白（包括换行和制表符）会折叠成一个普通空格。
5. **大小写折叠**：默认关闭。启用后使用 Unicode `casefold()`，它比 ASCII lowercase 更彻底。
6. **首尾去空白**：默认开启，最后执行 `strip()`。

默认策略只执行“换行统一 + NFC + 首尾 strip”，不会默认 lowercase、NFKC、删除标点或折叠正文内部空白。

归一化后计算以下质量指标：

| 指标 | 当前算法 |
|-|-|
| character_count | `len(normalized_text)`，包含正文内部空格和换行 |
| word_count | 使用 Unicode 正则 `\w+` 提取 token 后计数；字母、数字和下划线属于 word 字符 |
| alphanumeric_ratio | 先排除所有空白字符，再计算 `isalnum()` 字符数 / 非空白字符数；无可见字符时为 0 |
| repeated_line_ratio | 去掉空行并 strip 每一行，然后计算 `1 - 唯一行数 / 非空行总数`；没有非空行时为 0 |
| repeated_ngram_ratio | 对 `\w+` token 生成滑动 word n-gram，计算 `1 - 唯一 n-gram 数 / n-gram 总数`；token 数不足时为 0。n 默认是 3 |

随后依据 `TextFilterPolicy` 生成可同时包含多个值的 `filter_reasons`：

| 判断 | reason code |
|-|-|
| normalized_text 为空 | EMPTY_AFTER_NORMALIZATION |
| character_count < min_characters | TOO_FEW_CHARACTERS |
| character_count > max_characters | TOO_MANY_CHARACTERS |
| word_count < min_words | TOO_FEW_WORDS |
| word_count > max_words | TOO_MANY_WORDS |
| alphanumeric_ratio < min_alphanumeric_ratio | LOW_ALPHANUMERIC_RATIO |
| repeated_line_ratio > max_repeated_line_ratio | HIGH_REPEATED_LINE_RATIO |
| repeated_ngram_ratio > max_repeated_ngram_ratio | HIGH_REPEATED_NGRAM_RATIO |

除“空文本”外，其余阈值默认都是 null，只有用户配置后才启用。函数最后对 UTF-8 编码的 `normalized_text` 计算完整 SHA-256，写入 `exact_hash`。因此 `normalize_filter_batch` 负责产生归一化结果、质量指标、过滤原因和精确哈希，但此时尚未真正删除任何行。

### 步骤 2：split_exact_duplicates——拆分过滤记录并做精确去重

先把 `filter_reasons` 非空的记录放入 `filtered_df`；其余记录按 `(ordinal, sample_id)` 升序形成 active DataFrame。然后按 `exact_hash` 分组：

- 每个精确哈希组的第一条进入 `exact_unique_df`，作为该组代表；
- 其余记录进入 `exact_removed_df`，并把代表记录 ID 写入 `matched_sample_id`；
- 因为哈希基于 normalized_text，所以外围空白或 Unicode 表示不同但归一化后完全相同的文本会在这里被精确去重。

`exact_unique_df` 的准确含义是：通过质量过滤并完成 normalized_text 精确去重后，每组只保留一条代表记录的数据。近似去重只在该 DataFrame 上继续执行。

### 步骤 3：add_signatures_batch——生成 shingle 和 MinHash signature

默认 `shingle_unit=word`：仍用 Unicode `\w+` 提取 token；可选 character 模式会移除空白后按单字符切分。若 token 数少于 `min_ngram_size`（默认 5），该记录得到空 shingles 和空 signature，不参与近似 LSH，但仍可作为保留记录。

token 足够时，窗口宽度为 `min(ngram_size, token_count)`，默认生成连续 5-word shingles。实现先对 shingles 去重并排序，因此同一 shingle 重复出现不会增加权重。

每个 shingle 先计算 SHA-1，取 digest 前 4 字节并按 little-endian 解释为 32 位无符号整数 x。对于第 i 个 permutation，使用固定 seed 生成一对 `(a_i, b_i)`，计算：

```text
h_i(x) = ((x × a_i + b_i) mod (2^61 - 1)) bitwise-and (2^32 - 1)
signature[i] = min(h_i(x))，x 遍历该文本全部唯一 shingles
```

默认 `num_perm=256`、`seed=42`。相同配置下 signature 是确定性的；代码按每批最多 2048 个 shingle 做 NumPy 向量计算，只改变内存峰值，不改变数学结果。

### 步骤 4：lsh_parameters——确定 band 数和每个 band 的行数

用户同时指定 `bands` 与 `rows_per_band` 时直接使用，并要求二者都为正且 `bands × rows_per_band <= num_perm`。只指定其中一个会报错。

未显式指定时，在所有满足约束的整数 `(B, R)` 上搜索。对真实相似度 s，至少一个 band 完全相同的概率为：

```text
P(candidate | s) = 1 - (1 - s^R)^B
```

实现把相似度区间 [0, 1] 切成 513 个网格点，分别积分 threshold 以下的假阳性概率和 threshold 以上的假阴性概率，以二者等权平均最小的组合为结果。默认 `threshold=0.8`、`num_perm=256` 时得到 `B=17, R=15`，实际使用前 255 个 signature 值，最后 1 个不进入 band，但仍用于后面的 signature 相似度估计。

### 步骤 5：band_rows_from_batch——生成 LSH bucket 成员表

对每条非空 signature，按连续的 R 个值切成 B 个 band。每个 32 位值按 big-endian 转成 4 字节，连接后计算 SHA-1；bucket key 为 `band_index:sha1_digest`。输出 `band_df(bucket_key, sample_id, ordinal)`。空 signature 记录不产生 bucket 行。

把 band index 放进 key 很重要：不同位置的 band 即使内容相同也不会碰撞。两条记录只有在同一个 band 的 R 个 signature 值全部相等时，才会进入同一 bucket。

### 步骤 6：pairwise_edges_from_bands——从 bucket 生成两两候选边

对每个 bucket，成员按 `(ordinal, sample_id)` 升序排序，然后生成全部无序 pair。大小为 m 的 bucket 生成 `m × (m-1) / 2` 条边。例如成员为 A、B、C 时，生成 A-B、A-C、B-C；不会生成 B-A 等反向重复。这里的两两计算只发生在 LSH 已召回的 bucket 内，并不是对整个数据集做 N² 比较。

同一对记录可能在多个 band 中碰撞。实现按 `(left_sample_id, right_sample_id)` 聚合成唯一 pair，并把碰撞次数写入 `band_hits`，得到 `pairwise_edge_df`；碰撞只表示“值得复核”，还不等于确定重复。相较单 anchor 策略，该实现增加 bucket 内计算量，但不会漏掉仅在非 anchor 成员之间成立的高相似关系。

### 步骤 7：score_edges——计算候选相似度

对每条稀疏候选边，默认估计 Jaccard：

```text
estimated_jaccard = 两个完整 MinHash signature 相同位置的数量 / num_perm
```

这里比较完整 signature，而不是只看发生碰撞的 band。当 `exact_jaccard=true` 时，还计算两个唯一 shingle 集合的精确 Jaccard：

```text
exact_jaccard = |S_left ∩ S_right| / |S_left ∪ S_right|
```

`candidate_edge_df` 保存全部 LSH 候选及 `band_hits`、`estimated_jaccard` 和可选的 `exact_jaccard`，用于后续阈值分析和审计。

### 步骤 8：verified_edges——执行相似度阈值

若计算了 exact Jaccard，则使用 exact 值作为 `effective_similarity`；否则使用 MinHash 估计值。只有满足 `effective_similarity >= threshold` 的边进入 `duplicate_edge_df`。因此一次 band collision 本身不会直接删除记录。

### 步骤 9：direct_removed——直接去重决策，不做传递闭包

每条有效边先按 `(ordinal, sample_id)` 判断 better 与 worse：顺序更早的记录只能作为候选 keeper，顺序更晚的记录只能作为候选 removed。然后再次按同样的稳定顺序扫描 `exact_unique_df`：

1. 只考虑该记录指向、且当前仍在 kept 集合中的 better 记录；
2. 没有可用 better 时保留本记录；
3. 有多个可用 better 时，按“effective_similarity 降序、keeper ordinal 升序、keeper sample_id 升序”选择最佳直接匹配；
4. 把当前记录写入 `near_removed_df`，其中 `matched_sample_id=kept_sample_id`，并记录相似度、band_hits、完整被删记录和 `NEAR_DUPLICATE_DIRECT`。

“matched 必须仍在 kept 集合”是 Direct LSH 与 Graph Dedup 的关键区别。例如 A-B 和 B-C 都达到阈值，但 B 已被 A 删除时，C 不会仅凭 B-C 关系继续被传递删除；只有 C 还存在到某个已保留节点的直接有效边时才会删除。

### 步骤 10：assemble_result——合并精确重复并生成审计产物

精确重复记录也必须写入删除审计。若它最初匹配的 exact 代表后来被近似去重删除，则 `kept_sample_id` 会继续映射到最终 keeper；`matched_sample_id` 仍保留原 exact 代表。精确重复的 `similarity_to_match=1.0`、`similarity_type=exact_sha256`、`decision_reason=EXACT_DUPLICATE`。

| 结果 DataFrame | 内容 |
|-|-|
| kept | 通过过滤并在精确/近似去重后最终保留的记录 |
| filtered | 完整原记录、原始/归一化文本、全部 reason codes 和质量指标 |
| removed | 精确重复与近似重复的完整被删记录、matched、keeper、相似度、band_hits 和原因 |
| edges | 全部 LSH 候选边及其估计/精确相似度，不只包含最终删除边 |
| summary | 输入、过滤、精确重复、近似重复、保留、候选边、bucket 和参数统计 |

最后强制校验数量守恒：`input_count = filtered_count + removed_duplicate_count + kept_count`。落盘时分别生成 `deduplicated.lance`、`filtered_records.lance`、`removed_duplicates.lance`、`duplicate_edges.lance`、`dedup_summary.json` 和 `config.json`。

### WikiText 当前运行参数与结果示例

WikiText 示例使用默认归一化；过滤条件是 `min_characters=20`、`min_words=3`、`min_alphanumeric_ratio=0.5`、`max_repeated_line_ratio=0.5`、`max_repeated_ngram_ratio=0.5`；MinHash 使用 word 5-gram、256 permutations、seed 42、threshold 0.8，并自动得到 17 bands × 15 rows。

| 指标 | Local LSH 当前结果 |
|-|-|
| input_count | 29,118 |
| filtered_count | 5,661 |
| exact_duplicate_count | 261 |
| near_duplicate_count | 8 |
| kept_count | 23,188 |
| candidate_edge_count | 11 |
| bucket_count / max_bucket_size | 358,060 / 3 |
| records_without_minhash | 2,128；通常是过滤后仍不足 5 个 word token 的短文本 |

# 8. 算法版本二：BigCode Graph Dedup

Graph Dedup 参考 BigCode 的 MinHash LSH 思路，但当前候选生成采用完整 pairwise 模式：每条文本是图节点，同一 bucket 的 m 个成员生成 `m × (m-1) / 2` 条无序候选边；同一 pair 跨 band 合并后，通过 Union-Find 或 connected components 计算全局重复簇，每个 component 只保留一条代表记录。

```text
LSH buckets
→ all unordered member pairs within each bucket
→ merge identical pairs from all bands
→ estimate or verify similarity
→ connected components
→ choose one keeper per component
→ remove all other component members
```

Graph 版本能合并传递关系，但存在 chaining：A 与 B 有直接高相似边，B 与 C 有直接高相似边，最终 A、B、C 在同一 component 中，即使 A 与 C 不一定达到阈值。因此删除明细必须同时记录 matched_sample_id 和 kept_sample_id。matched_sample_id 是与被删样本存在直接候选边的证据节点；kept_sample_id 是整个 component 最终保留节点。similarity_to_match 必填，similarity_to_keeper 在不存在直接边时允许为空。

提供 graph_edge_mode 参数：bigcode_compatible 表示 band collision 直接成为图边，最接近 BigCode 原始行为；verified 表示先用 estimated_jaccard 或 exact Jaccard 过滤边，再求 connected components。首版默认 verified，避免把一次 LSH 假阳性通过传递闭包放大；同时保留 bigcode_compatible 用于复现实验。

# 9. 重复簇代表样本

六种执行组合必须使用同一套稳定排序选择 keeper。默认顺序为：质量过滤结果优先、用户 quality_column 降序、normalized_text 信息量降序、来源优先级、sample_id 升序。若没有质量列和来源策略，则回退到稳定 sample_id 最小值。排序字段和方向写入 DedupPolicy，禁止依赖分区顺序、任务完成顺序或 Python 对象地址。

# 10. 三个执行引擎

| 脚本 | DataFrame | 算法决策 |
|-|-|-|
| local_lsh.py | pandas | Direct Band |
| spark_lsh.py | PySpark DataFrame | Direct Band |
| ray_lsh.py | Ray Data | Direct Band |
| local_graph.py | pandas | Graph Dedup |
| spark_graph.py | PySpark DataFrame | Graph Dedup |
| ray_graph.py | Ray Data | Graph Dedup |

代码按 3 × 2 组织为六个可直接阅读和执行的脚本。每个脚本都显式写出 normalized_df → exact_unique_df → band_df → candidate_edge_df → kept/removed 的 DataFrame 流程；exact_unique_df 表示质量过滤并按 normalized_text 精确去重后，每组只保留一条代表记录的数据。公共模块只保存归一化、MinHash、DataFrame 整形和审计落盘函数，不再使用 engine factory、backend class、algorithm class 或统一 runner 隐藏执行过程。三个引擎共用配置、哈希数学、保留规则和输出 Schema，验收按 sample_id、keeper 映射、过滤原因和统计摘要对账。

# 11. 输出产物与审计字段

| 产物 | 内容 | 用途 |
|-|-|-|
| deduplicated.lance | 通过过滤且去重后保留的完整原记录，并附归一化与质量字段 | 物化新的 DatasetVersion |
| filtered_records.lance | 被质量规则过滤的完整记录、指标、rule_id、reason、threshold | 过滤审计、阈值回放 |
| removed_duplicates.lance | 被去重删除的完整记录、cluster_id、matched_sample_id、kept_sample_id 和相似度 | 恢复被删数据、解释保留关系 |
| duplicate_edges.lance | 全部有效稀疏候选边及 band_hits、estimated_jaccard、exact_jaccard | Graph 重建、阈值分析 |
| dedup_summary.json | 输入、过滤、精确重复、近重复、保留数量及分布 | QualityResultSet 与验收报告 |

removed_duplicates 的最小字段如下：

| 字段 | 类型 | 含义 |
|-|-|-|
| removed_sample_id | string | 被删除记录的稳定 ID |
| matched_sample_id | string | 与被删记录存在直接高相似证据的记录 |
| kept_sample_id | string | 最终重复簇代表；Direct Band 通常与 matched 相同 |
| cluster_id | string | Direct group 或 Graph component 的稳定摘要 |
| similarity_to_match | float64 | MinHash 估计或精确 Jaccard；同时记录 similarity_type |
| similarity_to_keeper | float64 nullable | Graph chaining 时可能没有直接边，因此允许为空 |
| band_hits | int32 | 双方命中的 band 数 |
| algorithm | string | direct_band 或 graph_bigcode |
| decision_reason | string | EXACT_DUPLICATE、NEAR_DUPLICATE_DIRECT 或 GRAPH_COMPONENT_MEMBER |
| removed_record | struct / 原列集合 | 被删除的完整原始记录，不只保存 ID |

# 12. 幂等、指标与验收

compute_key 必须覆盖输入 DatasetVersion、text_column、归一化规则、过滤规则、MinHash 参数、算法、引擎、edge mode、keeper 策略和代码版本。相同 compute_key 的成功运行可以复用；任一参数变化都生成新的 DatasetRun 和 DatasetVersion。

每次运行至少报告 input_count、normalized_count、filtered_count、exact_duplicate_count、near_duplicate_count、kept_count、candidate_edge_count、component_count、最大 bucket/component 大小、处理吞吐和峰值内存。数量对账必须满足：input_count = invalid_or_filtered_count + removed_duplicate_count + kept_count，并明确 REVIEW 的归属。

首版验收包括：三引擎在同一 seed 和参数下结果集合一致；两算法差异可解释；重复删除记录可以恢复；每条删除记录能定位直接相似样本；Graph chaining 能区分 matched 和 keeper；更换 text_column 后同一算子可处理 text、content 等不同 Schema；相同配置重跑产物摘要一致。

# 13. 实施顺序

1. 抽取公共配置、稳定 sample_id、归一化和过滤指标。
2. 实现 local + direct_band，先冻结输出 Schema 和审计语义。
3. 实现 local + graph_bigcode，并增加 chaining 测试。
4. 实现 Spark local 的两个算法版本，和 local 做集合对账。
5. 实现 Ray local 的两个算法版本，和 local 做集合对账。
6. 在 WikiText 标准化 Lance 上运行六种组合，记录重复率、候选规模、耗时和阈值抽检结果。

# 14. 参考实现

[Hugging Face：Large-scale Near-deduplication Behind BigCode](https://huggingface.co/blog/dedup)

[BigCode Dataset：near_deduplication](https://github.com/bigcode-project/bigcode-dataset/tree/main/near_deduplication)

[BigCode Spark MinHash 与 Connected Components 实现](https://github.com/bigcode-project/bigcode-dataset/blob/main/near_deduplication/minhash_deduplication_spark.py)
