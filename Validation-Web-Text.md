# Web 文本校验：WARC/WET 与 Common Crawl

[← 返回 Wiki 首页](Home)

Common Crawl 文件名看起来复杂，是因为它叠加了三层概念：gzip 压缩、WARC 记录容器、WET 正文子集。这篇文档逐层拆开，并对应 pipeline/examples/data_processing/common_crawl/ 的实际实现。

# 1. .warc.wet.gz 到底是什么

| 层 | 含义 | 它解决什么问题 |
|-|-|-|
| .gz | gzip 压缩流 | 减少网络传输和存储体积；解压后才看到 WARC 字节 |
| WARC | Web ARChive，一串带 header 和 body 的记录 | 保存网页数据及来源、时间、类型等可追溯信息 |
| WET | WARC Encapsulated Text，是只保留网页抽取正文的 WARC 变体 | 避免训练前再次处理 HTML、图片等响应内容 |

因此，**外层格式是 gzip，解压后的容器格式仍是 WARC，内容语义是 WET**。WET 不是替代 WARC 的另一种二进制容器，而是使用 WARC 结构装载 conversion text。

# 2. 一条 WARC record 的结构

```text
WARC/1.0
WARC-Type: conversion
WARC-Target-URI: https://example.com/
WARC-Date: 2026-01-01T00:00:00Z
Content-Type: text/plain
Content-Length: 123

[恰好 123 个 body 字节]
```

记录不是靠“看到下一行 WARC/1.0”来切分，而是靠 Content-Length 精确读取 body。正文完全可能包含类似 header 的文本；如果按分隔字符串切，会把合法正文误认为下一条记录。一个 Content-Length 错误还会让后续所有记录边界一起错位。

# 3. Step 01：物理文件和容器校验

| 操作 | 为什么做 | 技术实现 | 输入 → 输出 |
|-|-|-|-|
| 检查后缀 | 快速发现拿错数据产品，但后缀不是最终证据 | `path.name.endswith(".warc.wet.gz")` | 路径 → 后缀是否符合约定 |
| 检查 gzip magic | 有人可能只把文件改名为 .gz；magic 是文件开头的真实格式标识 | 读取前 2 bytes，要求 `1f 8b` | 文件 → INVALID_GZIP_MAGIC 或继续 |
| 计算 SHA-256 | 为这批原始字节建立身份；搬运或入湖后可重新比对 | `hashlib.sha256().update(chunk)` | 全文件字节 → 64 位十六进制摘要 |
| 流式解压到 EOF | gzip 尾部保存 CRC32 和原始长度；只有读到末尾才能验证完整性 | `gzip.open(path, "rb")`，捕获 BadGzipFile、EOFError、OSError | gzip 流 → 解压字节或 GZIP_CORRUPT |
| 解析 WARC version/header | 证明 record 结构有效，避免把普通文本误当 WARC | `readline()`；version 只允许 WARC/1.0、WARC/1.1；header 按第一个冒号拆分 | 解压流 → version 与小写 header dict |
| 按 Content-Length 读取 | 精确维护记录边界并发现截断 | `_read_exact(stream, n)`，每次最多读 8 MiB | 流 + n → body bytes 或 TRUNCATED_WARC_BODY |

**CRC 是什么？**CRC32 是 gzip 内置的快速错误检测码，擅长发现传输和存储中的随机位错误，但不用于抵抗恶意篡改。SHA-256 更适合作为内容身份。二者作用不同：gzip 库验证 CRC，工程额外记录 SHA-256。

# 4. Step 02：只校验真正的训练正文

WARC 文件可能包含 warcinfo 等元数据 record。它们属于合法容器内容，但不是训练文本，因此计入 total 并标记 skipped；只有 `WARC-Type: conversion` 进入正文校验。

| 检查 | 原因 | 实现 |
|-|-|-|
| Target URI | 训练样本需要知道来自哪个网页；相对 URL 无法独立追踪 | `urllib.parse.urlsplit`，要求 http/https 且 netloc 非空 |
| Record ID | 同 URL 可被多次抓取，需要稳定记录标识 | 读取 `warc-record-id` |
| WARC Date | 时间影响网页版本、版权和时效性分析 | `datetime.fromisoformat`，要求 timezone |
| Content-Type | WET conversion 应是正文，不应混入图片或 HTML | 去掉参数后要求 `text/plain` |
| UTF-8 | 禁止坏字节被静默替换，保证正文可复现 | `body.decode("utf-8")` |
| 空文本和控制字符 | 空样本没有训练信号；NUL 等字符可能破坏下游 | `strip()` 与 `unicodedata.category` |

# 5. 为什么不先完整解压到目录

gzip 是单一压缩流，不像 ZIP 那样天然包含许多带路径的成员。用 `gzip.open` 边解压边解析可以避免生成巨大的临时 WET 文件，并把内存限制在当前 record。输出是一个 RawWarcRecord 迭代器，而不是一次性返回全部网页。

# 6. 哪些事情不属于基础有效性

语言识别、广告过滤、PII、NSFW、重复网页、低质量模板、毒性和版权策略非常重要，但它们回答“是否适合某个训练目标”，不是“WET 结构是否可正确读取”。应在基础有效性之后作为独立、可配置的质量与安全算子执行。

# 7. 运行方式与结果

```bash
uv run python -m pipeline.examples.data_processing.common_crawl.step_01_validate_file_format
uv run python -m pipeline.examples.data_processing.common_crawl.step_02_validate_data
```

Step 01 输出文件数、压缩字节数、SHA-256、WARC record 数和 record type 分布；Step 02 输出 valid、rejected、skipped 及可定位到 source_file + record_index + URL 的错误样例。
