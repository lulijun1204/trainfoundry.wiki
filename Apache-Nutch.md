# Apache Nutch：通用爬虫框架

[← 返回 Wiki 首页](Home)


# 1. 一句话定位

Apache Nutch 是一个面向大规模、可持续、可扩展网页抓取的**搜索引擎式爬虫框架**。它以 CrawlDb 保存 URL 长期状态，以 Segment 保存每轮抓取快照，用 Hadoop MapReduce 执行注入、调度、抓取、解析、状态合并、链接反转、去重和索引，并用插件系统替换协议、解析器、URL 规则、评分和索引后端。

Nutch 的核心不是“给一个 URL 返回正文”的轻量 SDK，而是维护一个会跨轮次演化的 Web Crawl 状态机。它适合宽度优先或带评分的批量爬取、搜索引擎索引、网页归档和语料采集底座。

# 2. 定位与能力边界

| 维度 | Nutch 内建能力 | 边界或外部依赖 |
|-|-|-|
| 抓取范围 | 从种子、Sitemap 和解析出的 Outlink 持续扩展 URL Frontier | 不会自动判断业务真正需要哪些页面；范围由 URL Filter、Normalizer、评分和种子质量决定 |
| 协议与网页 | HTTP、HttpClient、OkHttp、FTP、file，以及 HtmlUnit/Selenium 等插件 | 复杂登录、验证码、强反爬和高交互 SPA 并非开箱即用；浏览器协议插件成本高且需专项调优 |
| 礼貌抓取 | robots.txt、Crawl-Delay、按 Host/Domain/IP 队列、并发和请求间隔控制 | 合法性、版权、个人信息和站点 ToS 仍需使用方治理 |
| 内容处理 | HTML、Tika、Feed、JS、ZIP 等解析器；抽取文本、元数据和链接 | 不是 LLM 数据清洗系统；语言质量、PII、毒性、语义去重等应交给 Data-Juicer 等后处理 |
| 规模 | 本地模式和 Hadoop 分布式 MapReduce；CrawlDb、Segment、LinkDb 支持批式大规模处理 | 不是低延迟实时爬虫；每一阶段通常是独立批任务，作业启动与 Shuffle 成本明显 |
| 索引与归档 | Solr、Elasticsearch、OpenSearch、Kafka、RabbitMQ、CSV 等 IndexWriter；可导出 WARC | 内部 Segment 默认是 Hadoop SequenceFile 结构，WARC 是后续导出，不是核心抓取阶段的原生唯一存储 |
| 运维 | 命令行、作业 Counter、错误与延迟指标、锁文件、批次目录 | 没有完整 Web 控制台、租户、审批、任务 SLA 和弹性编排；通常由 Hadoop/YARN 和外部调度平台承担 |

**适合。** 多轮站点爬取、网页搜索索引、公共网页归档、构建大规模原始语料，以及需要精细控制 robots、Host 级限速、抓取周期和链接评分的场景。

**不适合直接替代。** Scrapy/Crawlee 式快速业务采集脚本、Playwright 式复杂页面自动化、流式消息采集、语料质量清洗和模型训练。

# 3. 总体架构与状态循环

```mermaid
flowchart LR
    S[Seed / Sitemap] --> I[Injector]
    I --> C[(CrawlDb: URL 状态)]
    C --> G[Generator: 到期与评分选择]
    G --> SG[(Segment / crawl_generate)]
    SG --> F[Fetcher: robots + Host 队列 + Protocol]
    F --> SF[(crawl_fetch + content)]
    SF --> P[ParseSegment: Parser + ParseFilters]
    P --> SP[(crawl_parse / parse_text / parse_data)]
    SP --> U[CrawlDb Update]
    U --> C
    SP --> L[LinkDb: 反转 Outlinks]
    L --> X[IndexingJob / WARC Export]
    P -->|新 Outlinks| U
```

