---
title: "What Is Observability"
date: 2026-12-20T10:00:00+08:00
draft: false
translationKey: what-is-observability
summary: "Observability comes from control theory; in distributed systems it means answering unknown questions from signals you already have. This post covers the definition, how it differs from monitoring, and what metrics, logs, and traces each contribute."
tags: [observability, basics, concept]
categories: [deep-dive]
---

## In one sentence

Observability is what lets you figure out what's happening inside a system from the signals it emits.

The part that matters most: when you hit a problem you didn't anticipate, you can still work it out from data you already collected — no pre-added instrumentation, no code change required.

## Where the term comes from

Observability isn't an industry coinage. In 1960, mathematician Rudolf E. Kalman introduced it in control theory: how well a system's internal state can be inferred from measurements of its external outputs.

Think of an aircraft. Altitude, throttle position, and attitude are internal states; the instrument readings are external outputs. If the instruments let you infer whether the plane is nearing a stall, the system is observable. If a state has no reading at all, the pilot is guessing.

The idea was originally built for physical systems like aircraft and circuits. It moved into software because distributed systems changed the picture: a request crosses gateway, auth, business services, cache, database, and queue; instances come and go and the topology shifts; failures often come from a combination nobody has seen before. You can't look inside, so you read the signals coming out. That's the control-theory definition applied to software.

## How the book defines it

*Observability Engineering: Achieving Production Excellence* (Charity Majors, Liz Fong-Jones, George Crabtree, Shahrokh Moshiri) opens with a strict version:

> Observability for software systems is a measure of how well you can understand and explain any state your system can get into, no matter how novel or bizarre. You must be able to comparatively debug that state across all dimensions of system state data and their combinations, in an ad hoc iterative investigation, without being required to define or predict those debugging needs in advance. If you can understand any bizarre or novel state without shipping new code, you have observability.

Strip it down to three things:

- The problem wasn't anticipated; you're not limited to questions you thought to ask.
- The data keeps enough context and labels — user, version, region, instance, error type — to slice any combination.
- The investigation is iterative: start with the trend, cut into the abnormal group, drill to the request, then pin down the detail in the logs.

One point easy to miss: observability is a property of the system, not a product you buy. Owning a platform doesn't make the system observable; whether the data can be combined freely and whether the team knows how to investigate is what counts.

## How a few sources phrase it

The wording differs, but the core is the same: understand the current state of a system from the data it produces.

| Source | Phrasing |
| --- | --- |
| *Observability Engineering* | Understand any novel state from existing telemetry through ad hoc, cross-dimensional investigation — no predefined questions, no code change. |
| Dynatrace | The ability to measure the current state of a system based on the data it generates, such as logs, metrics, and traces. |
| Honeycomb / Charity Majors | The ability to ask arbitrary questions about your environment without having to know ahead of time what you wanted to ask. |

Vendor wording leans on "understanding the current state"; the book sets the bar higher: whether you can handle something you haven't seen before.

## Monitoring vs. observability

The two get conflated, but they're layered, not competing.

Monitoring watches rules you defined in advance: success rate, disk watermark, alert when a threshold breaks. It answers "is the system healthy?" and covers what you already decided to watch. Observability faces something you haven't seen, working from signals to find the cause — answering "why did it behave this way?"

A dashboard shows a red light when a gauge trips; observability is a teardown kit that can still reconstruct what happened when a problem has no gauge at all.

Mature teams use monitoring to hold the known line first, then observability to chase unknown failures. They reuse the same signals and tooling; the difference is the way of analyzing, and the range of problems covered.

## The three signals

The "three pillars" are the three basic signal types:

- **Metrics** — numeric values over time: request rate, success rate, latency, CPU usage. Good for trends, alerts, and dashboards, but coarse and light on context.
- **Logs** — records of discrete events: what was done to whom, the result, and when. Good for reconstructing detail, but a log alone doesn't tell you where the request sits in the path.
- **Traces** — the full path a request takes across services, made of spans. Good for locating which hop stalled or which service is the bottleneck.

In practice they chain together: metrics circle the abnormal group, traces lock onto the failing service, logs expand the specific error. Events, profiling, and dumps are supplementary signals.

The three pillars are data types, not observability itself. Having all three collected only sets the starting line; retained context and free-form slicing are what set the level.

## A concrete example

One afternoon, checkout failures creep up without any dashboard alert: overall success rate is still inside the threshold, and only part of the users are affected.

There's no ready view, so you work from the signals: slice failure rate by version, region, and payment channel to find the new version and one channel where it concentrates; pull a few representative requests to see where the path stalls; then read the logs to tell whether it's a downstream timeout or a boundary condition from this release.

No dashboard was pre-built for this, and no instrumentation had to go back in — the existing data was enough to investigate. Conversely, if a dimension has no label and you must add instrumentation and redeploy to answer, that's a gap in your current observability.

## Common misconceptions

- Buying tools doesn't buy observability. Retained context, dimension design, and investigation methods are what decide it.
- Observability doesn't replace testing or architecture design. It helps you understand production behavior; it can't fix missing contracts or fragile dependencies.
- Data quality sets the depth: sampling, label cardinality, structuring, and context propagation all limit how far you can drill.
- Get a monitoring baseline before exploring. If metrics and alerts don't hold the bottom line, the team stays firefighting with no room for deep investigation.

## Wrap-up

Observability comes from control theory: inferring internal state from external outputs. In distributed software, it means working out unanticipated problems from high-cardinality, high-dimensional signals. Monitoring guards the known; observability explores the unknown; they complement each other. Metrics, logs, and traces are the starting point; being able to slice freely is what counts.

Later posts will cover metric design, structured logging, tracing and context propagation, OpenTelemetry instrumentation, and SLOs and alerting.

## Further reading

- [Dynatrace — Observe and explore](https://docs.dynatrace.com/docs/observe-and-explore)
- [Honeycomb — How Observability Differs from Traditional Monitoring](https://www.honeycomb.io/blog/observability-differs-traditional-monitoring)
