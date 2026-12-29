---
title: "What Is Observability-Driven Development"
date: 2026-12-26T15:00:00+08:00
draft: false
translationKey: observability-driven-development
summary: "Observability-driven development (ODD) brings production evidence into the development process: define the questions and data you need first, ship instrumentation with the code, verify with real signals after release, and feed results into the next iteration. This post covers its loop and boundaries, and explains why it matters even more in the age of AI coding."
tags: [observability-driven-development, odd, ai-coding, engineering-culture, observability]
categories: [deep-dive]
---

## In one sentence

Observability-Driven Development (ODD) means deciding before writing code how you will observe it once it is live.

Concretely: list the questions this change should answer, figure out the fields needed, write the instrumentation together with the feature, and after release verify your assumptions with real data before deciding what to fix next. Production behavior becomes an input to development, not just an operations report afterward.

## Starting from the split between dev and monitoring

A common flow is: developers build and release a feature; monitoring and alerts are added afterward by operations, often only once something breaks.

That works for simple systems. But in distributed systems, many failures come from conditions that only line up in production—real traffic, data scale, downstream jitter, mixed versions. Test environments cannot reproduce all of that. These "unknown unknowns" slip past both tests and threshold alerts.

ODD reverses the order: observability starts at design time, and the developer who wrote the code is also responsible for seeing how it behaves in production.

## What ODD actually is

The term appeared around 2018–2019 alongside distributed systems and DevOps practices. It differs from traditional monitoring:

- Monitoring happens after release, watching known failures against thresholds thought up in advance.
- ODD describes system behavior with structured events, then uses those events to explore problems nobody anticipated—a form of "event-first testing" in production.

"Driven" means two things: the questions decide what data to collect (data-driven instrumentation), and production data decides whether a feature actually works (evidence-driven decisions), rather than "tests passed, no errors" being the finish line. This is the same idea as [What Is Observability](/posts/what-is-observability/), turned into an everyday development habit.

## A loop: from question to review

ODD is a repeating loop with five steps:

1. **Question**: what do I most want to verify after release? E.g., "does the new route lower timeout rate?"
2. **Data**: which fields are needed? Route, channel, status code, downstream duration, error type.
3. **Build**: write the instrumentation into the code and commit, review, and release it together with the feature.
4. **Use**: query the data after release to answer the original question.
5. **Review**: is the data enough? Add fields, change dimensions, or revise the plan? Then loop back.

It pairs naturally with [wide events](/posts/wide-events/): questions define fields, fields become a wide event, and any slice is possible at query time. Field naming follows the [OpenTelemetry](/posts/open-telemetry/) standard so the loop doesn't have to be rebuilt every time.

## It is not "add dashboards after release"

ODD is not about building dashboards once something breaks. Dashboards added afterward mostly reflect what was thought worth watching at the time, and stay trapped in known problems.

ODD is about front-loading: instrumentation is planned at design time as part of the feature, and code review asks "how will we verify this after release?" Fields are versioned with the code; dashboards and alerts are by-products of querying events that already exist, rather than empty views built first.

In other words, you ship not just the application code, but also the instrumentation needed to verify that it behaves as expected in production.

## ODD, TDD, and SLO: differences and connections

All three emphasize "set the standard first, then check the feedback," but they sit at different points in delivery.

TDD (test-driven development) follows red–green–refactor. It runs before release and answers "does the code match the spec I defined in advance?"—deterministic, fast, repeatable cases. ODD runs in production and answers "how does the system actually behave under real traffic and dependencies?"—unknowns, with feedback that arrives as events to query and interpret, not pass/fail assertions.

| Dimension | TDD | ODD |
|---|---|---|
| Feedback stage | Pre-release (dev, testing) | Post-release (production) |
| Question answered | Does it match the expected spec? | What is happening in the real world? |
| Feedback form | Pass/fail, deterministic | Events, metrics, traces to query and interpret |
| Coverage | Cases thought of in advance | Unanticipated behaviors and combinations |
| Main artifact | Test code | Instrumentation, events, queryable data |

The two share roots: both are small feedback loops that front-load verification—tests before implementation, observability design before release. But they complement rather than compete. TDD keeps known paths from regressing; ODD covers production realities tests can't. Conversely, an error a unit test could catch cheaply is far costlier to discover through telemetry after release.

[SLOs](/posts/service-level-objectives/) are the third position: they set targets and a yardstick, not a verification step. ODD is the day-to-day way to meet an SLO—the SLO defines "success rate ≥ 99.9%," and ODD collects that rate and checks whether new code affected it. Without an SLO, ODD's questions drift; without ODD, the SLO lacks a stable data source.

Across the delivery workflow, each piece covers a different stage: TDD guards known paths before release, deployment ships the change, ODD shows how the service actually behaves afterward, and the SLO uses the error budget to decide whether to pause releases. AI can help write tests and add instrumentation, but what to verify, which fields to collect, and where to set the target still need to be decided by humans.

## A concrete example

A payment service is rolling out a new channel route. The traditional path is build, test, release, then wait for alerts.

With ODD:

- Before coding, write the questions: is the new route's success rate higher? What about timeouts and p95? Are failures concentrated in a channel or version?
- Define fields and aggregate them into a wide event—`payment.route`, `http.response.status_code`, `downstream.duration.ms`—committed with the code and checked in review.
- Release to a small percentage, then slice by route and version: timeouts dropped, but one channel on the new version shows a batch of 502s.
- A trace points to a channel-protocol edge case; fix, redeploy, and confirm recovery with the same data.