一次 Crawl Round 的主干是 `generate → fetch → parse → updatedb`。解析得到的新链接以 `STATUS_LINKED` 进入 CrawlDb，等待下一轮被 Generator 选中。LinkDb、Dedup 和 Index 可以每轮执行，也可以积累多个 Segment 后统一执行。

# 4. 代码组织结构

| 目录或文件 | 职责 | 阅读重点 |
|-|-|-|
| `src/bin/nutch` | 命令分发与 Java/Hadoop 启动器 | 把 `inject/generate/fetch/parse/updatedb/index` 映射到 Java Main Class；根据是否存在 `*.job` 选择本地或 Hadoop 模式 |
| `src/bin/crawl` | 端到端抓取循环脚本 | 种子注入、轮次循环、Segment 选择、LinkDb、Dedup、可选索引 |
| `src/java/org/apache/nutch/crawl/` | URL 状态、注入、生成 FetchList、CrawlDb/LinkDb 和调度 | `CrawlDatum`、`Injector`、`Generator`、`CrawlDbReducer` |
| `src/java/org/apache/nutch/fetcher/` | 队列式并发抓取、Host 礼貌性与 Fetch 输出 | `Fetcher`、`FetcherThread`、`FetchItemQueues`、`QueueFeeder` |
| `src/java/org/apache/nutch/protocol/` | 协议抽象和 robots 接口 | `Protocol`、`ProtocolFactory`、`RobotRulesParser` |
| `src/java/org/apache/nutch/parse/` | MIME 到 Parser 路由、解析执行、Outlink 与 Parse 数据结构 | `ParseSegment`、`ParserFactory`、`ParseUtil` |
| `src/java/org/apache/nutch/net/` | URL Filter、Normalizer 和豁免规则接口 | 多个抓取阶段会按不同 Scope 调用同一类扩展点 |
| `src/java/org/apache/nutch/indexer/` | 把 CrawlDb、Segment、LinkDb Join 为 NutchDocument 并写后端 | `IndexingJob`、`IndexerMapReduce`、`IndexingFilters`、`IndexWriters` |
| `src/java/org/apache/nutch/plugin/` | 插件清单解析、依赖检查、ClassLoader、扩展点注册与懒加载 | `PluginRepository`、`PluginDescriptor`、`ExtensionPoint` |
| `src/plugin/` | 协议、解析、URL 规则、评分、索引后端等 78 个插件目录 | 每个插件的 `plugin.xml`、`build.xml` 与实现代码 |
| `conf/` | Nutch/Hadoop/日志/插件配置 | `nutch-default.xml` 是全量默认值，生产修改写入 `nutch-site.xml` |
| `ivy/ivy.xml` | Apache Ivy 依赖 | Hadoop、Tika、crawler-commons、WARC 等 |
| `build.xml`、`default.properties` | Ant 构建、runtime 组装和版本参数 | 当前要求 Java 17+，Hadoop 3.5.0，版本 1.23-SNAPSHOT |

当前核心 Java 类约 220 个、插件 Java 类约 317 个、插件目录 78 个，主代码约 9 万行。阅读时不必逐插件遍历，优先掌握 CrawlDb/Segment 状态模型、Fetcher 队列和 Plugin Extension Point。

# 5. 关键数据结构

## 5.1 CrawlDb 与 CrawlDatum

CrawlDb 是 `URL → CrawlDatum` 的持久状态表，物理上是 Hadoop MapFile/SequenceFile 体系。`CrawlDatum` 保存状态、下次/本次抓取时间、重试次数、抓取间隔、分数、内容签名、修改时间和任意 Metadata。

| 状态组 | 代表状态 | 含义 |
|-|-|-|
| 数据库状态 | `DB_UNFETCHED`、`DB_FETCHED`、`DB_GONE`、`DB_DUPLICATE`、`DB_ORPHAN` | URL 在长期 CrawlDb 中的当前状态 |
| 本轮抓取状态 | `FETCH_SUCCESS`、`FETCH_RETRY`、`FETCH_GONE`、`FETCH_NOTMODIFIED`、重定向 | Fetcher 在某个 Segment 内产生的事件 |
| 中间事件 | `INJECTED`、`LINKED`、`SIGNATURE`、`PARSE_META` | 种子、新发现链接、签名或解析元数据 |

