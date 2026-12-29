---
title: "为什么 Arrow 和 DataFusion 会成为好搭档"
date: 2026-12-29T13:00:00+08:00
draft: false
translationKey: arrow-and-datafusion
summary: "把落盘层统一到 S3 和 Parquet 之后，分析型数据库还要面对内存格式转换和重复造查询引擎两个难题。本文从两者的分工讲起，拆解为什么以 Arrow 为内部数据模型的 DataFusion 能把读取、计算、扩展接口和传输串成一条低开销链路，并说明这套组合在落地时的边界。"
tags: [arrow, datafusion, storage, query-engine, observability]
categories: [deep-dive]
---

## 一句话先说清

Apache Arrow 是一套列式内存格式和传输规范，规定数据在内存里怎么排、在不同组件间怎么直接交换；Apache DataFusion 是一个用 Rust 写的嵌入式查询引擎，从一开始就拿 Arrow 作为内部数据模型。

两者绑在一起好用，核心就两点：DataFusion 不用自己发明一套私有内存格式，算子之间和对外扩展都直接传递 Arrow 批次；Arrow 有了 DataFusion 之后，也不再只是一份内存布局规范，而是配齐了 SQL 解析、查询优化和多线程向量化执行的能力。

## 落盘统一之后，剩下的两个麻烦

上一篇[为什么新一代分析型数据库都在选 S3 + Parquet](/zh-cn/posts/s3-and-parquet/)讲到，很多新的分析型数据库和可观测性后端都把持久化交给了对象存储和 Parquet。但把文件存下来只是前半段，真要做一套能查的系统，马上会遇到另外两个耗时耗力的工程问题。

一个是格式来回转换的开销。传统数据库、分析框架和客户端驱动各有各的内存结构：数据从文件解出来要转成引擎内部的格式，交给外部插件或 Python 分析又要转一次，通过 JDBC/ODBC 按行发给客户端再拆包转一次。数据量一大，大量 CPU 都花在了序列化和拷贝上，真正做过滤和聚合的时间反而占小头。

另一个是查询引擎本身很难从零写好。SQL 解析、类型检查、列裁剪、谓词下推、Join 重排、多线程流水线调度、内存限额与溢出落盘，每一块都是硬骨头。每个做时序库、日志库或宽事件后端的团队都自己重写一套，周期动辄以年计。

Arrow 针对第一个问题，DataFusion 针对第二个问题。

## Arrow 和 DataFusion 各自做什么

先分清两者的边界，后面才好理解它们为什么合得来。

**Apache Arrow** 不是数据库，也不是磁盘文件格式。它定义的是数据在内存里的列式排布方式，基本单位是 `RecordBatch`（一组行数相同的列数组 `Array`）：

- 同一列的值紧挨着放在连续内存里，空值用单独的位图标记，变长字符串用偏移量数组配连续字节区。这种布局缓存命中率高，CPU 可以用 SIMD 指令成批处理，不用像行式对象那样逐条跳指针。
- 只要两个组件都认这套布局，同机跨语言或跨进程交接数据时（通过 C Data Interface 或共享内存）直接传指针和元信息就行，省掉复制和反序列化。
- 跨网络传输时，配套的 Arrow Flight / Flight SQL 基于 gRPC 直接流式发送 Arrow 批次，省去了传统 JDBC/ODBC 按行打包拆包的开销。

**Apache DataFusion** 则不是一个打包好的独立数据库，而是一套可嵌入的 Rust 查询引擎库。它原本就在 Apache Arrow 仓库里孵化，2024 年 4 月独立为 Apache 顶级项目。

它和传统一体化数据库最大的差别在于开放的扩展架构（ACM SIGMOD 2024 论文 *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* 总结了它的十余个扩展点）：

- 通过 `TableProvider` 和 `CatalogProvider`，可以把 Parquet、Iceberg、内存缓冲区或自定义存储接成逻辑表；
- 通过 `ObjectStore` 抽象直接对接 S3 协议对象存储和本地磁盘；
- 通过 `OptimizerRule`、`PhysicalOptimizerRule` 和 `ExecutionPlan`，把自定义的索引下推、分区裁剪或专用算子插进优化与执行阶段；
- 支持自定义 UDF/UDAF，也可以绕开 SQL，把 PromQL、日志查询或自定义 DSL 翻译成逻辑计划交给它执行。

