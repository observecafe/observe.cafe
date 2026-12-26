---
title: "What Are Wide Events"
date: 2026-12-26T11:00:00+08:00
draft: false
translationKey: wide-events
summary: "A wide event is one structured record carrying as many dimensions as possible about a single unit of work, preserving high-cardinality fields and deferring aggregation to query time. This post covers why wide events emerged, their origins, how they relate to metrics, logs, and traces, and how to put them to work with OpenTelemetry."
tags: [wide-events, observability, structured-logging, tracing]
categories: [deep-dive]
---

## In one sentence

A wide event (Wide Event) is a single **as-wide-as-possible structured record**: when one unit of work—a request, a background job, a message—is finished, you write every context item an investigation might need—who it was, which route it hit, which version, how long each downstream call took, the outcome, business attributes—as fields into one event, and let the query engine aggregate and slice it at read time.

"Wide" refers to many fields and dimensions, not to a long piece of text. It compresses the full picture of a request into one queryable record instead of forcing you to piece it together from a dozen scattered log lines afterward.

## Starting from the log-stitching problem

Take the payment service again. A payment request crosses the gateway, auth, orders, the payment channel, cache, and the database. Traditional logging usually looks like this:

```text
10:00:01 auth ok user=u_88421
10:00:01 cache miss key=cart:9921
10:00:01 db query orders 12ms
10:00:02 channel timeout order=o_5561
10:00:02 request failed status=502
```

Each line records one local fact, so during debugging you have to stitch them back together using trace IDs, time windows, and order IDs. Logs pile up, but when you want to answer "among the failed requests recently, how many came from the new version, a particular channel, or a particular tenant?", those fields live on different lines and can only be correlated with grep and manual alignment.

Metrics have the opposite problem. For efficiency and speed, metrics are pre-aggregated at write time into numbers plus a few low-cardinality labels (service, status code). They can tell you the failure rate is rising, but they cannot drill down by high-cardinality dimensions like `user_id` or `order_id`—the combinations of those values are infinite and would explode the time series if used as metric labels.

Wide events aim to solve both ends at once: unlike narrow logs, they don't scatter context; unlike metrics, they don't aggregate the detail away in advance.

## What a wide event looks like

Below is a simplified JSON wide event emitted when a payment request completes:

```json
{
  "timestamp": "2026-12-26T02:15:30.120Z",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "service.name": "payment",
  "service.version": "2.4.1",
  "deployment.environment": "prod",
  "http.method": "POST",
  "http.route": "/v1/payments",
  "http.response.status_code": 502,
  "user.id": "u_88421",
  "tenant.id": "t_7f3",
  "region": "cn-east-1",
  "order.id": "o_5561",
  "payment.channel": "acme",
  "order.amount": 199.0,
  "currency": "CNY",
  "feature.flag.routing": "v2",
  "duration.ms": 412,
  "db.duration.ms": 12,
  "cache.duration.ms": 3,
  "downstream.duration.ms": 380,
  "error.type": "channel_timeout"
}
```

Its key properties:

- **Granularity is one unit of work**: this event corresponds to one `/v1/payments` request; background jobs, webhooks, and queue consumption work the same way.
- **Fields are dimensions**: high-cardinality values like `user.id` and `order.id` are kept directly, without being merged in advance.
- **Structured and queryable**: every field has a name and type, rather than text that needs regex parsing.
- **Timing and outcome included**: total duration, per-segment durations, status code, and error type are all visible at once.

Honeycomb early on preferred a flat `key: value` structure (no nesting), and OpenTelemetry attributes are essentially flat key-value pairs too, with semantic grouping expressed through prefixes like `http.*` and `db.*`.

## Why "wide" works: high cardinality and read-time aggregation

The model rests on two mutually reinforcing choices.

**First, preserve high-cardinality dimensions.** Cardinality is how many distinct values a dimension has. `payment.channel` might have only a dozen values (low cardinality, good for metric labels); `user.id`, `order.id`, and `trace_id` are nearly unique per request (high cardinality). Metrics systems, built for efficiency, carry only low-cardinality labels, whereas wide events are raw records in a column store that can be `GROUP BY`ed on any field—even extreme-cardinality dimensions like user IDs.

**Second, defer aggregation to query time.** Metrics aggregate at write time: a request becomes a counter and histogram as it arrives, and the detail is discarded in the process. Wide events aggregate at read time: all raw events are retained, and the query engine computes success rates, p95s, and failure distributions on demand. Queries cost more compute, but any slicing you did **not anticipate at the time** becomes answerable.

This echoes the core point from [What Is Observability](/posts/what-is-observability/): monitoring answers "is the system healthy?", while observability must explain "why did it become this way?". Wide events land that "drill down across any dimension combination" idea in the data model—keep the data complete first, ask questions later.

In her Observability 2.0 writing, Charity Majors describes wide events this way:

> Data gets stored in arbitrarily-wide structured log events (often called "canonical logs," or what AWS internally refers to as "service logs"), often with trace and span IDs appended. You can visualize the events over time as a trace, slice and dice your data to zoom in to individual events, or zoom out to a birds-eye view. You can interact with your data by GROUP BY, break down, etc. Aggregation is done at read time and preserves raw events for ad hoc querying. … You can derive metrics, or logs, or traces, but it's all the same data.