`CrawlDbReducer` 把旧 DB 状态、本轮 Fetch 状态、解析签名、新 Outlink 和 Parse Meta 归并为新的 CrawlDatum，并通过 `FetchSchedule` 更新下一次抓取时间。这是多轮状态机真正“闭环”的位置。

## 5.2 Segment

Segment 是某一轮抓取的不可变批次目录，常见子目录包括：

| 子目录 | 内容 |
|-|-|
| `crawl_generate` | Generator 生成的 URL FetchList 和对应 CrawlDatum |
| `crawl_fetch` | 抓取结果状态 |
| `content` | 原始响应内容与 Metadata，是否保存由 `fetcher.store.content` 控制 |
| `crawl_parse` | 解析状态和用于 CrawlDb 更新的 Outlink/签名事件 |
| `parse_text` | 解析出的正文文本 |
| `parse_data` | 标题、Outlink、Content Metadata、Parse Metadata 等 |

Segment 使抓取、解析、索引解耦：同一批原始内容可以重新解析或重新索引，而不必再次访问网站。

## 5.3 LinkDb 与 HostDb

解析器产生的是“源页面 → Outlinks”。`LinkDb` 通过 MapReduce 反转为“目标页面 → Inlinks”，供锚文本索引、链接分析和评分使用。`HostDb` 则聚合 Host 级抓取状态、DNS/连接失败和统计量，可通过 JEXL 表达式动态调整每 Host 的 URL 上限与抓取延迟。

# 6. 端到端执行流程

## 6.1 启动与命令路由

`bin/nutch` 是通用启动器。若 runtime 下存在 `*nutch*.job`，使用 `hadoop jar` 运行分布式任务；否则组装 conf、lib 和 plugins Classpath，用本地 JVM 执行。命令名被映射到具体 Tool，例如 `inject → Injector`、`generate → Generator`、`fetch → Fetcher`、`parse → ParseSegment`。

`bin/crawl` 是 Shell 编排器，不是单个 Java Job。它将各阶段作为独立命令串联，并用退出码、CrawlDb 锁和 Segment 目录控制流程。

## 6.2 Inject：种子进入 CrawlDb

1. `InjectMapper` 同时读取旧 CrawlDb 和种子文本；种子每行是 URL，可带 Tab 分隔的 Metadata。
2. 按 Inject Scope 执行 URL Normalizer 和 URL Filter。
3. 创建 `STATUS_INJECTED` CrawlDatum，设置分数、抓取间隔和抓取时间；评分插件可以调整初始分数。
4. `InjectReducer` 按 URL 合并旧记录和新种子，根据 `db.injector.overwrite/update` 决定保留、覆盖或只更新 Metadata。
5. 新种子最终变为 `DB_UNFETCHED`，写回 CrawlDb/current。

## 6.3 Generate：选择本轮要抓的 URL

1. `SelectorMapper` 读取 CrawlDb，检查 URL Filter、FetchSchedule、生成锁、状态、最小分数、抓取间隔和可选 JEXL 条件。
2. `ScoringFilters.generatorSortValue` 计算排序值，Map 输出以倒序分数排序。
3. `SelectorReducer` 执行 TopN、每 Host/Domain 最大 URL 数、HostDb 动态表达式和多 Segment 分配。
4. `partitionSegment` 再按 Host/Domain/IP 分区，并在分区内按 URL Hash 排序，生成 `crawl_generate`。每个分区对应一个 Fetcher Map Task，保证同一 Host 的礼貌策略不会被多个任务破坏。

仓库自带 `bin/crawl` 调用 Generator 时显式传入 `-noFilter`，其假设是 URL 已在注入、解析和 CrawlDb 更新阶段完成过滤。若用户绕过标准链路或过滤规则变更，需要确认这一行为是否符合预期。

## 6.4 Fetch：队列式并发抓取

