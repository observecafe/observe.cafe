---
title: "Why Arrow and DataFusion Make a Strong Pair"
date: 2026-12-29T13:00:00+08:00
draft: false
translationKey: arrow-and-datafusion
summary: "Standardizing on-disk storage around S3 and Parquet still leaves analytical databases with two hard problems: in-memory format conversion and rebuilding a query engine from scratch. This post explains how Arrow and DataFusion divide the work, why using Arrow as DataFusion's native data model connects reading, execution, extensions, and transport with low overhead, and where the pairing hits practical limits."
tags: [arrow, datafusion, storage, query-engine, observability]
categories: [deep-dive]
---

## In one sentence

Apache Arrow is a columnar in-memory format and transport specification that defines how data is laid out in memory and exchanged directly between components. Apache DataFusion is an embeddable query engine written in Rust that uses Arrow as its internal data model from the ground up.

The pairing works well for two reasons: DataFusion does not have to invent a proprietary in-memory format—operators and extension points pass Arrow batches directly—and with DataFusion, Arrow is no longer just a memory layout spec, gaining SQL parsing, query optimization, and multithreaded vectorized execution.

## Two problems left after standardizing on-disk storage

In the previous post, [Why Modern Analytical Databases Choose S3 + Parquet](/posts/s3-and-parquet/), we looked at how many modern analytical databases and observability backends offload persistence to object storage and Parquet. Getting files onto disk is only the first half. Building a system people can actually query immediately runs into two expensive engineering problems.

The first is the cost of converting between formats. Traditional databases, analytical frameworks, and client drivers each maintain their own memory representations: data decoded from files is converted into the engine's internal layout, converted again when handed to an external plugin or Python analysis tool, and unpacked row by row when sent to clients over JDBC/ODBC. At scale, a large share of CPU time goes into serialization and copying rather than filtering and aggregation.

The second is the difficulty of writing a query engine from scratch. SQL parsing, type checking, projection pushdown, predicate pushdown, join reordering, multithreaded pipeline scheduling, memory limits, and spilling to disk are all substantial engineering efforts. Having every team building a time-series store, log backend, or wide-event engine rewrite all of that easily takes years.

Arrow addresses the first problem; DataFusion addresses the second.

## What Arrow and DataFusion each do

Separating their responsibilities makes it clear why they fit together.

**Apache Arrow** is neither a database nor an on-disk file format. It defines a columnar layout for data in memory, built around the `RecordBatch` (a collection of equal-length column `Array`s):

- Values in the same column sit contiguously in memory, nulls are tracked in a separate validity bitmap, and variable-length strings use an offsets array alongside a contiguous byte buffer. This layout improves cache locality and lets CPUs process data in batches with SIMD instructions instead of chasing pointers row by row.
- When two components agree on this layout, handing data across languages or processes on the same machine (via the C Data Interface or shared memory) only passes pointers and metadata, avoiding copies and deserialization.
- Over the network, Arrow Flight and Flight SQL stream Arrow batches directly over gRPC, avoiding the row-by-row packing and unpacking overhead of traditional JDBC/ODBC drivers.

**Apache DataFusion** is not a standalone, packaged database, but an embeddable Rust query engine library. Originally developed inside the Apache Arrow repository, it graduated into an independent Apache top-level project in April 2024.

What sets it apart from traditional monolithic databases is its open extension architecture (the ACM SIGMOD 2024 paper *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* catalogs more than a dozen extension points):

- `TableProvider` and `CatalogProvider` let you expose Parquet, Iceberg, in-memory buffers, or custom storage as logical tables;
- The `ObjectStore` abstraction connects directly to S3-compatible object storage and local disks;
- `OptimizerRule`, `PhysicalOptimizerRule`, and `ExecutionPlan` let you plug custom index pushdowns, partition pruning, or specialized operators into optimization and execution;
- It supports custom UDFs and UDAFs, and you can bypass SQL altogether by translating PromQL, log query languages, or custom DSLs directly into logical plans.

Because Rust avoids garbage-collection pauses and gives predictable memory behavior, host systems can embed DataFusion directly in-process and focus their effort on the write path, indexing, and domain semantics.

