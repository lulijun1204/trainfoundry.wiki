# 困惑度（PPL）：原理、实现与校准

[← 返回 Wiki 首页](Home)

# 1. 结论先行

PPL（Perplexity，困惑度）衡量的是：**一个语言模型对文本有多“意外”**。文本中每个 token 在已有上文条件下越容易被模型预测，平均负对数似然越低，PPL 越低。

**PPL 不是“文本质量总分”。**低 PPL 不代表事实正确、安全或有用；模板化、重复和训练语料记忆也可能产生很低的 PPL。高 PPL 既可能是乱码，也可能只是语言、领域或分词器与模型不匹配。

 demo 提供两种 PPL scorer：KenLM n-gram 和 Hugging Face Causal LM。它们使用同一个数学定义，但用不同模型估计条件概率。

# 2. 统一的数学原理

对于 token 序列 X = (x₁, x₂, …, xₙ)，语言模型把联合概率拆成逐 token 条件概率：

$$p(X)=\prod_{t=1}^{N}p(x_t\mid x_{<t})$$

平均负对数似然与 PPL 为：

$$\mathrm{NLL}(X)=-\frac{1}{N}\sum_{t=1}^{N}\log p(x_t\mid x_{<t})$$

$$\mathrm{PPL}(X)=\exp(\mathrm{NLL}(X))$$

直觉上，PPL 可以理解为模型在每个位置面对的“等效候选数”。例如 PPL 约为 20，可粗略理解为模型平均像在 20 个同等可能的候选中选择真实 token。这个解释只用于建立直觉，并不表示词表中真的只剩 20 个词。

**比较前提：**PPL 强依赖模型、训练语料、tokenizer、语言、领域、上下文长度和滑窗参数。因此不能直接比较不同模型或不同 tokenizer 产生的绝对值；阈值必须按同一配置分别校准。

# 3. 实现一：KenLM n-gram PPL

## 3.1 原理

KenLM 用最近 n−1 个词近似完整上文：

$$p(w_i\mid w_{<i})\approx p(w_i\mid w_{i-n+1},\ldots,w_{i-1})$$

如果某个高阶 n-gram 未在训练数据中出现，模型通过平滑和 backoff 回退到更短的历史。它不能理解任意长距离语义，但 CPU 查询快、内存可控，适合海量离线数据的第一层筛选。

## 3.2 参考实现

实现文件：`pipeline/examples/quality/text/models/kenlm_perplexity.py`

1. 初始化时加载一个 KenLM ARPA 或 binary 模型，模型在 scorer 实例生命周期内复用。
2. 对输入只做空白折叠：把连续空白变为单个空格并去掉首尾空白。
3. 逐条调用 `model.perplexity(normalized_text)`。
4. 返回与 DataFrame 行对齐、名称为 `perplexity` 的 `pandas.Series`。

**中文特别注意：** scorer 不负责中文分词。传给 KenLM 的 token 序列必须与训练该 KenLM 模型时的切词方式完全一致。如果训练语料是按字、Jieba、SentencePiece 或自定义词表切分，推理时必须复用同一套流程。

## 3.3 运行方式

```bash
pip install kenlm
python -m pipeline.examples.quality.text.models.kenlm_perplexity \
  --model ./models/domain.arpa.bin \
  --text "this is already tokenized text"
```

这里的开源依赖 `kenlm` 只是推理引擎，不等于已有语言模型。需要自行训练/转换模型，或取得与目标语言、领域和 tokenizer 匹配且许可证允许使用的公开 ARPA/binary 文件。

# 4. 实现二：Hugging Face Causal LM PPL

## 4.1 原理

Causal LM（自回归语言模型）同样预测下一个 token，但 Transformer 可以利用模型上下文窗口内的更长历史。这里必须使用 `AutoModelForCausalLM` 一类模型；BERT 这类 Masked LM 没有同样定义下的标准 PPL，不能直接替代。

Transformer 的上下文长度有限。若简单把长文本切成互不重叠的块，每个块开头会丢失前文，PPL 往往被高估。参考实现采用带 stride 的滑动窗口：重叠部分只提供上下文，已经计分的 token 用 `-100` mask 掉，不重复进入 loss；最后按实际有效 token 数加权汇总 NLL，再取指数得到 PPL。

## 4.2 参考实现

实现文件：`pipeline/examples/quality/text/models/hf_perplexity.py`

1. 通过 `AutoTokenizer.from_pretrained` 与 `AutoModelForCausalLM.from_pretrained` 加载 tokenizer 和模型。
2. 从模型配置推断最大上下文长度，并允许通过参数覆盖。
3. 把每条文本编码为 subword token IDs。
4. 按 stride 移动上下文窗口；窗口重叠区作为上下文，只有新进入的 token 参与 loss。
5. 将每个窗口的平均 loss 乘以有效 token 数，累计为全句 NLL，避免短窗口和长窗口被错误地等权平均。
6. 返回与 DataFrame 行对齐、名称为 `perplexity` 的 `pandas.Series`。

