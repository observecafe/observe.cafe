---
title: "What Is an SLO"
date: 2026-12-26T14:00:00+08:00
draft: false
translationKey: service-level-objectives
summary: "An SLO is a quantified reliability commitment with a time window. This post starts from the frustration of threshold alerting, clarifies SLI, SLO, and SLA, explains error budgets and burn-rate alerts, and shows how a payment service defines its SLIs and SLOs in practice."
tags: [slo, error-budget, reliability, alerting, observability]
categories: [deep-dive]
---

## In one sentence

An SLO (Service Level Objective) is a **measurable reliability target with a time window**, for example "over a rolling 30 days, successful requests must be at least 99.9% and p95 latency below 300ms."

It is neither a slogan nor a red line on a dashboard. It turns "is the service reliable enough?" into a number, and makes decisions around that number. An SLO measures the quality users actually feel, not how busy the machines look.

## Starting from the trouble with alerts

Many teams meet reliability management through alerts—and often get burned by them first.

CPU above 80%, disk above 85%, latency above 200ms, error rate above 1%: the rules pile up and the pages at night increase. Most of these alerts don't mean a user was actually affected. CPU can spike during a batch job, a busy disk can belong to a machine that traffic already failed over away from, and a brief latency blip may go unnoticed by anyone.

At the other extreme, during a real incident the alerts cannot say how serious it is or how much room remains. Someone picks "99.99% availability per year" out of thin air, with no plan for what that number costs or what happens when it is missed.

An SLO addresses exactly this: decide what "good" means for users and where unacceptable begins, fix it in a number, and let alerts and decisions revolve around that number.

## SLI, SLO, and SLA

The three terms are often used interchangeably, but they are three layers:

- **SLI (Service Level Indicator)**: a measurement of reliability, such as the ratio of successful requests, p95 latency, or correctly processed tasks per minute. It is the measured value.
- **SLO (Service Level Objective)**: the target an SLI must meet within a time window, such as "availability ≥ 99.9% over a rolling 30 days." It is the internal pass mark.
- **SLA (Service Level Agreement)**: a formal, usually contractual commitment to customers, with remedies such as credits or refunds when it is missed. It is the agreement with consequences.

The relationship is: measure with SLIs, set internal targets with SLOs, and put the external commitment in an SLA. The SLO is usually stricter and more detailed than the SLA, leaving headroom for the external promise. An SLA of 99.95% might sit above an internal SLO of 99.9%–99.95%—note that the smaller the percentage, the looser the target.

In short, the SLI is the ruler, the SLO is the pass mark, and the SLA is the contract with customers.

## Choosing good SLIs

Half of a good SLO depends on choosing the right SLI. A common mistake is using infrastructure metrics as SLIs: CPU usage, disk IO, memory. They matter, but they describe machine state rather than user experience. A service can return requests fine at 100% CPU, and run with low CPU while failing because a downstream timed out.

Better SLIs start from the user's perspective and are usually a ratio of good events to total events:

- Availability: successful requests / total requests. "Success" must be defined carefully—whether 5xx counts as failure and whether business error codes count should align with what users perceive.
- Latency: requests within a latency threshold / total requests, for example "95% of requests return within 300ms."
- Error rate: the share of failed requests, which is essentially the flip side of availability.
- Throughput: correctly processed tasks per unit time, common for asynchronous pipelines.

Two principles help. First, keep it small and focused: two or three SLIs for a core service are enough; dozens mean no real priority. Second, it must be measurable and collected automatically—an SLI tracked by hand rarely survives a quarter.

Distinguish the two settings. Request-driven services revolve around success rate and latency. Data pipelines have no "user request," so they look at freshness and throughput, such as "the delay between a message being produced and being queryable staying under five minutes."

## How high should the target be

The classic beginner move is to reach for 99.99% or even 99.999%. Reliability is not higher-is-better in isolation; it is a balance between user happiness and maintenance cost.

