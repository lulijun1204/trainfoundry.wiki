# 文本校验：JSONL、UTF-8、Arrow 与 Lance

[← 返回 Wiki 首页](Home)

这篇文档面向第一次接触训练数据处理的读者。目标不是背检查项，而是理解一条文本为什么能被稳定地读成训练样本，以及代码怎样证明这一点。示例对应 WikiText，代码位于 pipeline/examples/data_processing/wikitext/。

# 1. 先建立整体认识

```text
磁盘字节 → UTF-8 字符串 → JSON 对象 → 有效 text → 规范化 text → Arrow RecordBatch → Lance 数据集
```

每个箭头都是一种契约。文件存在不代表字节可解码；能解码不代表 JSON 合法；JSON 合法不代表有 text；text 存在也不代表它不是空白。校验的目的，是把错误精确定位到出问题的契约，而不是笼统地说“这行坏了”。

# 2. 文件格式是什么

| 概念 | 含义 | 容易混淆的点 |
|-|-|-|
| byte | 磁盘保存的是 0～255 的字节 | 磁盘中没有天然的“汉字”或“字符串” |
| UTF-8 | 把 Unicode 字符编码成字节的规则 | 坏字节序列不能被严格解码；用 replacement character 静默替换会掩盖损坏 |
| JSON | 一个完整的对象、数组或标量文档 | 整个文件通常只能有一个顶层 JSON 值 |
| JSONL | JSON Lines；一行一个独立 JSON 值 | 换行就是记录边界，因此空行和行号有业务意义 |
| Arrow | 列式内存格式，schema 明确，适合批处理 | 它是运行时数据表示，不等于数据库 |
| Lance | 基于 Arrow 的持久化列式数据集格式 | 它是本工程标准化后的落盘格式，不是原始 WikiText 格式 |

**为什么 JSONL 常用于训练语料？**一行坏了时仍能定位到具体行，读取时也可以逐行流式处理，不必把整个文件载入内存。代价是正文如果包含换行，必须由 JSON 字符串转义保存，不能随意跨物理行。

# 3. Step 01：保留原始证据并读取

| 操作 | 为什么做 | 当前实现 | 输入 → 输出 |
|-|-|-|-|
| 按二进制逐行读取 | 先保留原始字节，解码失败时仍能回溯 split 和行号 | `Path.open("rb")`，遍历 file object | JSONL 文件 → raw_line: bytes |
| 严格 UTF-8 解码 | 避免把损坏字节静默替换成 �，否则文本内容已经变了却可能不被发现 | `raw_line.decode("utf-8")`，捕获 `UnicodeDecodeError` | bytes → str 或 INVALID_UTF8 |
| 解析单行 JSON | 证明引号、转义、括号等语法完整 | `json.loads(line)`，捕获 `JSONDecodeError` | str → Python value 或 INVALID_JSON |
| 记录来源位置 | 质量报告必须能回到原始数据修复，而不能只给总数 | `enumerate(stream, start=1)`，保存 split、line_number、raw_bytes | 物理位置 → RawRecord |

读取阶段不直接丢弃坏行。否则最后只知道少了数据，却不知道少的是哪一行、为什么少。

# 4. Step 02：逐行有效性校验

| 检查 | 原因 | 实现方法 | 失败含义 |
|-|-|-|-|
| 顶层必须是 object | 数组或数字无法按约定字段读取 | `isinstance(value, dict)` | NOT_AN_OBJECT |
| 必须存在 text | 训练算子需要固定输入字段 | `"text" in value` | MISSING_TEXT |
| text 必须是字符串 | 数字、null、对象不能直接 tokenization | `isinstance(text, str)` | TEXT_NOT_STRING |
| 不能只有空白 | 空样本会消耗行数和 batch 位置，却不提供训练信号 | `text.strip()` | EMPTY_TEXT |
| 禁止异常控制字符 | NUL 等不可见字符可能破坏下游协议、日志或 tokenizer；换行、回车、Tab 可保留 | `unicodedata.category(c) == "Cc"` | CONTROL_CHARACTER，并报告 U+XXXX |

**有效性与质量的区别。**“text 是非空字符串”是硬有效性；“至少 20 个词”“必须是英文”“重复率低于 0.3”依赖训练目标，是可配置质量策略。把两者混在一起，会误删短标题、代码、多语言或特殊任务数据。

# 5. Step 03：为什么还要标准化

Unicode 允许视觉相同的字符有不同码点组合。例如 é 既可能是一个码点，也可能是 e 加组合重音。若不统一，字符串比较、去重和 tokenizer 统计会得到不同结果。当前实现用 `unicodedata.normalize("NFC", text)` 选择 NFC 表示，再用 `strip()` 去除首尾空白。

WikiText 还保留了分词痕迹，例如 ` @-@ `、` @,@ `、` @.@ `。代码用 `str.replace` 恢复自然标点。这个规则是 WikiText 特定标准化，不应无条件套到所有文本数据。

# 6. Step 04：Arrow 与 Lance 怎样衔接

| 步骤 | 调用 | 输入 | 输出 |
|-|-|-|-|
| 固定 schema | `pa.schema` | 字段定义 | text、source_split、source_line、is_heading、character_count |
| 分批转 Arrow | `pa.RecordBatch.from_pylist(rows, schema=ARROW_SCHEMA)` | 最多 1024 个标准化 dict | RecordBatch |
| 写 Lance | `lance.write_dataset(batch_iterator, output_path, schema=..., mode="overwrite")` | RecordBatch 迭代器 | 持久化 Lance dataset |
| 回读验证 | `lance.dataset`、`scanner`、`count_rows` | Lance 路径 | schema、行数和样例 |

RecordBatch 的意义是限制内存：任何时刻只保留一个小批次。Lance 直接消费迭代器，所以 clean + format 中间不必每一步落盘。

# 7. 如何运行和阅读结果

```bash
uv run python -m pipeline.examples.data_processing.wikitext.step_01_inspect_raw
uv run python -m pipeline.examples.data_processing.wikitext.step_02_validate
uv run python -m pipeline.examples.data_processing.wikitext.step_03_clean_and_standardize
uv run python -m pipeline.examples.data_processing.wikitext.step_04_write_lance
uv run python -m pipeline.examples.data_processing.wikitext.step_05_read_lance
```

先看 issue_counts 判断错误类型和数量，再看 issue_samples 定位代表性原始行。标准化前后样例用于证明发生了什么变化；Lance 的 row count 和 schema 用于证明输出可被下游稳定消费。
