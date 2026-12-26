---
title: "What Is OpenTelemetry"
date: 2026-12-26T10:00:00+08:00
draft: false
translationKey: open-telemetry
summary: "OpenTelemetry is a vendor-neutral observability standard and toolset that unifies the instrumentation APIs, transport protocol, and field conventions for metrics, logs, and traces. This post covers its origins, the roles of the API, SDK, OTLP, Collector, and semantic conventions, and how data flows from applications to any backend."
tags: [opentelemetry, observability, tracing, standards]
categories: [deep-dive]
---

## In one sentence

OpenTelemetry (OTel for short) is a vendor-neutral open-source observability standard and toolset. It defines how telemetry data should be instrumented, transported, and named, and ships a unified SDK and collection agent that send metrics, logs, and traces from your applications to a backend of your choice.

Think of it as the universal socket and the container standard of observability. In the past, every vendor had its own plug shape and container size, and once data was plugged in, you were locked in. OTel standardizes both the interface and the packaging. The cargo is still yours; which warehouse you ship it to is up to you.

## Why it exists

To understand OTel, you have to look at the period of standards fragmentation it ended.

- Around 2016, Uber launched OpenTracing to unify the tracing API: applications instrument against a standard interface, while the backend behind it—Jaeger or Zipkin—becomes a deployment choice.
- In 2018, Google released OpenCensus, another unified instrumentation library with a broader scope covering both metrics and traces.
- The two projects overlapped and competed, leaving users to choose between two standards. In 2019 they merged into OpenTelemetry, which was accepted into the CNCF in May of that year.
- Traces reached their 1.0 stable release in 2021, with metrics and logs maturing over the following years; the project moved to CNCF incubating in August 2021. In May 2026, OpenTelemetry graduated, becoming one of the CNCF's highest-maturity projects.

The earlier pain was vendor lock-in: an application written against vendor A's SDK had its data format, sampling behavior, and backend API all tied to that vendor. Switching backends—from a commercial SaaS to self-hosted Jaeger/Tempo, or to another cloud provider—often meant rewriting all instrumentation, and logs, metrics, and traces could no longer line up. OTel's goal was to decouple instrumentation from the backend: instrument against standard APIs, send data over a standard protocol, and let any backend receive it.

## What it unifies

OTel is more than an SDK. It unifies four things.

**A unified signal model.** Metrics, logs, and traces are the three core signals, and new ones such as profiles are being added. They are no longer collected in isolation: the Spans in one Trace, the logs and metrics from the same request, all carry shared context and resource attributes and can jump to one another. This is the "signals must drill into each other" idea from [What Is Observability](/posts/what-is-observability/), and OTel provides the standards foundation for making that linkage work.

**Unified field conventions—semantic conventions.** A common format alone isn't enough. If vendor A calls a field `http.url` and vendor B calls it `url`, the data still won't align. OTel defines a set of standard attribute names such as `service.name`, `http.request.method`, `http.response.status_code`, `http.route`, and `db.system`, with conventions for HTTP, databases, RPC, and messaging. Every backend reads the same vocabulary, so dashboards and queries become reusable.

**A unified transport protocol, OTLP.** The OpenTelemetry Protocol is Protobuf-based, runs over gRPC or HTTP, and defines how signals are encoded and batched. Any backend implementing OTLP can receive it. It has become the de facto industry standard, and most major observability platforms accept OTLP directly.

**A unified collection pipeline, the Collector.** The Collector is a standalone agent written in Go that sits between applications and backends, working as a receivers → processors → exporters pipeline: it accepts OTLP or other formats, then batches, filters, redacts, enriches attributes, applies tail-based sampling, and forwards to one or more backends.

## How data flows

A typical request path looks like this:

Inside the application process, the API defines what to record—Spans, Meters, LogRecords—while the SDK generates the data, samples it, and batches it, attaching a Resource that describes who produced it: service name, version, instance ID, deployment environment. As the request crosses service boundaries, trace ID and span ID context is propagated in the `traceparent` request header defined by the W3C Trace Context specification (a W3C Recommendation since 2020). The downstream service extracts that context and creates child Spans, stitching one complete Trace together.

```text
App A (SDK/Agent) ──OTLP──▶ Collector ──▶ Tracing / Metrics / Logging backends
App B (SDK/Agent) ──OTLP──↗
```

The Collector is usually deployed in one of two shapes:

- **Agent**: co-located with the application, for example as a DaemonSet or Sidecar, receiving and processing nearby traffic before forwarding.
- **Gateway**: deployed independently in the cluster, aggregating many Agents and handling centralized tail sampling, routing, and credential management.

Here is a minimal Collector configuration:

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

