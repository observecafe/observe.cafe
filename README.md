# 见微小馆 · The Observability Café

> See the small, know the whole. 见微知著.

A personal observability engineering blog at <https://observe.cafe/>. It explains how to collect, reason about, and act on telemetry from distributed systems — metrics, logs, traces, OpenTelemetry, SLOs, alerting, and the practice of building systems you can understand from their signals.

Written for engineers, SREs, and platform and observability practitioners working with distributed systems.

## What this site covers

### Core concepts and principles

- **Observability** — what it means, how it differs from monitoring, and the mental model of answering unknown questions from signals you already have.
- **The three signals** — metrics, logs, and traces: what each contributes, and how they fit together in practice.
- **Foundations** — sampling, context propagation, cardinality, data models, telemetry collection, and storage architecture.

### Hands-on practice

- Instrumentation, dashboard design, alerting, SLOs, cost optimization, platform building, and migration work.

### Tools and ecosystem

- OpenTelemetry and open-source / commercial observability tooling: setup, comparison, selection, and lessons learned.

### Broader observations

- Incident reviews, industry trends, vendor dynamics, and standards evolution.
- Notes on learning paths, career growth, engineering culture, and teamwork.

## Languages

Articles are published in three languages:

- English (default)
- 中文
- 日本語

An RSS feed is available at <https://observe.cafe/index.xml>.

## Start reading

- [What Is Observability](https://observe.cafe/posts/what-is-observability/) — the definition, how observability differs from monitoring, and what metrics, logs, and traces each contribute.

## Repository layout

```
content/
  en/        English content (default language)
  zh-cn/     Chinese translations
  ja/        Japanese translations
```

Each article shares a `translationKey` across the three languages.

## Local development

```bash
hugo server -D   # preview locally, including drafts
hugo             # production build into public/
```