加上 Rust 没有 GC 停顿、内存行为可控，宿主系统可以把 DataFusion 直接当库嵌进进程，只把精力放在写入路径、索引和业务语义上。

## 为什么它们不只是"能配合"，而是真的顺手

市面上支持导入导出 Arrow 的引擎不少，但 DataFusion 和 Arrow 的关系更紧一层，差别主要在三个地方。

**第一，Arrow 是 DataFusion 的内部格式，而不是外围适配层。** 很多传统引擎为了兼容生态，只在输入输出边界把自己的内部结构转成 Arrow，算子执行时仍然跑在私有格式上，多了一道转换开销。DataFusion 从第一行代码起就用 `RecordBatch` 驱动整条流水线（`SendableRecordBatchStream`），Filter、HashAggregate、Sort、Join 每个算子收发的数据结构完全一致，底层计算也直接调用 Arrow Rust 库（`arrow-rs`）里的向量化内核。

**第二，Arrow 让 DataFusion 的"可嵌入"真正落了地。** DataFusion 的卖点是允许宿主系统插自己的数据源、函数和算子。如果这些扩展接口传递的是引擎私有类型，接一个外部数据源、写一个自定义聚合函数、或者把结果交给 Python 和下游服务，每条边界都要写胶水代码。统一用 `RecordBatch` 当接口契约后，扩展点里拿到的就是标准列式批次，查完的结果可以直接走 Arrow Flight 发出去，也可以经 C Data Interface 交给其他语言。

**第三，顺着 Rust 生态把 S3 + Parquet 到客户端的链路接上了。** 同属 Arrow Rust 生态的 `parquet-rs` 读出列块后直接解码为 `RecordBatch`，同时接收 DataFusion 下推的列裁剪、Row Group 统计过滤和 Page Index 跳读。整条路径如下：

```text
对象存储 (S3) 中的 Parquet 文件
        │  Range GET + Footer 剪枝 + 列裁剪
        ▼
  parquet-rs ──▶ 解码为 Arrow RecordBatch
        │
        ▼
  DataFusion 执行流水线 (Filter → HashAggregate → Sort)
        │  算子间传递 RecordBatch，复用 arrow-rs 向量化内核
        ▼
  Arrow Flight / Flight SQL / C Data Interface
        │
        ▼
  看板 / BI / Python / 上游服务
```

和上一篇合起来看，新一代分析型数据库常见的分层分工大概是这样：

| 层次 | 常见标准件 | 承担的职责 |
|---|---|---|
| 持久化存储 | 对象存储（S3 协议） | 低成本、高持久、存算分离 |
| 落盘文件格式 | Apache Parquet | 列裁剪、高压缩、块级统计剪枝 |
| 表格式与元数据 | Apache Iceberg / Manifest | 快照隔离、分区演化、原子提交 |
| 内存与传输 | Apache Arrow / Arrow Flight | 列式内存布局、跨组件交换、批次网络传输 |
| 查询规划与执行 | Apache DataFusion | 优化器、多线程并行执行、模块化扩展 |

以前造数据库要从磁盘块一路写到客户端驱动，现在每一层都有公开、独立演进的组件可拼，团队可以只补齐自己场景最关键的那一层。

## 放到可观测性里看：一个具体例子

接着上一篇[为什么新一代分析型数据库都在选 S3 + Parquet](/zh-cn/posts/s3-and-parquet/)的支付服务往下看。

支付链路通过 [OpenTelemetry](/zh-cn/posts/open-telemetry/) 持续产生[宽事件](/zh-cn/posts/wide-events/)，历史数据已经按批次写成 Parquet 落在对象存储里。但线上排查还有个绕不开的需求：查故障时既要回溯 25 天前的历史记录，又要能立刻查到最近 10 秒刚写进来、还没刷成 Parquet 的热数据，而且要按 `payment.channel`、`service.version` 算延迟分位数和错误率。

用 Arrow + DataFusion 搭查询层，大致是这么做的：

