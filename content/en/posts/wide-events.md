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

A wide event (Wide Event) is a single, as-wide-as-practical structured record. When a request, background job, or message finishes, you write everything that might matter during an investigation—who sent it, which route it took, which version, how long each downstream call took, the outcome, and the business attributes—as fields into one record, and leave aggregation and slicing to query time.

"Wide" means many fields and dimensions, not a long log line. It compresses the full picture of a request into one queryable row, instead of making you piece it together from a dozen scattered lines afterward.

## Starting from the log-stitching problem

Take the payment service again. A payment request crosses the gateway, auth, orders, the payment channel, cache, and the database. Logs usually look like this:

```text
10:00:01 auth ok user=u_88421
10:00:01 cache miss key=cart:9921
10:00:01 db query orders 12ms
10:00:02 channel timeout order=o_5561
10:00:02 request failed status=502
```

Each line records one local fact, so during debugging you have to stitch them back together using trace IDs, time windows, and order IDs. Logs pile up, but when you ask "of the recent failed requests, how many came from the new version, a particular channel, or a particular tenant?", those fields live on different lines and can only be correlated with grep and manual alignment.

Metrics are the opposite extreme. To stay cheap and fast, metrics are pre-aggregated at write time into numbers plus a few low-cardinality labels such as service and status code. They can tell you the failure rate is rising, but they cannot drill down by dimensions like `user_id` or `order_id`—the combinations of those values are nearly infinite and would explode the time series if used as labels.

Wide events fill that gap: they don't scatter context like narrow logs, and they don't aggregate the detail away in advance like metrics.

## What a wide event looks like

Below is a simplified wide event emitted when a payment request completes:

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

A few things stand out:

- **Granularity is one unit of work**. This event corresponds to one `/v1/payments` request; background jobs, webhooks, and queue consumption work the same way.
- **Fields are dimensions**. High-cardinality values like `user.id` and `order.id` are kept directly, not merged in advance.
- **Structured and queryable**. Every field has a name and type; there's no regex-parsing of text.
- **Timing and outcome are included**. Total duration, per-segment durations, status code, and error type are visible at once.

Practical implementations often use a flat `key: value` structure with no nesting. OpenTelemetry attributes are also essentially flat key-value pairs, with semantic grouping expressed through prefixes like `http.*` and `db.*`.

## Why "wide" works: high cardinality and read-time aggregation

Wide events work for two reasons.

The first is preserving high-cardinality dimensions. Cardinality is how many distinct values a dimension has. `payment.channel` might have only a dozen values (low cardinality, fine for metric labels); `user.id`, `order.id`, and `trace_id` are nearly unique per request (high cardinality). Metrics systems usually carry only low-cardinality labels for efficiency, while wide events are raw records in a column store that can be `GROUP BY`ed on any field—even extreme-cardinality ones like user IDs.

The second is deferring aggregation to query time. Metrics aggregate at write time: a request becomes a counter or histogram as it arrives, and the detail is lost in the process. Wide events aggregate at read time: all raw events stay, and the query engine computes success rates, p95s, and failure distributions on demand. Queries cost more compute, but any slicing you did not anticipate becomes answerable.

This is the same point as [What Is Observability](/posts/what-is-observability/): monitoring answers "is the system healthy?", while observability must explain "why did it become this way?". Wide events turn "drill down across any dimension combination" into a data-model choice—keep the data complete first, ask questions later.

A widely cited description in observability practice puts it this way: data is stored in arbitrarily wide structured log events (often called "canonical logs" or "service logs"), usually with trace and span IDs attached. The events can be visualized over time as a trace, sliced down to a single event, or viewed from high above; you interact with them through GROUP BY and breakdowns. Aggregation happens at read time and the raw events are preserved for ad hoc queries, and metrics, logs, and traces can all be derived from the same data.

## One dataset, three views

Wide events don't merge metrics, logs, and traces into one sprawling system. Rather, the three can be **different views of the same event data**:

- Arranged over time and linked by `trace_id`, the events form a distributed trace;
- Aggregating `duration.ms` and `http.response.status_code` at read time yields metrics, such as success rate and latency percentiles;
- Looking at the full fields of one event is a structured log line.