## One dataset, three views

Wide events don't merge metrics, logs, and traces into one monster; rather, the three can be **different views of the same event data**:

- Arranged over time and linked by `trace_id`, the events form a distributed trace;
- Aggregating `duration.ms` and `http.response.status_code` at read time produces metrics (success rate, latency percentiles);
- Looking at the full fields of a single event is a structured log line.

The "three pillars" are better understood as three ways of using the data rather than three stores that must be kept separate. Engineering has long recognized that traces and events aren't an either-or: the 2019 USENIX LISA talk *Wide Event Analytics* called this "traces vs events: a false dichotomy"—a Span is itself an event with attributes, and wide events can be derived from traces as well.

## Where it came from

Wide events are not a brand-new concept; there is a clear lineage.

- **In 2019, Stripe introduced canonical log lines**: in addition to ordinary scattered logs, requests emit one **information-dense long log line** at the end summarizing the request's key characteristics. Stripe did this in almost every service—not just the main API, but every webhook, credit-card tokenization in the PCI vault, and Dashboard page load. They found that colocating the data in single dense lines made queries and aggregations faster to write and faster to run. This is nearly the same idea as wide events, only called a "log line" at the time.
- **Charity Majors and Honeycomb systematized it**: they promoted it as the core carrier of high-cardinality, high-dimensional observability, and later made wide events central to the Observability 2.0 proposal as the foundational data format for unified telemetry.
- **Column stores and tracing vendors followed**: Honeycomb, AWS, and others use names like "service logs" for the same practice; tracing backends such as Jaeger and Tempo found that a root Span carrying rich attributes is naturally a wide event.

So the embryo of the wide event was a single aggregated log line; as high-cardinality analysis and distributed tracing matured, it evolved into a fully-dimensional, queryable event model from which everything can be derived.

## How it relates to OpenTelemetry

Wide events address the **data model and field design** problem; [OpenTelemetry](/posts/open-telemetry/) addresses **collection, transport, and naming standards**. They complement rather than compete with each other.

In the OTel world, wide events have two natural carriers:

- **A root Span (or a Span marked as main)**: the root span of a request carries all standard attributes (`http.*`, `db.*`) plus business attributes, making it a wide event. The community's *A Practitioner's Guide to Wide Events* suggests adding a `main=true` convention attribute to the Span that wraps a complete request, so a single `SELECT count(*) … WHERE main = true GROUP BY http.route` query reveals the traffic profile of each service.
- **A LogRecord**: a structured log emitted at request completion also works as a wide event, especially for background jobs and asynchronous messages where there is no full request context.

OTel semantic conventions give these fields consistent names (`service.name`, `http.route`, `db.system`, …), avoiding the mess of `user_id` in service A versus `uid` in service B; OTLP and the Collector reliably deliver them to the backend. But note: OTel provides the pipe and the vocabulary, while **"which fields to put in" remains your own design problem**.

## A concrete example

Return to the payment failure-rate incident.

Under the wide-event model, the payment service no longer emits a dozen scattered log lines; instead it produces one complete event at request end (or aggregates attributes onto the root Span). The investigation path looks like this:

1. First aggregate events by `service.version` and `payment.channel`, finding failures concentrated in version `2.4.1` and the `acme` channel;
2. Group by `http.response.status_code` and confirm it's 502 rather than 4xx;
3. Pull a few error events for detail: `downstream.duration.ms` is as high as 380ms and `error.type = channel_timeout`, locking in a downstream channel timeout;
4. To see the full call chain, jump by `trace_id` to that event's Trace and inspect the child Span at the payment-channel hop;
5. To gauge impact on a particular tenant, filter directly by `tenant.id` and `user.id`—these high-cardinality dimensions were in the events from the start, with no need to add instrumentation and redeploy.

The same events can directly aggregate success rate and p95 latency, and even serve as the data source for SLOs. That is the efficiency of wide events: **the information needed during an investigation is carried in at collection time, rather than added under incident pressure.**

## Advantages and benefits

Turning the mechanism into everyday engineering practice, the payoffs of wide events can be summarized as seven points.

- **Answer questions you didn't anticipate**: raw events and high-cardinality dimensions are retained, so during an incident you can slice by any dimension combination without adding instrumentation or redeploying on the spot—this is the fundamental difference from pre-aggregated metrics.
- **Full context in one place, no stitching**: a request's entry point, downstream calls, durations, outcome, and business attributes live in one record, removing the manual alignment across a dozen narrow logs via trace ID and timestamp; the investigation path is shorter.
- **Three signals from one source, no misalignment**: metrics, logs, and traces derive from the same events, eliminating the cross-system reconciliation problem where "metrics say A, logs say B, and no trace matches the request"; timelines and statistics are naturally consistent.
- **Simpler queries and faster aggregation**: dense information in one line, with field names as query dimensions; on a column store, GROUP BY and aggregation are shorter to write and run faster—exactly Stripe's experience.
- **Correlation built in**: `trace_id`, `span_id`, and `request_id` exist as ordinary fields, so events can be counted independently yet jump straight to the full Trace; there is no seam between wide events and tracing.
- **One dataset, more predictable cost**: you don't collect and store the same fact separately for metrics, logs, and traces, cutting duplicate writes and retention; combined with per-event sampling (keep all errors, sample normal traffic), cost can be predicted precisely per unit of work.
- **SLO and business analysis reuse the same source**: success rate, latency, and error budgets aggregate directly from events, avoiding a separate dashboard that may disagree with monitoring; the same data can analyze by channel, tenant, or version—a BI layer over system data.

