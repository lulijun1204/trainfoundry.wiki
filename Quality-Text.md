# 文本数据、标注与数据集质量

[← 返回 Wiki 首页](Home)

# 1. 这份文档解决什么问题

输入是已经完成结构校验、标准化、轻量 quality_prefilter 和去重的 Text `canonical_df`。输出不是一个含义模糊的总分，而是每条文本的可解释指标、模型证据、PASS/REVIEW/DROP 决策，以及按语言、领域、来源等切片生成的数据集报告。

广告、有害、隐私和低 PPL 都不是脱离任务的绝对删除条件。规则先召回风险，模型再判断语境，阈值必须用人工样本校准。新闻中引用广告口号、反诈材料讨论诈骗话术、有害内容分类训练集，可能都需要保留并放入专用数据池。

# 2. 先按处理目的分类

不要把所有指标都统称为“质量分”。同一个方法可能服务于不同目的，例如 fastText 既能识别语言，也能训练广告分类器。工程上应先确定要回答的问题，再选择规则或模型。

| 类别 | 回答的问题 | 典型处理 | 典型输出 |
|-|-|-|-|
| **A. 基础标准化** | 不同写法能否用统一形式计算 | NFKC、空白和换行归一化；原文仍然保留 | normalized_text，不直接给 PASS/DROP |
| **B. 统计与规则** | 文本表面是否出现明显异常或风险线索 | 长度、信息密度、重复率、符号率、URL、联系方式、广告词、有害词、PII 正则 | 原始计数、比例、rule_risk 和命中证据 |
| **C. 语言质量** | 文本是否像目标语言中的自然、连贯文本 | 语言识别、PPL、乱码分类、连贯性模型 | language_match、perplexity、fluency/coherence |
| **D. 内容语义质量** | 内容是否有信息、相关、完整并适合目标任务 | embedding 相关性、主题/领域分类、LLM rubric、答案完整性 | information、relevance、completeness |
| **E. 风险与合规** | 是否包含广告、有害、隐私或其他受控内容 | 规则高召回 + fastText/Transformer 多标签分类 + 语境复核 | 按风险类别的概率、证据和 recommended_pool |
| **F. 任务正确性** | 监督信号是否真的正确 | reference 比对、可执行验证器、检索核验、专家或 LLM judge | correctness、instruction_following、citation_support |
| **G. 数据集整体质量** | 组合后是否覆盖充分、多样、平衡且符合目标分布 | 按语言、领域、来源、长度、风险、时间等 groupby，并与 target_distribution 比较 | 切片占比、质量分位数、gap 和 action |
| **H. 决策与治理** | 如何使用结果且能够复现 | 阈值校准、PASS/REVIEW/DROP、模型部署、版本与 fingerprint | decision、reasons、metric_coverage、run_summary |

**最重要的区分：**统计异常不等于内容低质，风险命中不等于必须删除，PPL 低也不等于事实正确。每一类指标保留自己的含义，最后再依据 task_type 组合决策。

# 3. 完整执行步骤

1. 准备输入列并固定 `quality_schema_version`。
2. 执行 NFKC、换行和空白归一化，只生成 `normalized_text`，不覆盖原文。
3. 计算无需模型的长度、信息密度、重复、符号、URL、联系方式、广告词、有害词和 PII 指标。
4. 按语言和任务选择 PPL、语言识别、广告、有害、相关性与正确性模型；缺少模型时写 NaN，不写默认高分。
5. 保留每个维度分和证据，再计算 `overall_score`、`metric_coverage` 和 decision。
6. 人工抽检阈值附近、规则与模型冲突、少数语言和高风险来源样本，校准阈值。
7. 把结果 join 回 canonical_df，按切片统计占比、质量分位数、风险率和目标差距。

# 4. 输入与输出 Schema