`Fetcher.InputFormat` 明确禁止切分单个 FetchList 文件，一个文件只进入一个 Mapper。Mapper 内部采用“一个 QueueFeeder + 多个 FetcherThread”的生产者/消费者模型：

1. QueueFeeder 从 FetchList 持续补充 FetchItemQueues，使内存中的待抓数量保持在“线程数 × queue depth multiplier”附近。
2. FetchItemQueues 按 Host、Domain 或 IP 建立队列，每个队列维护并发数、上次请求结束时间、Crawl-Delay、异常次数和在途请求。
3. FetcherThread 取得可运行条目，通过 ProtocolFactory 选择协议插件。
4. 协议插件先取得 robots 规则。禁止 URL 直接输出 ROBOTS_DENIED；503/429 可推迟整个队列；robots Crawl-Delay 会更新队列延迟，并受到最小/最大阈值保护。
5. 执行 HTTP/FTP 等请求，根据 SUCCESS、MOVED、RETRY、GONE、NOTMODIFIED 等 ProtocolStatus 更新 CrawlDatum，并处理重定向、吞吐阈值、总时限和挂起线程。
6. 将 CrawlDatum、Content 以及可选的即时 Parse 结果写入 Segment。默认 `fetcher.parse=false`，因此标准脚本会另起 Parse Job。

动态带宽控制可以增加或停用 FetcherThread，但不会突破每队列并发和延迟约束。队列异常超过阈值时，Fetcher 会清空该 Host 剩余 URL，避免坏站点拖垮整个批次。

## 6.5 Parse：正文、元数据和 Outlink

1. `ParseSegmentMapper` 读取 Segment/content，检查 Fetch 状态和截断策略。
2. `ParserFactory` 根据 Content-Type 和 `parse-plugins.xml` 找 Parser；`ParseUtil` 在可配置超时内执行，防止损坏文档永久占用线程。
3. Parser 输出 ParseText、ParseData 和 Outlinks；HTML Parse Filter 可继续修改元数据和链接。
4. Outlinks 再经过 Normalizer、URL Filter、内外链策略、数量和长度限制，并由 ScoringFilter 计算初始分数。
5. Mapper 输出正文、ParseData、签名和 `STATUS_LINKED` 事件；Reducer 合并同 URL 的多条解析结果。

## 6.6 UpdateDb：完成状态闭环

`CrawlDb.update()` 同时读取旧 CrawlDb/current、Segment/crawl_fetch 和 crawl_parse，以 URL 为 Key 做 Reduce。Reducer 选择本轮 FetchDatum、签名和链接事件，调用 FetchSchedule 更新抓取周期，将成功、404、重定向、重试和 Parse Failed 转换成长期 DB 状态，并允许新 Outlink 加入 CrawlDb。作业成功后用临时目录原子替换 `current`，同时保留可配置备份。

## 6.7 LinkDb、Dedup 与 Index

`invertlinks` 读取 Segment/parse_data，把每个 Outlink 转为目标 URL 的 Inlink 集合。`dedup` 根据内容签名标记重复 CrawlDatum，可按 none/host/domain 分组。`IndexingJob` 把 CrawlDb、FetchDatum、ParseText、ParseData、Content 和 LinkDb 按 URL Join，依次执行 IndexingFilter 与 ScoringFilter，生成 `NutchDocument`，再交给启用的 IndexWriter 插件。

如果目标是网页归档或大模型语料，而不是搜索后端，可以使用 `warc`、`dump` 或 `commoncrawldump` 从 Segment 导出原始响应与文本，再进入下游清洗链路。

# 7. 核心模块逻辑解析

## 7.1 FetchSchedule：决定何时再抓

`FetchSchedule` 把抓取周期从 Generator 的简单时间判断中抽象出来。默认实现使用固定间隔；Adaptive 实现可根据成功、未修改和失败结果增减间隔；MimeAdaptive 可按 MIME 类型设置策略。Generator 调用 `shouldFetch()` 选取到期 URL，CrawlDbReducer 调用 Schedule 更新下一次时间。