You can also instrument without changing code. Attach the official Java agent to the startup command, and common HTTP frameworks, database clients, and RPC calls are instrumented automatically:

```bash
java -javaagent:opentelemetry-javaagent.jar -jar payment-service.jar
```

## A concrete example

Take the payment failure-rate incident from the previous post. The payment service is Java and the order service is Python. Previously each team used a different vendor's SDK: tracing lived in platform A, metrics in platform B, logs in platform C, and during an incident you could only stitch them together using timestamps and manual parameters.

With OTel:

1. The Java payment service attaches the automatic instrumentation agent, and the Python order service uses the OTel SDK, adding only a few business attributes in code, such as payment channel and error code.
2. Both services propagate context through the `traceparent` header, so gateway → order → payment → payment channel calls land in one Trace with standard attributes like `service.name` and `http.route`.
3. All signals flow over OTLP into the Collector, which adds `deployment.environment`, batches them, and samples to keep error requests, before exporting to the team's self-hosted tracing and metrics backends.
4. During investigation, you first slice metrics by version and channel, jump by Trace ID to the payment service's Span, and then correlate logs from that same Trace to see the downstream timeout details—the same investigation path described in the previous post.

If the team later replaces a commercial SaaS with a self-hosted platform—or the reverse—you typically only change the Collector's exporter configuration. Instrumentation code in the applications doesn't move. That is the practical value of decoupling.

## Common misconceptions

- **"OTel is just a tracing tool."** It covers metrics, logs, and traces, with profiles and other new signals on the way. Tracing is simply the best-known part.
- **"OTel is a backend or an APM platform."** It isn't. It doesn't store, query, alert, or visualize; the backend does. OTel solves how data is collected and transported—more like the postal system and standard packaging than the post office itself.
- **"Integrating the SDK means you have observability."** Observability is a property of the system. Sampling rates, which semantic-convention fields you use, whether Resource labels are complete, whether context propagation breaks, and how the Collector is designed all determine whether the data supports drill-down. Instrumentation is only the first step.
- **"The Collector is mandatory."** It isn't; the SDK can send OTLP straight to a backend. But production environments generally add a Collector, because central processing, retries, rate limiting, tail sampling, credential isolation, and multi-backend routing all live there, avoiding per-application credential configuration.
- **"Automatic instrumentation fully replaces manual instrumentation."** Agents cover standard HTTP, database, and RPC frameworks, but business semantics—order amount, channel, tenant, custom error codes—still need the API, and non-standard protocols need custom instrumentation.
- **"Vendor neutrality means backends are interchangeable."** Protocol neutrality solves transport and ingestion; backends still differ sharply in query capabilities, retention, alerting, and pricing. Semantic conventions and sampling policy still need governance, or data that lands in any backend will be "unsearchable and misaligned."

## Current maturity

As of 2026, OTel is the de facto standard for cloud-native observability: the CNCF announced its graduation in May 2026, and major backend vendors and open-source projects broadly support OTLP. At the specification level, the core tracing and metrics specifications, the protocol, and the Logs Bridge API and SDK are stable, but language implementations vary—logs support is stable in Java, Go, .NET, and PHP, while Python and JavaScript are still catching up; the Profiles signal remains under development.

Collection is also expanding. Beyond SDKs and automatic agents, the community released the first alpha of OpenTelemetry eBPF Instrumentation (OBI) in November 2025, using eBPF to collect telemetry non-intrusively at the kernel layer—useful for code you cannot modify and for polyglot environments.

## Summary

OpenTelemetry is the unified standard for observability data: the API/SDK handles instrumentation, OTLP handles transport, semantic conventions provide a shared vocabulary, the Collector handles centralized processing, and the backend is your choice. Born from the merger of OpenTracing and OpenCensus, its core value is decoupling instrumentation from vendors and letting the three signals flow with shared context and drill into each other. Its boundaries matter too: it is not a platform, it doesn't replace a backend, and integrating an SDK does not by itself give you observability.

Follow-up posts will build on this foundation: how context propagation actually works, how to choose sampling strategies, how to structure logs and correlate them with Traces, and how to run the Collector in production.

## Further reading

- [OpenTelemetry Docs — Concepts](https://opentelemetry.io/docs/concepts/)
- [OpenTelemetry Status (maturity by language)](https://opentelemetry.io/status/)
- [OpenTelemetry is a CNCF Graduated Project](https://opentelemetry.io/blog/2026/otel-graduates/)
- [CNCF — OpenTelemetry project page](https://www.cncf.io/projects/opentelemetry/)
- [W3C Trace Context specification](https://www.w3.org/TR/trace-context/)