A precondition underlies these benefits: fields must be designed well and sampling and retention policies must keep up. Wide events reduce the complexity of "querying and correlation"; they do not automatically reduce collection cost—that is exactly what the implementation section below addresses.

## How to implement

**1. Use a unit-of-work granularity.** One request, one scheduled task, or one consumed message corresponds to one wide event. Don't split a single request into several unrelated wide events, or you're back to stitching.

**2. Aggregate at the end of the unit.** Accumulate attributes in a request-scoped context object and emit once when the response returns (or the job finishes). Intermediate details can remain as child Spans or debug logs, but there should be one "main event" per unit.

**3. Design fields around investigation questions.** Start from "what will I slice and filter by?", then list fields: service and version, environment and region, request route and status, high-cardinality identifiers like user/tenant, business dimensions (channel, amount, feature flags), duration breakdown, and error type. Follow OTel semantic conventions for names and use a consistent prefix for custom business fields.

**4. Use a main-span / main-event convention.** Let each service have exactly one event or Span marking "this is the complete unit of work"; otherwise a flood of child Spans distorts traffic statistics and makes queries hard to write.

**5. Plan sampling and cost up front.** Wide events are large per record, and full retention is expensive. Common practice: head sampling as a baseline, tail sampling to retain errors and slow requests (100% of errors), batch sending through the Collector, and building indexes only on hot fields. Don't retain all high-cardinality detail indefinitely—use tiered retention.

**6. Don't eliminate metrics.** Stable, high-frequency, low-cardinality metrics (CPU, queue length, QPS by fixed route) should still be pre-aggregated—cheap and fast; wide events handle complex, unknown, high-cardinality investigation. The two coexist rather than competing.

## Common misconceptions

- **"A wide event is just an extra-long log line."** What matters is structured fields, high-cardinality dimensions, and queryability—not length. Stitching text into one line without field names still can't be `GROUP BY`ed.
- **"Wide events replace metrics, logs, and traces."** They unify the storage shape and query approach, not the other two views. Pre-aggregated metrics still win on cost and latency, and the timeline structure of Traces is irreplaceable; the accurate statement is "one dataset, three derived views."
- **"Wider is always better; stuff everything in."** More fields mean higher ingest, storage, and query costs and more noise. Design around investigation needs; details that can be reached through child Spans via `trace_id` don't need to be redundantly duplicated. Width has boundaries.
- **"Integrating OpenTelemetry automatically gives you wide events."** OTel provides the carrier, protocol, and naming standard; it doesn't decide fields for you. Business dimensions, request-level aggregation, the main-span marker, and sampling strategy all still need your design.
- **"Wide events are only for requests."** Background jobs, webhooks, message consumption, and scheduled batches are units of work too; without HTTP context, use a LogRecord or custom event and fill in job name and batch ID.
- **"Wide events make ordinary logs unnecessary."** No. Fine-grained debug logs and third-party library logs remain valuable; wide events are the backbone and index, while detailed logs are a supplement for drill-down.

## Summary

Wide events gather the full investigation context of one unit of work into a high-cardinality structured record, retaining raw data and deferring aggregation to query time, which enables drill-down across any dimension combination; metrics, logs, and traces can all be derived from that same dataset. They grew from Stripe's canonical log lines and Charity Majors's practice and now have a standard carrier in OpenTelemetry, but field design, sampling, and cost governance remain real engineering work. Width is not the goal; "being able to ask any question afterward" is.

Follow-up posts will build on this line: how context propagation and trace correlation actually work, how to choose sampling strategies, how to structure logs and connect them to wide events, and how to deploy the Collector in production.

## Further reading

- [Stripe — Fast and flexible observability with canonical log lines](https://stripe.com/blog/canonical-log-lines)
- [Charity Majors — Observability 2.0 (Honeycomb)](https://www.honeycomb.io/blog/why-observability-2-0-gamechanger)
- [Honeycomb — Wide Events vs. Three Pillars](https://www.honeycomb.io/blog/wide-events-vs-three-pillars-ai-observability-costs)
- [A Practitioner's Guide to Wide Events (the main-span convention)](https://cleskowsky.github.io/assets/papers_we_love/a_practitioners_guide_to_wide_events.pdf)
- [USENIX LISA 2019 — Wide Event Analytics](https://www.usenix.org/sites/default/files/conference/protected-files/lisa19_slides_wiedler.pdf)