## 7.2 URL Normalizer 与 URL Filter：控制 Frontier 质量

Normalizer 负责 canonicalization，例如协议、Host、尾斜杠、Query 参数和 Regex 改写；Filter 负责允许或拒绝 URL，例如 Domain allow/deny、Regex、Prefix、Suffix、长度和格式校验。它们按 Inject、Generate、Fetch、Parse、CrawlDb、Index 等 Scope 执行，配置错误可能导致 URL 爆炸、重复或越界抓取。

这两个组件只作用于 URL 字符串，不等价于内容质量过滤。网页正文是否适合作为训练语料仍需后续处理。

## 7.3 Protocol 与 robots

`ProtocolFactory` 通过插件扩展点按 URL scheme 找 Protocol。Protocol 同时提供 `getRobotRules()` 和 `getProtocolOutput()`，使 robots 判断发生在真正下载前。HTTP 相关实现复用 `crawler-commons` 解析 robots，FetcherThread 负责把 Crawl-Delay 映射到队列调度。

## 7.4 Parser 与 Parse Filter

Parser 面向 MIME/扩展类型产生统一 ParseResult；Parse Filter 在 HTML DOM 或解析结果上做二次增强。`parse-tika` 提供广泛文档类型解析，`parse-html` 负责网页文本、标题和链接，`parse-metatags`、`headings` 等插件补充字段。Parser 超时通过 Future 取消，降低坏文档导致作业阻塞的风险。

## 7.5 ScoringFilter：把策略注入各阶段

评分不是单一 PageRank 模块，而是贯穿 Inject、Generator、Parse、CrawlDb Update 和 Index 的扩展链。不同插件可以设置种子分、链接传播、深度衰减、OPIC、孤儿惩罚、相似度或 Metadata 分数。Generator 最终按照组合后的 sort value 选择 URL，因此评分策略直接决定爬虫预算花在哪里。

## 7.6 PluginRepository：扩展系统

启动时 `PluginRepository` 扫描 `plugin.folders` 下的 `plugin.xml`，应用 `plugin.includes/excludes`，检查依赖缺失和循环依赖，注册 Extension Point 与 Extension。插件实例和扩展实例按需创建，并通过各自 ClassLoader 隔离依赖；激活后的实例会缓存复用。

| 核心扩展点 | 用途 |
|-|-|
| `Protocol` | 增加抓取协议或浏览器实现 |
| `Parser` / `HtmlParseFilter` | 增加内容类型解析和 HTML 后处理 |
| `URLFilter` / `URLNormalizer` | 控制抓取范围与 URL 规范化 |
| `ScoringFilter` | 控制 URL 排序、链接传播和索引分数 |
| `IndexingFilter` / `IndexWriter` | 构造索引字段并写入外部后端 |
| `SegmentMergeFilter` | 控制 Segment 合并保留策略 |
| `NutchPublisher` / `Exchange` | 发布抓取事件和数据交换 |

## 7.7 Local 与 Distributed 模式

两种模式运行同一批 Tool 和 Mapper/Reducer。Local 模式由本地 JVM 和 Hadoop LocalJobRunner 执行，适合开发、小数据和调试；Distributed 模式通过打包的 `nutch-*.job` 调用 Hadoop/YARN，CrawlDb、Segment、LinkDb 通常位于 HDFS。Fetcher 的并行单元是 FetchList 分区/Map Task，每个 Task 内还有多线程，因此总并发约等于“Fetcher Map 数 × 每 Task FetcherThread 数”，但仍受队列限制。

# 8. 与 Common Crawl 的关系

Common Crawl 的主爬虫 CCBot 历史上以 Apache Nutch 为基础，并在 URL 选择、评分、云端运行和 WARC 产出等方面做了定制。因此理解上游 Nutch 可以掌握其基本状态机和 MapReduce 模型，但不能由本仓库直接推断 Common Crawl 当前所有生产参数和私有运维逻辑。