| 输入列 | 要求 |
|-|-|
| `sample_id` | 稳定且唯一 |
| `text` | 原始文本，不在质量阶段静默覆盖 |
| `task_type` | pretrain、SFT、QA、classification 等 |
| `language/domain/source` | 用于模型选择和数据集切片 |
| `instruction/response/reference` | SFT 或有标准答案任务按需提供 |

单条输出至少包括：规则原始值、模型原始值、归一化维度分、`overall_score`、`metric_coverage`、decision、reasons、scorer/rubric/prompt/model/params 版本以及人工复核状态。

# 5. B 类：统计与规则的具体计算

| 指标 | 计算方式 | 能发现什么 |
|-|-|-|
| token_count | 英文按词和数字片段，中文第一版可按汉字；生产环境应使用与语言匹配的 tokenizer | 空壳、过短、异常长文本 |
| unique_token_ratio | 不同 token 数 / token 总数 | 词汇极度单一、循环生成；短文本必须分桶比较 |
| repeated_line_ratio | 1 - 不同非空行数 / 非空行总数 | 页脚、模板和抓取循环 |
| repeated_ngram_ratio | 重复 n-gram 出现次数 / 全部 n-gram 次数，n 按语言和长度配置 | 句内机械重复和模型退化输出 |
| symbol_ratio | 非字母、数字和空白字符数 / 字符总数 | 乱码、表情或标点堆积；代码数据必须使用独立阈值 |
| ad_rule_risk | CTA 词、URL、电话、邮箱、微信号、价格和重复促销词的加权和，截断到 0～1 | 广告候选；不能判断引用语境 |
| harmful_rule_risk | 按类别维护词表，统计命中强度并用文本长度归一化 | 暴力、自伤、仇恨、违法操作等候选；不能单独判断教育、新闻或否定语境 |
| pii_match_count | 正则或校验算法召回手机号、证件号、银行卡、邮箱和地址候选 | 隐私风险；生产环境应加 checksum、NER 和脱敏复核 |

**示例组合：**`information_score = 0.45 × length_score + 0.35 × unique_token_ratio + 0.20 × (1 - repeated_line_ratio)`。这些权重只是 demo 默认值，应按语言、任务和长度桶重新校准。

# 6. C 类：PPL 与语言质量

自回归语言模型为每个 token 预测条件概率。对 token 序列计算平均负对数似然 `NLL = -Σ log p(x_t | x_<t) / N`，再计算 `PPL = exp(NLL)`。PPL 越低表示文本越符合该模型学到的分布；非常高常见于乱码、语言不匹配或领域外文本，非常低也可能来自模板、背诵和重复。

1. 按 language/domain 选择模型和 tokenizer，不能直接比较不同模型产生的绝对 PPL。
2. 长文本用滑动窗口，重叠部分只统计一次 target token；记录截断策略和 max_length。
3. 先在人工通过样本中按语言、领域和长度桶估计 P5/P50/P95，再把尾部映射为风险分。
4. PPL 只评价模型分布匹配度，不证明事实正确、无害、有用或非广告。

**模型选择：**KenLM 是 n-gram 概率模型，CPU 快、可解释、适合大批量初筛；Transformer LM 使用更长上下文，效果更好但 GPU 成本高。两者结果必须分别校准。

# 7. D/E/F 类：模型化内容判断

## 7.1 fastText：可用于语言、领域与风险分类

fastText 把文本表示为词和字符 n-gram 的向量平均，再用线性分类器输出类别概率。字符子词使它对拼写变化和未登录词更稳健，CPU 推理快。它适合语言识别、领域、广告和粗粒度安全分类，但长程语义、反讽和复杂上下文能力有限。

1. 准备人工标签，严格按来源或时间切 train/validation/test，避免同源模板泄漏。
2. 训练监督分类模型；多标签问题分别训练或使用独立 sigmoid 模型，不把 softmax 概率误当多标签概率。
3. 在验证集上做 precision-recall 校准，为 PASS/REVIEW 设置不同阈值。
4. 推理时每个 worker 只加载一次 `.bin` 模型，批量调用，不要每行重新加载。

