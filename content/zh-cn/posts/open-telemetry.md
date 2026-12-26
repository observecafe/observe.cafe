---
title: "OpenTelemetry 是什么"
date: 2026-12-26T10:00:00+08:00
draft: false
translationKey: open-telemetry
summary: "OpenTelemetry 是厂商中立的可观测性标准与工具集，统一了指标、日志、链路追踪的埋点 API、传输协议与字段约定。本文从它的诞生背景讲起，拆解 API、SDK、OTLP、Collector 与语义约定，并说明数据如何从应用流向任意后端。"
tags: [opentelemetry, observability, tracing, standards]
categories: [deep-dive]
---

## 一句话先说清

OpenTelemetry（常简称 OTel）是一套厂商中立的可观测性标准和开源工具集：它规定遥测数据怎么埋点、怎么传输、字段怎么命名，并提供统一的 SDK 与采集代理，把指标、日志、链路追踪从应用送进你选择的后端。

可以把它理解成可观测性世界里的"通用插座加集装箱标准"：过去每家厂商都有自己的插座形状和箱体尺寸，数据一旦接进去就和厂商绑定；OTel 把接口和包装方式统一了——货还是你的货，运往哪个仓库由你决定。

## 它为什么会出现

理解 OTel 要先看它结束的那段"标准分裂史"。

- 2016 年前后，Uber 发起 OpenTracing，想统一分布式追踪的 API：应用只面向标准接口写埋点，背后接 Jaeger 还是 Zipkin 由部署方决定。
- 2018 年，Google 推出 OpenCensus，同样做统一埋点库，但覆盖范围更大，指标和追踪都在里面。
- 两个项目重叠又竞争，用户被迫在两套标准之间选择。2019 年，它们合并为 OpenTelemetry，同年 5 月被 CNCF 接纳。
- 2021 年，追踪能力率先发布 1.0 稳定版，指标与日志在随后几年陆续补齐；2021 年 8 月项目进入 CNCF 孵化阶段。2026 年 5 月，OpenTelemetry 宣布毕业，成为 CNCF 最高成熟度级别的项目之一。

更早的痛点是厂商锁定：应用里写的是 A 厂商的 SDK，数据格式、采样方式、后端 API 全部绑死。想换后端——从商业 SaaS 换成自建 Jaeger/Tempo，或者换一家云厂商——埋点代码往往要全量重写，日志、指标、追踪还可能互相对不上。OTel 的初衷就是把"埋点"和"后端"解耦：埋点面向标准 API，数据走标准协议，后端谁都能接。

## 它到底统一了什么

OTel 不只是一个 SDK，它统一了四件事。

**统一的信号模型。** 指标（Metrics）、日志（Logs）、链路追踪（Traces）是三类核心信号，性能剖析（Profiles）等新信号也在加入。它们不是各采各的：同一条 Trace 里的 Span、同一次请求关联的日志和指标，带着相同的上下文与资源属性，可以互相跳转。这正是[可观测性是什么](/zh-cn/posts/what-is-observability/)一文里说的"三类信号要能互相下钻"，OTel 提供了实现这种关联的标准底座。

**统一的字段约定，即语义约定（Semantic Conventions）。** 光有格式还不够：A 厂商叫 `http.url`，B 厂商叫 `url`，数据照样对不上。OTel 规定了一组标准属性名，比如 `service.name`、`http.request.method`、`http.response.status_code`、`http.route`、`db.system`，HTTP、数据库、RPC、消息队列等常见场景都有对应约定。各家后端读到的是同一套词汇，看板和查询才能复用。

**统一的传输协议 OTLP。** OpenTelemetry Protocol 基于 Protobuf，可走 gRPC 或 HTTP，定义了信号如何编码、批量发送。任何后端只要实现 OTLP 就能接收，它已成为行业事实标准，主流可观测性平台普遍支持直接接入 OTLP。

**统一的采集管道 Collector。** 这是一个独立的代理程序（Go 编写），位于应用与后端之间，按"接收器（receiver）→ 处理器（processor）→ 导出器（exporter）"的管道工作：接收 OTLP 或其他格式，做批量、过滤、脱敏、补充属性、尾采样，再转发给一个或多个后端。

## 数据是怎么流动的

一次请求的典型路径是这样的：

应用进程内，API 负责定义"记什么"——Span、Meter、LogRecord；SDK 负责真正生成数据、采样并批量发送，同时附上 Resource，描述"这是谁产生的"，比如服务名、版本、实例 ID、部署环境。请求跨越服务边界时，trace ID、span ID 等上下文通过 W3C Trace Context 规定的 `traceparent` 请求头传播（该规范 2020 年成为 W3C 推荐标准）；下游服务取出上下文后接着创建子 Span，一条完整的 Trace 就此串起来。

```text
应用 A (SDK/Agent) ──OTLP──▶ Collector ──▶ 追踪后端 / 指标后端 / 日志后端
应用 B (SDK/Agent) ──OTLP──↗
```

Collector 通常有两种部署形态：

- **Agent**：和应用同机或同 Pod，比如 DaemonSet、Sidecar，就近接收、加工、转发。
- **Gateway**：独立部署在集群中，统一承接多个 Agent，负责集中式尾采样、路由和凭证管理。