## Why they fit together so cleanly

Many engines support importing and exporting Arrow, but DataFusion and Arrow are more tightly coupled in three specific ways.

**First, Arrow is DataFusion's native internal format, not an adapter at the boundary.** Many traditional engines convert their internal structures to Arrow only at input and output for ecosystem compatibility, while running operators on a private format inside—paying a conversion tax anyway. DataFusion has used `RecordBatch` to drive its entire pipeline (`SendableRecordBatchStream`) from day one. Filter, HashAggregate, Sort, and Join all pass the exact same structure, and low-level execution calls directly into the vectorized kernels in the Arrow Rust crate (`arrow-rs`).

**Second, Arrow makes DataFusion's embeddability practical.** DataFusion's main draw is letting the host system plug in its own data sources, functions, and operators. If those extension traits passed engine-private types, connecting an external store, writing a custom aggregate, or handing results to Python and downstream services would require glue code at every boundary. Standardizing on `RecordBatch` as the interface contract means every extension works on standard columnar batches, and query output can go straight out over Arrow Flight or cross language boundaries via the C Data Interface.

**Third, the Rust ecosystem connects the full path from S3 + Parquet to the client.** `parquet-rs`, part of the same Arrow Rust ecosystem, decodes column chunks directly into `RecordBatch`es while honoring DataFusion's pushed-down column projections, Row Group statistics filtering, and Page Index skipping. The full data flow looks like this:

```text
Parquet files in Object Storage (S3)
        │  Range GET + Footer pruning + column pruning
        ▼
  parquet-rs ──▶ Decode into Arrow RecordBatch
        │
        ▼
  DataFusion execution pipeline (Filter → HashAggregate → Sort)
        │  Pass RecordBatch between operators, reuse arrow-rs vectorized kernels
        ▼
  Arrow Flight / Flight SQL / C Data Interface
        │
        ▼
  Dashboards / BI / Python / Upstream services
```

Combined with the previous post, a common layered breakdown in modern analytical databases looks like this:

| Layer | Common standard | Responsibility |
|---|---|---|
| Durable storage | Object storage (S3 protocol) | Low cost, high durability, storage-compute separation |
| On-disk file format | Apache Parquet | Column pruning, high compression, block-level statistics |
| Table format & metadata | Apache Iceberg / Manifest | Snapshot isolation, partition evolution, atomic commits |
| Memory & transport | Apache Arrow / Arrow Flight | Columnar memory layout, cross-component exchange, batch streaming |
| Query planning & execution | Apache DataFusion | Optimizer, multithreaded parallel execution, modular extensions |

Building a database used to mean writing everything from disk blocks up to client drivers. Now each layer has open, independently evolving components you can assemble, letting teams focus on the layer that matters most for their workload.

## A concrete observability example

Continue with the payment service from [Why Modern Analytical Databases Choose S3 + Parquet](/posts/s3-and-parquet/).

The payment path continuously emits [wide events](/posts/wide-events/) through [OpenTelemetry](/posts/open-telemetry/), with historical data flushed in batches as Parquet files on object storage. During an incident, though, engineers have a practical requirement: they need to look back at records from 25 days ago while also querying hot data written in the last 10 seconds that has not yet been flushed to Parquet, computing latency percentiles and error rates grouped by `payment.channel` and `service.version`.

Building the query layer on Arrow and DataFusion looks roughly like this:

1. Ingest nodes do not expose live events one record at a time. Over short windows (a few hundred milliseconds or a few thousand rows), they pack incoming records in memory into small Arrow `RecordBatch`es inside a hot buffer.
2. The team implements a custom `TableProvider` that maps both the in-memory hot buffer batches and the historical Parquet files on S3 for the requested time range under one logical table.
3. Following the investigation workflow from [What Is Observability](/posts/what-is-observability/), an engineer queries records where `service.version = '2.4.1'` and `http.response.status_code = 502`, selecting only `timestamp`, `tenant.id`, `downstream.duration.ms`, and `error.type`. DataFusion pushes the time range, filters, and column projections down to both hot and cold sources automatically.
4. Historical data is fetched via `Range GET`, skips irrelevant Row Groups, and decodes into `RecordBatch`es; hot data yields its in-memory `RecordBatch`es directly. Both streams merge inside the same multithreaded aggregate operator, and the final result goes back to the dashboard or script over Arrow Flight.