## 7.2 风险与合规：广告、有害与 PII

规则负责高召回，分类器负责理解语境。输出应保留每个风险类别概率，例如 ad、violence、self_harm、hate、illegal、sexual，而不是只有 harmful=true。最终动作由任务策略决定：移出通用预训练池、进入安全专用池、脱敏后保留或人工复核。

## 7.3 内容语义与任务正确性

相关性可用文本 embedding 与任务描述的 cosine similarity，或领域分类器；连贯性可用专门分类器或 LLM rubric；正确性优先使用 reference、可执行验证器、检索证据和专家复核。LLM 打分必须记录模型、prompt、temperature、rubric 和原始理由，且先用人工集验证偏差。

# 8. H 类：模型怎么部署，是否需要 Ray Server

| 规模 | 推荐方式 | 原因 |
|-|-|-|
| 单机 demo / 数十万短文本 | pandas 分 batch；fastText/KenLM 在进程内加载一次 | 没有网络序列化和服务治理成本 |
| 离线大批量 | Ray Data + ActorPool；每个 actor 常驻一个模型 | 避免逐行加载，CPU/GPU 资源可明确分配 |
| 多个任务共享在线模型 | Ray Serve 或独立推理服务，客户端批量请求 | 需要独立扩缩容、版本路由和跨作业复用 |

**结论：**fastText 本身不需要 Ray Server。只有跨进程/跨任务共享、GPU 模型常驻或在线 SLA 才考虑 Serve。离线一次性任务优先 Ray actor；请求必须带 model_version，并设置 batch size、timeout、retry 和失败后的 REVIEW 兜底。

# 9. G/H 类：单条决策与数据集整体质量

单条决策使用多维分和覆盖率：模型缺失导致 `metric_coverage` 低时进入 REVIEW；高置信确定性规则才允许 hard DROP。不要用一个总体均值抵消严重安全风险。

数据集报告至少按 language、domain、source、length_bucket、task_type、ad_risk_bucket、harmful_category 和时间切片。每个切片输出数量、占比、质量 P10/P50/P90、REVIEW/DROP 率、目标范围和 action。还应检查来源集中度、语言识别混淆、长尾主题覆盖、时间漂移、敏感群体偏差和 train/eval 污染。

# 10. 与 local demo 的对应关系

实现路径：`pipeline/examples/quality/text/local_quality.py`。`run(canonical_df, ...)` 直接返回 pandas DataFrame；PPL、fastText/语言、广告、有害、相关性和正确性通过 batch callback 注入。公共数据集报告位于 `pipeline/examples/quality/common.py`。

```python
scored_df = run(
    canonical_df,
    perplexity_scorer=ppl_batch,
    language_match_scorer=lang_batch,
    ad_scorer=ad_batch,
    harmful_scorer=harmful_batch,
)
report_df = build_dataset_quality_report(
    scored_df, ["language", "domain", "source"], target_distribution_df
)
```

# 11. 上线前验收

- 每个语言/领域/长度桶至少有人审校准集；报告 precision、recall 和阈值区间。
- 广告、有害、PII 分类别计算漏检，不只看总体准确率。
- 验证规则与模型冲突样本、PPL 两端异常样本和来源漂移。
- 模型失败或超时时不得默认 PASS；保留原始分、证据和版本。
- 抽查 DROP，确认不会系统性删除少数语言、方言、代码或困难样本。

# 12. 模型选型、训练、部署与调用

Text Quality 的模型层不应寻找一个“万能质量模型”，而应按问题拆成分布匹配、语言识别、风险分类、任务相关性和任务正确性。规则负责低成本高召回，专用模型负责泛化和语境判断，LLM Judge 只处理难以用确定性验证器覆盖的语义判断。模型不可用、超时或版本不匹配时写 NaN 并进入 REVIEW，不得默认 PASS。