No customer complaint, no last-minute instrumentation. The same data feeds the SLO error budget.

## What AI development changes

AI coding automates the "writing code" part of the loop. Code output used to be tied to a developer's understanding of it; assistants and agents now generate large volumes of code, tests, and commits in minutes, making releases more frequent.

Two consequences follow: more changes mean a higher chance of failures and unknown combinations; and code is now authored by a human–model mix, with much of it never written line by line by an engineer, weakening intuition about internal behavior when something breaks.

## The blind spot in AI-generated code

A 2026 study had models generate services with injected faults. The code ran and produced lots of logs, but only a small fraction of the injected faults could be located using the signals it emitted; even prompting the model to improve observability yielded limited gains.

That matches experience: AI is good at the happy path but often doesn't know where or how to record exception paths. Its logs may be unstructured text without trace IDs or business context, and still can't be queried when something goes wrong. AI raises code output, not observability quality. Add non-determinism—the same request can yield different implementations—and tests can't cover every variant, so real production telemetry becomes the only verification layer covering all behavior.

## Observability as the feedback layer for AI loops

The development loop becomes:

```text
Plan → Generate → Deploy → Test → Observe → Feed observations into the next plan
```

The first half is accelerated by AI; the part after deployment must be caught by observability. When agents can read traces, logs, and metrics and adjust the next generation, telemetry becomes their self-correction input—structured evidence of which request, route, downstream, and error rate, rather than an error message a human has to translate.

This raises the bar for instrumentation: signals for AI must be structured, consistently named, and carry full context, or the agent gets lost in noise just like a human. Semantic conventions, wide events, and context propagation matter more because humans and machines read the same queryable facts.

Without a reliable observation layer, running the loop autonomously is dangerous: an agent can iterate on wrong feedback and amplify a small issue into a large change. You need to see clearly before you let it change things on its own.

## Observing AI itself, and the engineer's new role

ODD also means observing the agent: which tools it calls, which files it reads, how many tokens it spends, whether it crosses boundaries. The common approach is to bound the blast radius first—one owner per task, one directory per workspace, confirmation required for pushes to shared branches—and then use metrics to track behavior and cost against those bounds.

The engineer's role shifts. Hand-writing every line is no longer the core value; more important is:

- defining what counts as success and failure;
- designing SLI/SLOs and field models usable by both humans and machines;
- reading evidence to judge whether an AI change improved the system or introduced risk;
- setting boundaries and budgets for agents.

As less time goes into writing code by hand, knowing what questions to ask and designing clear fields and SLOs becomes more critical; instrumentation conventions become design work on par with interfaces and data structures.

## How to implement

1. **Start each requirement with one question to answer after release**, even a single sentence; if you can't, you haven't thought through why you're shipping it.
2. **Make instrumentation part of acceptance criteria**: key events, fields, and trace context must be present, or the work isn't done.
3. **Reuse wide events and semantic conventions** with unified naming and granularity—especially when feeding data to AI.
4. **Verify on release, start small**: query the preset data right after a canary, as a fixed step rather than waiting for alerts.
5. **Feed reviews back into the next iteration**: add instrumentation if data is missing, revise assumptions if the judgment was wrong.
6. **Constrain AI-generated code**: require structured events with trace context in coding standards and agent prompts; give agents query tools for self-correction, but keep human approval for key changes.

## Common misconceptions

- **ODD is just more monitoring and dashboards**: dashboards are the result; the core is front-loaded questions, instrumentation shipped with code, and evidence-driven decisions.
- **If AI writes code, humans don't need observability**: the more generated and non-deterministic the code, the more production evidence is needed.
- **Auto-instrumentation solves it automatically**: it covers standard frameworks; exception paths and business fields still need deliberate design.
- **ODD is only for large companies**: small teams can adopt it with the habit of defining questions before instrumentation, using lightweight tools.
- **ODD replaces tests**: tests cover known paths, ODD handles unknown production combinations; they complement each other.
- **Observability is operations' job**: ODD gives it back to developers—whoever writes the code must be able to see its production behavior.

## Summary

ODD moves the "question–instrument–verify–review" loop into development so real production data guides the next change. It complements testing and supplies the data behind SLOs. As AI increases code output and makes line-by-line human review harder to rely on alone, production telemetry becomes the shared basis for verifying changes and keeping agents within bounds. You need a clear view of the system before letting automation modify code on its own.

Upcoming posts will cover context propagation and sampling, connecting structured logs to wide events, running the Collector in production, and governance of AI-agent observability.

## Further reading

- [Martin Fowler — TestDrivenDevelopment](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
- [InfoQ — Observability-Driven Development (Chinese edition)](https://www.infoq.cn/article/l*miqlqk3jkagq2bsivt)
- [Can Large Language Models Generate Observability-Aware Code? (arXiv, 2026)](https://arxiv.org/html/2607.05785)
- [Thoughtworks — What agents do when you're not looking](https://www.thoughtworks.com/insights/blog/generative-ai/what-agents-do-when-you-arent-looking)
- [OpenTelemetry Docs](https://opentelemetry.io/docs/concepts/)