There is no need to maintain two separate query paths for hot and cold data, nor to write a custom SQL optimizer and percentile aggregator from scratch.

## Practical limits in production

Skipping the cost of writing an execution engine does not mean dropping DataFusion into a project solves everything. Four concrete problems still fall on the host system:

- **It handles query execution, not storage or distributed scheduling.** DataFusion is a single-node, multithreaded query engine. Write-ahead logs, small-file compaction, distributed task scheduling and fault tolerance across nodes, access control, and multi-tenant isolation all have to be built by the host system or combined with other components.
- **High-cardinality aggregations can exhaust memory quickly.** Observability queries frequently run `GROUP BY` or joins on high-cardinality dimensions like `user.id` or `trace_id`, causing memory usage to climb fast. Before going to production, you need to configure memory pool limits (`MemoryPool`), tune batch sizes, and verify spill-to-disk paths so one wide query does not OOM the node.
- **Tiny batches and constantly shifting wide schemas slow execution down.** Vectorized execution relies on contiguous arrays of a few thousand rows with stable column types. If the hot buffer slices batches too finely (tens of rows each), or if wide events regularly introduce hundreds of sparse, dynamically added columns, batch coalescing and schema alignment quickly turn into new CPU hotspots.
- **Deep customization carries upgrade maintenance.** Sticking to high-level SQL or DataFrame APIs makes upgrades straightforward. If you implement many internal traits—custom physical operators and optimizer rules—DataFusion moves quickly, and every major version upgrade will require time for refactoring and regression testing.

## Common misconceptions

- **"You pick either Arrow or Parquet."** They address different stages: Parquet is for on-disk storage, focusing on compression ratio and block-level skipping; Arrow is for in-memory computation, focusing on contiguous layout and low-overhead access. The standard pattern is Parquet on disk, decoded into Arrow in memory.
- **"Using Arrow means zero-copy end to end."** Zero-copy mainly eliminates format conversion and full-buffer copies across components and languages. Decompressing and decoding Parquet, compacting arrays after filtering, and sending bytes over a network still allocate and copy memory—performance tuning still depends on profiling real workloads.
- **"You have to write Rust to use DataFusion."** The core library is Rust, but official Python bindings exist, and you can wrap query nodes as a standalone Arrow Flight SQL service for other languages or exchange batches in-process through the C Data Interface.
- **"Switching to Arrow + DataFusion automatically makes queries 10x faster."** Columnar scans and aggregations over millions of rows do see clear gains. But if queries are slow because object storage is packed with small files, partitioning and indexing are missing, or the workload is actually millisecond single-row point lookups and updates (OLTP), swapping the execution engine will not fix it.

## Summary

Arrow and DataFusion work well together not because of novelty, but because their boundaries line up cleanly: Arrow removes cross-component conversion overhead with a shared columnar memory and transport format, and DataFusion builds its optimizer and multithreaded vectorized engine directly on top of it as an embeddable Rust library. Layered over S3 and Parquet, storage, file format, table metadata, memory layout, and execution each have a clear role, so teams building analytical databases or observability backends no longer have to start from zero. Expectations should stay grounded, though: DataFusion solves query execution, while reliable writes, small-file compaction, and memory guardrails for high-cardinality queries remain the host system's responsibility.

## Further reading

- [Apache Arrow Documentation — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Apache Arrow Documentation — Arrow Flight RPC](https://arrow.apache.org/docs/format/Flight.html)
- [Apache Arrow Documentation — Arrow Flight SQL](https://arrow.apache.org/docs/format/FlightSql.html)
- [Apache DataFusion Documentation — Introduction & User Guide](https://datafusion.apache.org/user-guide/introduction.html)
- Andrew Lamb et al., *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* (ACM SIGMOD 2024)