| 目标 | 通常使用的模型 | 原理 | 开源直用还是训练 | Demo |
|-|-|-|-|-|
| PPL / 分布匹配 | KenLM；Hugging Face causal LM | 计算 token 条件概率的平均负对数似然，再取指数 | 同语言同领域可先用开源；领域差异大时训练 KenLM 或继续预训练 causal LM | `kenlm_perplexity.py`；`hf_perplexity.py` |
| 语言匹配 | fastText lid.176 | 词与字符 n-gram 表示加线性分类器 | 176 种语言可直接用官方模型；方言、短文本和内部术语需校准或自训 | `fasttext_language.py` |
| 广告 / 有害 / 领域风险 | fastText；微调 Transformer；零样本 NLI | 监督分类或把候选标签转成自然语言蕴含问题 | 业务最终模型通常需要自有标签；零样本适合冷启动和 REVIEW 召回 | `fasttext_risk.py`；`hf_text_classifier.py`；`zero_shot_risk.py` |
| 任务相关性 | Sentence Transformer / embedding model | 分别编码文本与任务描述，计算 cosine similarity | 先用匹配语言的开源 embedding；有成对标签和 hard negatives 后再微调 | `embedding_relevance.py` |
| 正确性 / 完整性 | 确定性验证器、检索核验、LLM Judge | 按固定 rubric 对 task、response、reference 做结构化判断 | 优先直接调用能力足够的模型；必须用人工集验证偏差，不应直接信任模型自评分 | `llm_judge.py` |

## 12.1 PPL：KenLM 与因果语言模型

PPL 适用于自回归语言模型。模型对每个 token 计算 $p(x_t|x_{<t})$，汇总为 $NLL=-\frac{1}{N}\sum_t \log p(x_t|x_{<t})$，再计算 $PPL=e^{NLL}$。它衡量文本与模型训练分布的匹配程度，不评价事实正确、有用、无害或非广告。不同 tokenizer、语言模型和上下文窗口产生的绝对 PPL 不可直接比较。

**KenLM。**n-gram 模型只依赖有限历史，CPU 推理快、内存可控，适合数百万到数十亿条文本的第一层筛查。若已有目标语言和领域语料，应自行训练 ARPA 并编译成 binary；拿新闻 KenLM 判断代码、医疗或口语数据通常会产生系统性偏差。Demo 通过 Python binding 调用 `model.perplexity`，文件为 `pipeline/examples/quality/text/models/kenlm_perplexity.py`。

**Transformer causal LM。**它能使用更长上下文，但 GPU 成本更高。短文本可整段计算，长文本必须使用带 stride 的滑动窗口，重叠 token 只作为上下文、不重复计入 loss。开源 checkpoint 与目标语言、领域接近时可直接使用；不接近时应在无泄漏的领域语料上继续预训练或改用更匹配的模型。Demo 使用 Hugging Face `AutoModelForCausalLM`，文件为 `hf_perplexity.py`。

**部署与调用。**KenLM 在每个 CPU worker 中加载一次并批量处理；Transformer 在每个 GPU actor 中常驻一个模型，按长度分桶后批量推理。两者都作为 `perplexity_scorer` 传给 `run()`，输出原始 PPL；P5/P50/P95 和 REVIEW 阈值必须按 model_version、language、domain、length_bucket 分别校准。

## 12.2 fastText 语言识别

fastText 将词和字符子词 n-gram 的向量聚合后交给线性分类器。字符子词使它对拼写变化和未登录词较稳健，CPU 延迟低。官方 `lid.176.bin` 和压缩版 `lid.176.ftz` 支持 176 种语言，可以直接用于通用语言识别；代码读取每个样本期望的 `language`，输出该标签的概率，而不是只输出 top-1 是否相等。