Start from what users and the business can tolerate. Payment, login, and ordering paths are sensitive to failure and warrant tighter targets; internal reports and offline jobs can tolerate occasional slowness or retries and do not need four nines. Also look at history: if the service has long run at 99.92%, demanding 99.99% tomorrow means constant breach, and the target loses credibility. A realistic approach is to set a target slightly above the current level and tighten it over time rather than jumping in one step.

The numbers translate into downtime, which makes the trade-off concrete:

| Availability target | Allowed downtime in 30 days |
|---|---|
| 99% | about 7.2 hours |
| 99.9% | about 43 minutes |
| 99.95% | about 21.6 minutes |
| 99.99% | about 4.3 minutes |

So 99.9% sounds like only 0.1% off perfect, but it budgets roughly 43 minutes of downtime per month. Whether that is enough is something the team should decide knowingly.

## Error budgets: where SLOs really earn their keep

The most valuable companion concept is the **error budget**, calculated simply:

```text
Error budget = 1 − SLO
```

For a 99.9% target, the budget is 0.1%—about 43 minutes of unavailability (or an equivalent volume of failed requests) over 30 days. This is the amount of imperfection the team is explicitly allowed to spend.

With a budget, the tension between engineering speed and reliability gets an objective referee. When budget is ample, you can ship new features and change architecture freely; when it is nearly exhausted, freeze risky changes and prioritize stability. Instead of arguing about whether to ship, the team looks at the remaining budget: how much risk is still affordable.

The budget also ties the SLO to real data. It is not a guess; it is computed from the SLI over the window. More failed requests mean less budget left.

## Choosing the time window

An SLO must carry a time window; without one, "99.9%" means nothing—meeting it on one day says little about the month.

The common choice is a rolling 28- or 30-day window, where any moment looks back over the past 28/30 days. It is smooth, so a failure doesn't get "reset" at the calendar month boundary, and it roughly matches the user's monthly experience cycle. Calendar-month or quarter windows are another option: clean boundaries make external reporting easy, but a small failure early in the month colors the whole month, and behavior is stiff at the boundary.

Rolling windows are more common in practice. A longer window makes the SLO harder to breach but alerts react more slowly; a shorter window is more sensitive but trips on normal blips. This trade-off comes up again with alerting.

## From SLO to alerts: burn rate

Many teams define SLOs but never use them for alerts, falling back to CPU thresholds. That wastes the SLO. SLO-driven alerting watches the **error budget burn rate**:

```text
burn rate = actual error rate / error rate allowed by the SLO
```

A burn rate of 1 means the budget is being consumed exactly on plan; above 1 means faster than planned; the larger the number, the more urgent the incident. If the allowed error rate is 0.1% and the current rate is 1%, the burn rate is 10.

Alerting directly on "SLO breached" has two problems. A long window reacts late at the start of an incident; a short window fires on normal noise. The mature approach, popularized in the SRE Workbook, is **multi-window, multi-burn-rate alerting**: evaluate a long window to confirm persistence and severity, and a short window so the alert clears quickly after recovery; both must cross the threshold to notify.

For a 99.9% SLO over 30 days, typical starting parameters are:

| Alert level | Long window | Short window | Burn rate | Budget consumed at firing |
|---|---|---|---|---|
| Page | 1 hour | 5 minutes | 14.4× | about 2% |
| Page | 6 hours | 30 minutes | 6× | about 5% |
| Ticket | 3 days | 6 hours | 1× | about 10% |

14.4× means that at this rate, roughly 2% of the monthly budget would be consumed within an hour—a serious incident in progress, worth paging immediately. 6× corresponds to about 5% over a longer window and is still urgent. The 1× rule over three days catches slow erosion: "at this trend the budget will run out," which merits a ticket rather than a middle-of-the-night page. Tune the numbers to your own SLO window and team rhythm.

Alerts change character as a result: not "a resource crossed a threshold," but "user experience is burning through the reliability budget we promised," and every alert corresponds to real impact.

## A concrete example

Take the payment service. The team sets two user-facing SLOs:

- Availability: over a rolling 30 days, success rate of `POST /v1/payments` ≥ 99.9% (5xx and explicitly failed payment business codes count as failures);
- Latency: 95% of payment requests within 500ms over the same window.