本仓库包含 `CommonCrawlDataDumper`、`WARCExporter` 等导出工具；这说明 Nutch 能产出 Common Crawl 风格归档，但“上游 Nutch + 默认配置”不等于完整 CCBot。

# 9. 关键配置与生产注意点

| 配置 | 作用 | 风险 |
|-|-|-|
| `http.agent.name` | User-Agent 产品标识与 robots 匹配 | 当前默认必须由使用方填写；为空不能作为合规生产配置 |
| `plugin.includes/excludes` | 决定实际加载哪些扩展 | 加载多个竞争 Protocol/Parser 或缺少依赖会造成行为异常 |
| `generate.max.count`、`generate.count.mode` | 限制每 Host/Domain 进入 FetchList 的 URL 数 | 过大会让头部站点占满预算，过小影响覆盖率 |
| `fetcher.queue.mode` | 按 Host/Domain/IP 建队列 | 与分区模式和站点部署结构不匹配会影响礼貌性或吞吐 |
| `fetcher.server.delay`、`threads.per.queue` | 控制同队列请求间隔和并发 | 并发大于 1 时 robots Crawl-Delay 的处理语义会变化，必须审慎 |
| `fetcher.store.content`、`fetcher.parse` | 决定保存原文及是否抓取时解析 | 影响存储、CPU、重解析能力和故障隔离 |
| `db.fetch.schedule.class` | 决定复抓周期 | 直接影响新鲜度、带宽成本和站点压力 |
| `parser.timeout`、`skip.truncated` | 限制异常文档解析成本 | 过紧会损失内容，过松会拖慢整个 Map Task |

生产上应先小规模运行并审计 CrawlDb 状态分布、Generator 拒绝 Counter、每 Host 抓取量、HTTP 状态、robots 拒绝、异常队列清空、解析成功率和新 Outlink 增长速度。爬虫“跑得快”不代表 Frontier 健康；URL 爆炸和重复往往在若干轮后才显现。

# 10. 扩展一个插件的最短路径

1. 选择 Extension Point，例如 Protocol、Parser、URLFilter 或 IndexWriter。
2. 在 `src/plugin/<plugin-name>` 创建 `plugin.xml`、`build.xml` 和 Java 实现，声明插件依赖及目标扩展点。
3. 在插件构建聚合配置中加入模块，执行 Ant 构建并生成 runtime。
4. 在 `nutch-site.xml` 的 `plugin.includes` 启用；如属于有序 Filter/Normalizer，配置对应 order 属性。
5. 先使用 `parsechecker`、`filterchecker`、`normalizerchecker` 或单元测试验证，再进入完整 Crawl Round。

# 11. 建议阅读顺序

1. `src/bin/crawl`：先建立完整阶段感。
2. `CrawlDatum.java`：理解状态机和持久字段。
3. `Injector.java`、`Generator.java`：理解 URL 如何进入 Frontier 和被选中。
4. `Fetcher.java`、`FetcherThread.java`、`FetchItemQueues.java`：理解礼貌性和并发。
5. `ParseSegment.java`、`ParserFactory.java`：理解内容解析与新链接发现。
6. `CrawlDb.java`、`CrawlDbReducer.java`：理解多轮闭环。
7. `PluginRepository.java` 和 `nutch-extensionpoints/plugin.xml`：理解可扩展性。
8. `IndexerMapReduce.java`：最后理解搜索索引或归档输出。

# 12. 总结

Nutch 的核心价值是把网页抓取建模为一个可恢复、可评分、遵守 Host 礼貌约束的**长期 URL 状态循环**：CrawlDb 管状态，Generator 管预算，Fetcher 管网络与礼貌性，Parser 管内容和链接发现，CrawlDbReducer 关闭反馈环，插件系统让协议、规则、评分和输出可以替换。

若目标是建设大模型语料链路，合理分工是：**Nutch 负责抓取和原始归档，WARC/文本导出负责交接，Data-Juicer 负责清洗、去重、质量评估与数据集产出**。二者互补，而不是同类替代。