短文本、代码混排、方言、罗马化文本和内部缩写应建立自己的校准集。如果目标标签不在 176 类中，或线上来源分布明显不同，应自训分类器或增加专门模型。部署时在进程或 Ray actor 初始化阶段加载一次 `.bin/.ftz`，不要逐行加载。Demo 位于 `fasttext_language.py`，作为 `language_match_scorer` 注入。

## 12.3 广告、有害和领域风险分类

**fastText 监督分类。**适合标签相对稳定、吞吐要求高、语境不复杂的场景。训练数据使用 `__label__ad 文本` 格式；多标签任务使用 one-vs-all，而不是把 softmax 概率误当成相互独立的多标签概率。广告、有害标签受业务政策影响很大，通常需要自己标注，并按来源或时间切分 train/validation/test，避免同源模板泄漏。Demo `fasttext_risk.py` 同时提供训练与推理。

**微调 Transformer 分类器。**预训练 encoder 先把整段文本编码成上下文化表示，再由分类头输出概率，对否定、引用和较长语境的理解通常强于词袋模型。可从开源 encoder 和公开安全数据开始，但最终必须在自己的广告、安全、领域标签上微调或至少校准。多标签任务使用独立 sigmoid / BCE；每个类别分别报告 precision、recall、PR-AUC 和阈值。推理 Demo 位于 `hf_text_classifier.py`，模型训练可使用 Transformers Trainer。

**零样本 NLI。**模型把“该文本是否属于 advertising / violence / self-harm”等问题转成蕴含判断，无需先训练业务分类头。它适合冷启动、发现漏标类别和筛出 REVIEW 候选，不适合在未经人工校准时直接 hard DROP。Demo 位于 `zero_shot_risk.py`。

规则风险和模型风险在当前代码中取最大值，保留高召回；生产决策还应让高风险命中至少进入 REVIEW，并保存类别概率、命中文本、model_version 和 recommended_pool。

## 12.4 Embedding 任务相关性

Bi-encoder 分别把文本与任务描述编码为向量，再计算 cosine similarity。它比关键词更能识别同义表达，适合判断数据是否属于目标领域、回答是否围绕指令，以及做主题覆盖分析。开源 Sentence Transformer 可以直接冷启动；如果任务描述很专业，应该收集相关/不相关文本对和 hard negatives 进行对比学习微调。

Demo `embedding_relevance.py` 支持固定任务描述或逐行任务描述，将 cosine 从 [-1, 1] 线性映射到 [0, 1] 后接入 `relevance_scorer`。该映射只解决接口范围，不代表 0.7 就天然是 PASS 阈值；阈值仍需用人工集校准。单机可用 Sentence Transformers 批量编码，在线或多作业共享可用 Text Embeddings Inference 等独立服务。

## 12.5 LLM Judge：正确性、相关性与完整性

LLM Judge 接收 instruction、response 和可选 reference，用固定 rubric 输出 correctness、relevance、completeness、decision 和 reason。它适合开放问答、SFT 回答完整性和缺少确定性验证器的语义任务；数学、代码、SQL、结构化抽取等场景仍应优先使用可执行验证器或 reference 精确比对。

Demo `llm_judge.py` 使用 OpenAI Responses API 的 strict Structured Outputs，以 JSON Schema 限定字段和分数范围，显式要求 `OPENAI_MODEL`，并记录 `judge_model_version`。代码不把某个模型名写死为永久默认。调用失败、拒绝或不完整输出必须进入 REVIEW；输入与结果应按脱敏后的 fingerprint 缓存，并记录 prompt_version、rubric_version、model_version、原始理由、延迟和成本。

```python
transport = OpenAIResponsesTransport(model=os.environ["OPENAI_MODEL"])
judge = LLMJudgeScorer(transport)
judge_details = judge.judge_frame(canonical_df)
scored_df = run(canonical_df, correctness_scorer=judge)
```

直接使用 API 模型通常不需要自己训练，但必须用本任务人工集评估一致性、偏差和阈值。若数据不能出域，可将同一 `JudgeTransport` 接口替换为内部推理服务或自托管指令模型；自托管不等于免评估。