The "three pillars" are better thought of as three ways of using the data rather than three stores that must be kept separate. This is a long-standing view in the field: the 2019 USENIX LISA talk *Wide Event Analytics* called the traces-versus-events debate "a false dichotomy"—a Span is itself an event with attributes, and wide events can be derived from traces too.

## Where it came from

Wide events are not a recent invention; the lineage is fairly clear.

Around 2019, teams started adding a single information-dense log line at the end of a request, alongside ordinary scattered logs, summarizing the request's key characteristics. The approach was applied across all kinds of services—external APIs, every webhook, tokenization in sensitive vaults, dashboard page loads. People quickly found that colocating the data in one dense line made queries and aggregations easier to write and faster to run. It was almost the same idea as wide events, just in the form of a "log line" back then.

As high-cardinality analysis and distributed tracing matured, the idea was systematized and became a central data format in discussions of Observability 2.0: keep dimensions as complete as possible in one event and derive everything else from it. Column stores and tracing backends followed, since a root Span carrying rich attributes naturally is a wide event.

So the embryo was "one aggregated log line"; as query engines and tracing matured, it grew into a fully-dimensional, queryable event model from which the other views can be derived.

## How it relates to OpenTelemetry

Wide events address the data model and field design; [OpenTelemetry](/posts/open-telemetry/) addresses collection, transport, and naming standards. The two complement rather than compete.

In the OTel world, wide events have two natural carriers:

- **A root Span (or a Span marked as main)**. The root span of a request carries all standard attributes (`http.*`, `db.*`) plus business attributes, so it is itself a wide event. The community guide *A Practitioner's Guide to Wide Events* suggests adding a `main=true` convention attribute to the Span that wraps a complete request; then a single `SELECT count(*) ... WHERE main = true GROUP BY http.route` reveals each service's traffic profile.
- **A LogRecord**. A structured log emitted at request completion works as a wide event too, and is especially useful for background jobs and asynchronous messages without a full request context.

OTel semantic conventions give these fields consistent names—`service.name`, `http.route`, `db.system`, and so on—so service A doesn't call a field `user_id` while service B calls it `uid`. OTLP and the Collector deliver the data reliably. But OTel provides the pipe and the vocabulary; **which fields to put in remains your own design decision**.

## A concrete example

Back to the payment failure-rate incident.

With wide events, the payment service no longer emits a dozen scattered log lines. It produces one complete event at request end, or aggregates attributes onto the root Span. The investigation goes roughly like this:

1. Aggregate events by `service.version` and `payment.channel`, and find failures concentrated in version `2.4.1` and the `acme` channel;
2. Group by `http.response.status_code` and confirm it's 502 rather than 4xx;
3. Pull a few error events: `downstream.duration.ms` reaches 380ms and `error.type = channel_timeout`, pointing at a downstream channel timeout;
4. To see the call chain, jump by `trace_id` to the corresponding Trace and inspect the child Span at the payment-channel hop;
5. To assess impact on a particular tenant, filter directly by `tenant.id` and `user.id`—these high-cardinality dimensions were in the events from the start, with no instrumentation or redeploy.

The same events can directly aggregate success rate and p95 latency, and even serve as the data source for SLOs. The saving is straightforward: the information an investigation needs is carried at collection time, instead of being added under incident pressure.

## Advantages and benefits

When wide events are put to work in day-to-day engineering, the main payoffs are:

- **Questions you didn't anticipate are still answerable**. Raw events and high-cardinality dimensions are retained, so you can slice by any dimension combination during an incident without adding instrumentation or redeploying. This is the fundamental difference from pre-aggregated metrics.
- **Context in one place, no stitching**. Entry point, downstream calls, durations, outcome, and business attributes live in one record, removing manual alignment across a dozen narrow logs via trace ID and timestamp; investigations are shorter.
- **The three signals stay aligned**. Metrics, logs, and traces derive from the same events, so there is no "metrics say A, logs say B, and no trace matches the request"; timelines and statistics are consistent by construction.
- **Simpler queries, faster aggregation**. Information is dense in one line, and field names are the query dimensions; on a column store, GROUP BY and aggregation are shorter to write and run faster.
- **Correlation comes built in**. `trace_id`, `span_id`, and `request_id` are ordinary fields: events can be counted independently and still jump straight to the full Trace, with no seam between events and tracing.
- **One dataset, easier cost control**. You don't collect and store the same fact separately for metrics, logs, and traces, cutting duplicate writes and retention; combined with per-event sampling (keep all errors, sample normal traffic), cost can be estimated per unit of work.
- **SLO and business analysis reuse the same data**. Success rate, latency, and error budgets aggregate directly from events, avoiding a separate report whose numbers may disagree with monitoring; the same data can also be analyzed by channel, tenant, or version—a BI layer over system data.