1. 摄入节点收到的实时事件不会逐条暴露给查询，而是按短窗口（比如几百毫秒或攒够几千行）在内存里打包成小型 Arrow `RecordBatch`，放进热缓冲区。
2. 团队实现一个自定义 `TableProvider`，把"内存热缓冲区里的批次"和"S3 上对应时间范围的历史 Parquet 文件"挂到同一张逻辑表下面。
3. 工程师按[可观测性是什么](/zh-cn/posts/what-is-observability/)里的排查路径查询 `service.version = '2.4.1'` 且 `http.response.status_code = 502` 的记录，只取 `timestamp`、`tenant.id`、`downstream.duration.ms`、`error.type` 四列。DataFusion 自动把时间范围、过滤条件和列裁剪同时下推给热、冷两路数据源。
4. 历史数据经 `Range GET` 跳过无关 Row Group 后解码成 `RecordBatch`，热数据直接交出内存里的 `RecordBatch`，两路数据在同一个多线程聚合算子里合并算出结果，最后经 Arrow Flight 返回给看板或排查脚本。

两套数据源不需要维护两套查询代码，团队也不用自己重写 SQL 优化器和分位数聚合器。

## 落地时绕不开的几个边界

省去了重写执行引擎的成本，不代表把 DataFusion 引进项目就万事大吉，实际落地有四个很具体的问题要自己扛：

- **它只管查询执行，不管存储和分布式调度**。DataFusion 提供的是单机多线程查询引擎。写入 WAL、小文件 Compaction、跨节点任务拆分与容错、权限和多租户隔离，都要宿主系统自己实现，或者再搭配其他组件。
- **高基数聚合很容易打爆内存**。可观测性查询经常按 `user.id`、`trace_id` 这类高基数维度做 `GROUP BY` 或 Join，内存涨得非常快。上线前必须配好内存池限额（MemoryPool）、合理的批次行数，并验证溢出落盘（spill-to-disk）路径，避免一条宽范围查询把节点拖 OOM。
- **过小的批次和频繁变动的宽表会拖慢执行**。向量化计算依赖几千行一批、列类型稳定的连续数组。如果热缓冲切得太碎（每批只有几十行），或者宽事件里动不动冒出几百个稀疏且动态新增的列，批次合并和 schema 对齐很快就会变成新的 CPU 热点。
- **深度扩展意味着升级适配成本**。只用高层 SQL 或 DataFrame API 时升级比较省心；如果实现了大量内部 trait（比如自定义物理算子和优化规则），DataFusion 社区迭代很快，每次跨大版本升级都需要预留重构和回归测试时间。

## 几个常见误解

- **"Arrow 和 Parquet 二选一就行"**。两者解决不同阶段的问题：Parquet 面向落盘存储，重点是压缩比和块级跳读；Arrow 面向内存计算，重点是连续布局和低开销访问。通常是落盘用 Parquet，读进内存变成 Arrow。
- **"用了 Arrow 就全程零拷贝"**。零拷贝主要省掉跨组件、跨语言时的格式转换和整块复制。但从 Parquet 解压解码、过滤后重组紧凑数组，以及走网络把字节发出去，该分配和拷贝的内存一样少不了，性能调优还是要看真实 profile。
- **"不写 Rust 就用不了 DataFusion"**。核心库确实是 Rust，但官方有 Python 绑定，也可以把查询节点包成独立的 Arrow Flight SQL 服务供其他语言调用，或者在进程内通过 C Data Interface 交换批次。
- **"换上 Arrow + DataFusion 查询就能快一个数量级"**。对百万行以上的列式扫描和聚合确实提升明显；但如果慢是因为对象存储堆了太多小文件、没做好分区和索引，或者场景本来就是毫秒级单行点查点改（OLTP），换执行引擎救不了场。

## 小结

Arrow 和 DataFusion 成为好搭档，不是因为概念新，而是分工刚好咬在一起：Arrow 用统一的列式内存和传输格式去掉了组件间的转换成本，DataFusion 直接以这套格式为内核，把优化器和多线程向量化执行做成了可嵌入的 Rust 组件库。放在 S3 和 Parquet 之上，存储、文件、表格式、内存和执行各司其职，做分析型数据库或可观测性后端不再需要一切从零手写。同时也要把预期放平：它解决的是查询执行，数据怎么写稳、小文件怎么合并、高基数查询的内存怎么兜底，依然是宿主系统自己的功课。

## 延伸阅读

- [Apache Arrow 官方文档 — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Apache Arrow 官方文档 — Arrow Flight RPC](https://arrow.apache.org/docs/format/Flight.html)
- [Apache Arrow 官方文档 — Arrow Flight SQL](https://arrow.apache.org/docs/format/FlightSql.html)
- [Apache DataFusion 官方文档 — Introduction & User Guide](https://datafusion.apache.org/user-guide/introduction.html)
- Andrew Lamb et al., *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine*（ACM SIGMOD 2024）