The SLI data needs no separate system. The [wide events](/posts/wide-events/) from the payment service already carry `http.response.status_code` and `duration.ms`, and [OpenTelemetry](/posts/open-telemetry/) semantic conventions keep the field names consistent across services; aggregating success and total counts by route at query time produces the SLI and lets the team compare against the SLO and compute the remaining budget.

During the failure-rate incident, the new version plus a channel timeout pushed errors to 1%—ten times the allowed 0.1%, a burn rate around 10. The 14.4× one-hour rule may not yet have fired, but the 6× six-hour rule alerts first, and the on-call engineer follows the method from [What Is Observability](/posts/what-is-observability/)—slice metrics, jump through the Trace, read logs—to pinpoint the downstream channel timeout. Afterward, the incident review can cite how much SLO budget was burned and whether the release freeze policy triggered, instead of a vague "it felt serious."

## How to implement

**1. Start with one or two core services and their SLIs.** Begin with the most user-sensitive paths such as payment, login, and ordering. Write down exactly what counts as success so each team computes the same number.

**2. Calibrate targets with history.** Look at the real success rate and latency over the past month or two and set a reachable target, tightening it each quarter.

**3. Reuse existing telemetry.** Derive SLIs from metrics or wide events where possible; don't maintain a separate SLO statistics pipeline that will inevitably disagree with the main one.

**4. Set an error-budget policy.** Allow normal iteration when budget is ample; freeze risky releases and schedule stability work when it runs low. Agree on the policy with engineering and the business in advance, not during an incident.

**5. Alert on burn rate, by severity.** Fast burn pages; slow burn creates tickets. Use multiple windows to reduce noise, and review periodically whether each alert actually corresponded to user impact.

**6. Review and adjust continuously.** Once a quarter, check whether the SLO is still right: tighten it if it is too loose, relax it if the team is constantly breaching, and clarify ambiguous SLI definitions. SLOs are living documents.

## Common misconceptions

- **"An SLO is just a threshold line on a dashboard."** A threshold is monitoring; an SLO is a target with a time window, an error budget, and decisions attached. One watches a single metric; the other governs overall reliability over a period.
- **"99.99% availability is always better."** An overly high target paralyzes releases, raises cost, and can lose credibility if it is unreachable. Match the target to user needs and current reality.
- **"The SLA is the SLO."** The SLA is the external contract with consequences; the SLO is an internal management target. Treating the SLA directly as the internal goal is often too loose and lacks budget and alert design.
- **"CPU and disk can be SLIs."** They are causes and means, not user experience. Infrastructure metrics suit resource alerts, but shouldn't replace request-oriented SLIs.
- **"Setting an SLO prevents outages."** It doesn't stop failures; it measures their impact and gives budgets and alerts a basis. Failures still happen—the point is faster response and better-grounded decisions.
- **"More alerts mean more safety."** Alerts unrelated to the SLO are mostly noise that drowns the important signals. Burn-rate alerts are valuable precisely because they are few and targeted.

## Summary

An SLO turns reliability into a measurable, time-bounded target: the SLI measures user experience, the SLO sets the pass mark, the error budget grants a spendable allowance of imperfection, and burn-rate alerts notify only when real user impact accumulates. It doesn't replace monitoring and tracing; it organizes those signals so releases, alerts, and reviews make decisions from the same numbers. Starting with one or two core services, a couple of SLIs, and data from existing wide events and metrics is far more practical than designing a perfect company-wide SLO system up front.

A follow-up post will cover context propagation and sampling, how to structure logs and connect them to wide events, and running the Collector in production; error-budget policy and concrete multi-window alert configuration can be expanded separately.

## Further reading

- *Site Reliability Engineering: How Google Runs Production Systems*, chapters 3, 4, and 6 (Embracing Risk, Service Level Objectives, Monitoring Distributed Systems)
- *The Site Reliability Workbook*, SLO and Alerting on SLOs chapters (the original multi-window, multi-burn-rate parameter tables)
- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