These benefits come with a precondition: fields must be designed well and sampling and retention policies must keep up. Wide events reduce the complexity of querying and correlation; they don't automatically reduce collection cost—that is the implementation topic below.

## How to implement

**1. Use a unit-of-work granularity.** One request, one scheduled task, or one consumed message corresponds to one wide event. Don't split a single request into several unrelated events, or you're back to stitching.

**2. Aggregate at the end.** Accumulate attributes in a request-scoped context object and emit once when the response returns (or the job finishes). Intermediate details can remain as child Spans or debug logs, but there should be one "main event" per unit.

**3. Design fields around investigation questions.** Start from what you'll slice and filter by, then list fields: service and version, environment and region, route and status, high-cardinality identifiers like user/tenant, business dimensions (channel, amount, feature flags), duration breakdown, and error type. Follow OTel semantic conventions for names and use a consistent prefix for custom business fields.

**4. Adopt a main-span / main-event convention.** Let each service have exactly one event or Span marking the complete unit of work; otherwise a flood of child Spans distorts traffic statistics and makes queries hard to write.

**5. Plan sampling and cost up front.** Wide events are large per record and full retention is expensive. A common approach is head sampling as a baseline, tail sampling to retain errors and slow requests (keep error requests at nearly 100%), batch sending through the Collector, and indexes only on hot fields. Don't retain all high-cardinality detail indefinitely—use tiered retention.

**6. Don't remove metrics.** Stable, high-frequency, low-cardinality metrics such as CPU, queue length, and QPS by fixed route are still cheaper and faster pre-aggregated; wide events handle complex, unknown, high-cardinality investigation. The two coexist.

## Common misconceptions

- **"A wide event is just an extra-long log line."** What matters is structured fields, high-cardinality dimensions, and queryability—not length. Stitching text into one line without field names still can't be `GROUP BY`ed.
- **"Wide events replace metrics, logs, and traces."** They unify storage shape and query approach, not the other two views. Pre-aggregated metrics still win on cost and latency, and the timeline structure of Traces is irreplaceable; the accurate statement is "one dataset, three derived views."
- **"Wider is always better; stuff everything in."** More fields mean higher ingest, storage, and query costs and more noise. Design around investigation needs; details reachable through child Spans via `trace_id` don't need to be redundantly stored. Width has boundaries.
- **"Integrating OpenTelemetry automatically gives you wide events."** OTel provides the carrier, protocol, and naming standard; it doesn't decide fields for you. Business dimensions, request-level aggregation, the main-span marker, and sampling all still need your design.
- **"Wide events are only for requests."** Background jobs, webhooks, message consumption, and scheduled batches are units of work too; without HTTP context, use a LogRecord or custom event and add fields like job name and batch ID.
- **"Wide events make ordinary logs unnecessary."** No. Fine-grained debug logs and third-party library logs remain valuable; wide events are the backbone and index, while detailed logs support drill-down.

## Summary

Wide events gather the investigation context of one unit of work into a high-cardinality structured record, retaining raw data and deferring aggregation to query time, which enables drill-down across any dimension combination; metrics, logs, and traces can all derive from that same dataset. They grew out of canonical log lines and now have a standard carrier in OpenTelemetry, but field design, sampling, and cost governance remain real engineering work. Width is not the goal; being able to ask any question afterward is.

Follow-up posts will build on this line: how context propagation and trace correlation actually work, how to choose sampling strategies, how to structure logs and connect them to wide events, and how to run the Collector in production.

## Further reading

- [A Practitioner's Guide to Wide Events (the main-span convention)](https://cleskowsky.github.io/assets/papers_we_love/a_practitioners_guide_to_wide_events.pdf)
- [USENIX LISA 2019 — Wide Event Analytics](https://www.usenix.org/sites/default/files/conference/protected-files/lisa19_slides_wiedler.pdf)