## 4.3 demo 能否直接使用开源模型

**可以。**参考实现接受任意与 Hugging Face Transformers 兼容的 Causal LM model ID 或本地模型目录。英文最小演示可直接使用 MIT 许可证、约 124M 参数的 `openai-community/gpt2`：

```bash
pip install "transformers[torch]"
python -m pipeline.examples.quality.text.models.hf_perplexity \
  --model-id openai-community/gpt2 \
  --text "The model assigns probability to every next token."
```

GPT-2 是英文模型，只适合验证代码链路或英文数据。中文 demo 应替换为许可证允许、模型卡明确支持中文的 **Causal LM**；不要为了跑通而用英文 GPT-2 给中文数据制定阈值。生产任务还应固定 model revision、缓存模型文件，并记录模型、tokenizer、revision、max length 和 stride。

**“能直接跑”不等于“能直接上线”。**开源模型可以免训练跑出原始 PPL，但若目标是稳定地区分优质、噪声、模板和领域文本，仍需用本业务的好/坏样本做分桶分析和阈值校准。领域差异大时，可训练 KenLM，或在合规语料上继续预训练/选择更匹配的 Causal LM。

# 5. 两种实现的差异

| 维度 | KenLM n-gram | HF Causal LM |
|-|-|-|
| 条件上下文 | 固定最近 n−1 个 token | 上下文窗口内的长历史 |
| 输入切词 | 必须与 KenLM 训练完全一致；代码不切词 | 使用模型自带 tokenizer |
| 计算资源 | CPU 友好，速度快 | 通常更适合 GPU，计算成本更高 |
| 领域适配 | 用领域语料训练成本较低 | 可直接使用开源模型，也可继续预训练 |
| 长文本处理 | 由 n-gram 阶数天然限制 | 代码使用带 stride 的滑窗 |
| 适合位置 | 海量离线数据的便宜初筛 | 边界样本复核或更精细评分 |

# 6. 在质量流水线中的接入方式

两个 scorer 都遵守相同接口：输入 DataFrame 和文本列名，输出原始 PPL Series。调用方把 scorer 注入 `pipeline/examples/quality/text/local_quality.py` 的 `run(..., perplexity_scorer=...)`。

`local_quality.py` 再通过 `perplexity_score` 把原始 PPL 映射成 0～1 质量特征： demo 默认把区间 [5, 300] 内设为 1，区间外做衰减。这个范围只是演示配置，不是通用统计结论，也不能跨 KenLM/HF、跨语言或跨 tokenizer 复用。

推荐的生产路径是：KenLM 对全量文本初筛；对阈值附近、重点来源或高价值样本再调用 Causal LM；最后与长度、重复度、语言识别、广告/有害分类和 LLM judge 等特征共同决策。PPL 不应单独承担内容安全或事实质量判断。

# 7. 参考实现的边界与后续优化

- KenLM scorer 不包含训练脚本，也不包含语言路由和中文分词。
- HF scorer 按文本逐条计算，尚未按长度分桶并做批量推理；大规模任务应增加 batching 或使用 Ray actor 常驻模型。
- 结果只返回 PPL，没有同时返回 model ID、revision、tokenizer、stride 等审计元数据。
- 默认阈值是全局 demo 参数，生产中必须按“模型 × 语言 × 领域 × 长度段”校准。
- 不同 PPL 模型的绝对值不可直接横向比较；更换模型或 tokenizer 后必须重新标定。

# 8. 校准建议

1. 从目标数据中按语言、来源、领域和长度分层抽样，并做人工好/坏标注。
2. 固定完整推理配置，计算各层 PPL 分布，不混用不同模型的数值。
3. 同时查看低端异常：重复、模板、背诵内容可能 PPL 过低；不要只截掉高 PPL。
4. 根据“自动丢弃、人工复核、自动保留”的成本选择双阈值，而不是追求一个万能阈值。
5. 上线后按数据源和时间监控分布漂移；模型、tokenizer 或 stride 改动视为一次新版本，重新校准。

# 9. 参考资料

- [Hugging Face：Perplexity of fixed-length models](https://huggingface.co/docs/transformers/perplexity)（定义、滑窗及 mask 重叠 token 的官方说明）
- [openai-community/gpt2 model card](https://huggingface.co/openai-community/gpt2)（模型用途、参数规模与 MIT 许可证）
- [KenLM 官方仓库](https://github.com/kpu/kenlm)