## 12.6 组合调用示例

```python
ppl = HFCausalPerplexityScorer(causal_model_id)
language = FastTextLanguageScorer("./lid.176.bin")
ad = FastTextRiskScorer(("ad",), model_path="./ad.bin")
harmful = HFTextClassificationRiskScorer(
    safety_model_id, ("violence", "self_harm", "hate", "illegal")
)
relevance = SentenceTransformerRelevanceScorer(
    embedding_model_id, task_description_column="task_description"
)
judge = LLMJudgeScorer(OpenAIResponsesTransport(model=judge_model_id))

scored_df = run(
    canonical_df,
    perplexity_scorer=ppl,
    language_match_scorer=language,
    ad_scorer=ad,
    harmful_scorer=harmful,
    relevance_scorer=relevance,
    correctness_scorer=judge,
)
```

不应为每一行重新构造 scorer；构造一次意味着模型只加载一次。不同语言或领域需要不同模型时，先按路由键分 batch，再把各自结果按原 index 合并。

## 12.7 部署选择

| 场景 | 推荐部署 | 调用要求 |
|-|-|-|
| 本地 demo / 数十万短文本 | pandas 分 batch；fastText、KenLM、Sentence Transformer 进程内加载一次 | 固定模型 revision，输出与输入 index 对齐 |
| 离线大批量 | Ray Data `map_batches` + ActorPool；每个 actor 常驻一个模型 | 按长度分桶，设置 batch_size、CPU/GPU 和失败重试 |
| 共享 embedding / Transformer 服务 | TEI、Ray Serve 或内部推理服务 | 请求携带 model_version，批量调用，设置 timeout 和熔断 |
| LLM Judge | 外部 Responses API 或内部兼容 transport | 结构化输出、缓存、限流、脱敏，失败进入 REVIEW |

Ray Server 不是 fastText 或 KenLM 的前置条件。只有需要跨作业复用、独立扩缩容、在线 SLA 或 GPU 模型常驻时才引入服务层；一次性离线任务优先 actor，而不是把每条文本变成网络请求。

## 12.8 训练、校准与上线验收

1. 先固定标签定义、quality schema、prompt/rubric 和模型 revision，再生产训练或校准数据。
2. 按来源或时间切分，避免同源模板、近重复文本跨 train/test 泄漏。
3. 按语言、领域、长度桶报告 precision、recall、PR-AUC、混淆矩阵和阈值附近样本。
4. 比较规则与模型冲突、PPL 两端异常、少数语言和高风险来源，人工复核 DROP。
5. 记录 model_version、params、scorer_version、输入 fingerprint、原始概率和证据；模型失败不得默认 PASS。
6. 上线后监控来源漂移、语言混淆、风险率、REVIEW 率、延迟和成本，并保留可回放样本。

## 12.9 参考资料

- [Hugging Face：固定上下文模型的 Perplexity 与滑动窗口](https://huggingface.co/docs/transformers/perplexity)
- [fastText：官方 176 语言识别模型](https://fasttext.cc/docs/en/language-identification)
- [fastText：监督文本分类训练](https://fasttext.cc/docs/en/supervised-tutorial.html)
- [Transformers：在任务数据上微调预训练模型](https://huggingface.co/docs/transformers/training)
- [Transformers Pipelines：文本分类与零样本分类](https://huggingface.co/docs/transformers/en/main_classes/pipelines)
- [Sentence Transformers：向量与语义相似度](https://sbert.net/docs/sentence_transformer/usage/semantic_textual_similarity.html)
- [Text Embeddings Inference：Embedding 服务部署](https://huggingface.co/docs/text-embeddings-inference/quick_tour)
- [Ray Data：Actor 常驻模型的离线批推理](https://docs.ray.io/en/latest/data/batch_inference.html)
- [OpenAI：Responses API Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