下面是一个最小的 Collector 配置：

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
processors:
  batch:
  resource:
    attributes:
      - key: deployment.environment
        value: prod
exporters:
  otlp:
    endpoint: backend:4317
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlp]
```

代码也可以一行不改地接入。Java 应用把官方 Agent 挂到启动参数上，常见的 HTTP 框架、数据库客户端、RPC 调用就会被自动埋点：

```bash
java -javaagent:opentelemetry-javaagent.jar -jar payment-service.jar
```

## 一个具体例子

还是用上一篇那个支付失败率异常的故事。假设支付服务是 Java、订单服务是 Python：过去两家各自接了不同厂商的 SDK，追踪在 A 平台、指标在 B 平台、日志在 C 平台，出问题时只能靠时间戳和手工参数把三个平台拼起来。

用 OTel 改造后：

1. Java 支付服务直接挂自动埋点 Agent，Python 订单服务使用 OTel SDK，代码里只补少量业务属性，比如支付渠道、错误码。
2. 两个服务通过 `traceparent` 头传播上下文，网关 → 订单 → 支付 → 支付渠道的调用落在同一条 Trace 上，`service.name`、`http.route` 等标准属性齐全。
3. 所有信号走 OTLP 进入 Collector，统一补充 `deployment.environment`，做批量和"保留错误请求"的采样，再导出到团队自建的追踪后端和指标后端。
4. 排查时先在指标后端按版本、渠道切分，再用 Trace ID 跳到支付服务的 Span，最后关联同一条 Trace 的日志看清渠道超时的细节——和上一篇描述的调查路径完全一致。

将来想把商业 SaaS 换成自建平台，或者反过来，通常只需要修改 Collector 的 exporter 配置，应用里的埋点一行不用动。这就是"解耦"的实际价值。

## 几个常见误解

- **"OTel 就是个追踪工具"**：它覆盖指标、日志、追踪三类信号，Profiles 等新信号也在规范路上。追踪只是它最广为人知的部分。
- **"OTel 是一个后端或 APM 平台"**：不是。它不负责存储、查询、告警和可视化，这些是后端的事。OTel 解决的是"数据怎么采、怎么传"，更像邮政系统和标准包装箱，而不是邮局本身。
- **"接了 SDK 就有可观测性了"**：可观测性是系统属性。采样率怎么定、语义约定用哪些字段、Resource 标签是否完整、上下文传播有没有断、Collector 怎么规划，都决定数据能不能支撑下钻。埋点只是第一步。
- **"必须用 Collector"**：不是，SDK 可以直接把 OTLP 发给后端。但生产环境普遍推荐加 Collector，因为集中处理、重试、限流、尾采样、密钥隔离和多后端路由都在这一层，也避免每个应用各自配置凭证。
- **"自动埋点能完全替代手动埋点"**：Agent 和自动 instrumentation 能覆盖标准 HTTP、数据库、RPC 框架，但业务语义——订单金额、渠道、租户、自定义错误码——仍需用 API 手动补充；非标准协议也要自己写 instrumentation。
- **"厂商中立等于随便换后端"**：协议中立解决的是传输和接入，不同后端在查询能力、保留策略、告警和计费上差别很大；语义约定与采样策略仍需自己治理，否则数据进了任何后端都会"搜不到、对不齐"。

## 当前成熟度

截至 2026 年，OTel 已是云原生可观测性的事实标准：CNCF 于 2026 年 5 月宣布其毕业；主流后端厂商和开源项目普遍支持 OTLP。规范层面，追踪与指标的核心规范、协议以及日志的 Bridge API 和 SDK 均已稳定，但各语言实现成熟度不一——Java、Go、.NET、PHP 的日志支持已经稳定，Python、JavaScript 等仍在快速补齐；Profiles（性能剖析）信号还在开发中。

采集方式也在继续扩展：除了 SDK 和自动 Agent，2025 年 11 月社区发布了 OpenTelemetry eBPF Instrumentation（OBI）的首个 alpha 版本，尝试用 eBPF 在内核层无侵入地采集，适合无法改动代码、多语言混合的场景。

## 小结

OpenTelemetry 是可观测性数据的统一标准：API/SDK 负责埋点，OTLP 负责传输，语义约定负责统一词汇，Collector 负责集中加工，后端由你自由选择。它诞生于 OpenTracing 与 OpenCensus 的合并，核心价值是把埋点和厂商解耦，让三类信号带着统一上下文流动、可以互相下钻。也需要看清它的边界：它不是平台，不替代后端，接了 SDK 更不等于拥有了可观测性。

后续文章会顺着这个底座，具体聊上下文传播怎么实现、采样策略怎么取舍、日志如何结构化并与 Trace 关联，以及 Collector 在生产环境如何部署。

## 延伸阅读

- [OpenTelemetry 官方文档 — Concepts](https://opentelemetry.io/docs/concepts/)
- [OpenTelemetry 项目状态（各语言成熟度）](https://opentelemetry.io/status/)
- [OpenTelemetry is a CNCF Graduated Project](https://opentelemetry.io/blog/2026/otel-graduates/)
- [CNCF — OpenTelemetry 项目页](https://www.cncf.io/projects/opentelemetry/)
- [W3C Trace Context 规范](https://www.w3.org/TR/trace-context/)
