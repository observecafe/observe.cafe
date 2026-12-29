---
title: "Why Modern Analytical Databases Choose S3 + Parquet"
date: 2026-12-29T11:30:00+08:00
draft: false
translationKey: s3-and-parquet
summary: "A growing wave of modern analytical databases, time-series stores, and observability backends have converged on object storage (the S3 API) plus Apache Parquet. This post explains why tightly coupled storage struggles at scale, what S3 and Parquet each contribute, how an object-storage-first engine works end to end, and where the real boundaries lie."
tags: [storage, parquet, s3, observability, architecture]
categories: [deep-dive]
---

## In one sentence

Modern analytical databases, time-series engines, and backends for logs, traces, and wide events have converged on object storage (the S3 protocol) plus Apache Parquet for a straightforward reason: they offload the two most expensive, hardest-to-maintain parts of a database—durable storage and on-disk file format—to de facto standards, leaving the engine free to focus on write buffering, indexing, caching, and query execution.

This is more than a storage cost cut. It shifts the center of gravity of database architecture: data lives natively on cheap, elastic object storage, compute nodes become stateless workers that scale on demand, and the files themselves are no longer locked inside a single engine.

## Why traditional database storage struggles at scale

Historically, building a distributed analytical or observability database meant building a storage layer from scratch: attach local SSDs or cloud block volumes to every node, implement sharding, replication, and failover yourself, and design a proprietary binary file format.

That approach works fine at small scale. Once data reaches terabytes or petabytes, three tensions surface quickly:

- **Coupled compute and storage inflate the bill**. Extending retention from 7 days to 90 days rarely means just adding disks; you end up adding whole nodes with CPU and memory, paying for compute capacity that sits idle guarding cold history nobody queries.
- **Operational overhead stays high**. A failed node triggers replica repair; scaling out or in means rebalancing terabytes of shards; cross-AZ replication eats bandwidth and introduces split-brain risk. Database teams end up spending a large share of their energy keeping bytes safe on disk rather than making queries faster.
- **Data stays trapped in proprietary formats**. Once data lands inside one engine's private files, other analytical tools, batch jobs, or audit scripts cannot read it directly—forcing teams to build export pipelines and pay for duplicate copies.

In observability, those tensions are even sharper. Logs, distributed traces, and [wide events](/posts/wide-events/) arrive at high volume with dozens or hundreds of fields per record. Over 95% of those records may never be read after ingestion, yet during an incident or a monthly [SLO](/posts/service-level-objectives/) review, engineers still expect to scan arbitrary high-cardinality dimensions in seconds. Backing all of that history with expensive local-disk clusters quickly becomes unsustainable.

## Why S3 (object storage)

Teams do not pick object storage because it is fast. On the contrary, single-request latency sits in the tens of milliseconds, files cannot be modified in place, and there are no POSIX filesystem semantics. Object storage wins on three deeper engineering properties.

**1. An order of magnitude cheaper, with durability built in.** You pay only for the bytes stored without pre-provisioning disk capacity for peak load, at a fraction of the per-GB monthly cost of cloud block storage. Cross-AZ erasure coding, replication, and hardware replacement are handled underneath, freeing the database from implementing its own distributed consensus and shard rebalancing for durable storage.

**2. True separation of storage and compute.** Once object storage is the single source of truth, compute nodes stop hauling terabytes of state. During query spikes, you can spin up stateless workers in seconds to scan in parallel and scale them back down when quiet. If a node dies, you replace it without waiting hours for data to rebuild.

**3. High aggregate throughput over a universal protocol.** Many engineers dismiss object storage as slow by confusing latency with throughput. Modern cloud networks routinely offer tens to over 100 Gbps; the VLDB 2023 paper *Exploiting Cloud Object Storage for High-Performance Analytics* demonstrated that when engines issue large, highly concurrent reads, querying directly against object storage can approach the throughput of data warehouses backed by local SSD caches. Meanwhile, the S3 API has become a universal interface—available across public clouds, private clouds, and on-premises deployments—so building against `PUT`, `GET`, and `Range GET` lets a database run almost anywhere.

## Why Parquet (columnar file format)

Object storage alone is not enough. Dumping raw JSON or plain-text logs straight into S3 makes storage cheap, but every query has to download entire files and parse them line by line, blowing up both network bandwidth and CPU.

Apache Parquet fills the missing half: reading as little data as possible and scanning it fast over high-latency object storage. A Parquet file is laid out roughly like this:

```text
+-------------------------------------------------------+
| Magic Number ("PAR1")                                 |
+-------------------------------------------------------+
| Row Group 1                                           |
|   ├── Column A Chunk (Page 1, Page 2, ...)            |
|   ├── Column B Chunk (Page 1, Page 2, ...)            |
|   └── Column C Chunk (Page 1, Page 2, ...)            |
+-------------------------------------------------------+
| Row Group 2                                           |
|   ├── Column A Chunk ...                              |
|   └── ...                                             |
+-------------------------------------------------------+
| Footer Metadata                                       |
|   ├── Schema definition                               |
|   ├── Byte offsets for every Row Group / Column Chunk |
|   └── Statistics (Min / Max / Null Count) + Bloom Filter |
+-------------------------------------------------------+
| Footer Length (4 bytes) | Magic Number ("PAR1")       |
+-------------------------------------------------------+
```

Four traits in this layout pair naturally with object storage:

- **Column pruning with HTTP `Range GET`**. Most analytical queries touch only three or four columns out of eighty (for example, timestamp, status code, channel, and duration). The engine reads the Footer at the end of the file to get exact byte offsets for those columns, then issues `Range GET` requests for only those byte ranges—never transferring the remaining columns over the network. For [wide events](/posts/wide-events/) with dozens of attributes, this is an ideal fit.
- **High compression that cuts both storage and network cost**. Values within a single column share the same type and often repeat heavily, making dictionary encoding, run-length encoding (RLE), and delta encoding very effective before general-purpose codecs like Zstd or Snappy even run. Structured events written to Parquet frequently shrink to around a tenth of their raw JSON size, cutting both storage bills and read bandwidth at once.
- **Embedded statistics for block-level pruning (predicate pushdown)**. The Footer and Page Index store min/max values and null counts for each Row Group and Page, and can include Bloom filters. When filtering by time range, status code, or service name, reading the Footer alone lets the engine skip the vast majority of non-matching blocks before downloading payload bytes.
- **Open standard with vectorized execution**. Parquet's columnar layout maps cleanly to modern in-memory columnar formats (such as Apache Arrow) and CPU SIMD instructions, letting engines aggregate batches directly without converting row by row into objects. Because the format is open, the same files can be queried by a real-time engine and read directly by offline jobs or scripts without vendor lock-in.

## Putting them together: what an object-storage-first engine looks like

S3 provides cheap, durable storage for large immutable objects, and Parquet provides an efficient columnar layout—but neither solves real-time writes, small-file explosion, transactional consistency, or hot-query latency by itself. Modern object-storage-first (often called zero-disk) databases typically add four layers on top:

```text
Write stream (OTLP / SQL / Batch)
        │
        ▼
  Ingest nodes (in-memory buffer + WAL to disk/object storage for durability)
        │  Batch, sort, columnar-encode, periodic PUT
        ▼
  ┌──────────────────────────────────────────────────────┐
  │               Object Storage (S3 API)                │
  │   Immutable Parquet files + Metadata Manifest        │
  └───────────────┬──────────────────────────────┬───────┘
                  │ Background compaction        │ Range GET (by column/block)
                  ▼                              ▼
        Merge small files / expire     Stateless query nodes (+ local NVMe/RAM read cache)
```

1. **Write buffering and WAL**: Incoming records are not written to S3 one by one. Ingest nodes buffer batches in memory by time or partition while appending to a write-ahead log (WAL—increasingly also flushed in small batches to low-latency object storage or a lightweight log layer) for durability. Once a size or time threshold is reached, the batch is encoded into a Parquet file and uploaded with a single `PUT`.
2. **Background compaction**: Frequent flushes inevitably produce many small Parquet files, hurting scan speed and inflating API charges. Stateless background workers asynchronously merge small files into well-sized files (tens to hundreds of megabytes), re-sort rows by time and hot dimensions to sharpen min/max pruning, and purge expired data.
3. **Metadata manifest and transactions**: Because object storage lacks native multi-file transactions, the database maintains a lightweight manifest—or adopts an open table format specification such as Apache Iceberg—tracking which Parquet files belong to the current snapshot and what time or partition ranges they cover. Writers atomically commit a new manifest once files finish uploading, so readers always see a consistent snapshot.
4. **Local disks demoted to pure cache**: Query nodes still use local NVMe drives and RAM to cache hot blocks and Parquet Footers, but local disks no longer hold the only copy of any data. Cache hits return in sub-second time; node restarts or replacements simply warm back up from S3, taking away most of the traditional storage operations burden.

Compared side by side, the architectural shift is clear:

| Dimension | Traditional local-disk / block storage | S3 + Parquet decoupled storage |
|---|---|---|
| Storage & compute | Tightly coupled; adding storage often forces adding compute | Fully decoupled; query nodes scale elastically on demand |
| Durability & replicas | Managed by the database (sharding, replicas, failover) | Delegated to the underlying object store |
| Long-term retention cost | High; often forces hot clusters plus unqueryable cold archives | Low; weeks to years of history stay online in one tier |
| Format & ecosystem | Proprietary files tied to one engine | Open columnar format shared directly across engines |
| Primary challenges | Slow scaling, heavy shard rebalancing on failures | Small-file management, write visibility, point-lookup indexes, API costs |

## Looking at it through observability: a concrete example

Return to the payment service from earlier posts.

Every day, the payment path emits several terabytes of [wide events](/posts/wide-events/) and trace Spans through [OpenTelemetry](/posts/open-telemetry/). Routine on-call dashboards mostly look at the last 15 minutes, yet during a subtle incident or a quarterly review, engineers regularly need to inspect failures from 25 days ago filtered by a specific `tenant.id`, `service.version`, and `payment.channel`—the ad-hoc multi-dimensional drill-down described in [What Is Observability](/posts/what-is-observability/).

On a traditional local-SSD cluster, budget limits often force hot retention down to 7 days. Older data is either dropped or archived into compressed cold bundles; investigating something from 25 days ago means waiting half an hour—or hours—to rehydrate it.

With an S3 + Parquet backend, the path gets much simpler:

1. Collectors forward wide events and Spans to ingest nodes, which buffer, sort by `service.name` and timestamp, and flush Parquet files to object storage every few tens of seconds at roughly a tenth of the raw JSON size. Background compaction periodically merges them into hundred-megabyte blocks.
2. Everyday queries covering the last hour or two hit local NVMe and RAM caches on query nodes, feeling virtually identical to a local-disk cluster.
3. When an engineer needs to inspect 502 errors from version `2.4.1` on a specific channel from 25 days ago, the query engine consults the manifest for that day's Parquet files, reads their Footers to skip Row Groups without 502s or version `2.4.1`, and fires parallel `Range GET` calls for only four columns—`timestamp`, `tenant.id`, `downstream.duration.ms`, and `error.type`—returning results in seconds.
4. Querying data from 5 minutes ago or 60 days ago uses the same interface and the same dataset, with no cold-tier migration or manual restore step.

## Not a silver bullet: real costs and boundaries

This pattern has spread rapidly, but it carries real trade-offs. Five hard boundaries matter before adopting it:

- **Unsuitable for high-frequency row updates and millisecond OLTP**. Object storage is immutable and Parquet is a batch columnar format. If your workload runs tens of thousands of single-row balance updates per second under strict transactional guarantees, row-oriented OLTP databases remain irreplaceable. Trying to update individual rows frequently on top of Parquet piles up delete files and quickly drives read amplification and compaction overhead out of control.
- **Small files and API request costs**. Flushing batches that are too small—or over-partitioning into tens of thousands of tiny tenant directories at once—floods object storage with kilobyte-sized files. Scan speed collapses, and `PUT`, `GET`, and `LIST` request charges can easily exceed storage costs themselves.
- **Write visibility latency and tail jitter**. Batching means a delay of seconds to tens of seconds before fresh records land in Parquet. Offering near-real-time visibility requires merging un-flushed in-memory or WAL buffers with historical S3 Parquet files at query time, adding complexity. Object storage also exhibits occasional hundred-millisecond tail spikes, so latency-sensitive queries still need local caching, prefetching, or hedged requests.
- **High-cardinality point lookups need extra indexes**. Parquet min/max statistics prune ordered columns like timestamps very effectively, but fail almost completely on randomly distributed fields like `trace_id`, `order.id`, or `user.id`, where almost every Row Group's range spans the target ID. Sub-second point lookups by `trace_id` still depend on careful sort keys, Bloom filters, or secondary inverted indexes.
- **Cross-region networking and egress fees**. Object storage stays cheap only when compute runs in the same region (ideally over zero-egress in-region paths). Pulling large scans across regions can turn data transfer into the largest line on the bill.

## Practical criteria for evaluation and adoption

When evaluating databases or observability backends built on S3 + Parquet, four checks help separate solid engineering from buzzwords:

**1. Match your read/write profile first.** Append-only ingestion paired with time- or dimension-scoped scans and aggregations—logs, traces, metrics, wide events, event analytics, data warehouses—is this architecture's sweet spot. High-concurrency in-place updates are not.

**2. Look at retention windows and hot-to-cold ratios.** If you only keep 3 days of ultra-hot data that stays resident in RAM anyway, object storage saves little. If you need 30 days, 90 days, or years of history queried intermittently, decoupled storage pays off dramatically.

**3. Benchmark caching, fresh-write visibility, and compaction isolation.** Do not test only cold full-table scans. Check three things: whether records written 2 seconds ago are queryable, whether cache hit rates hold steady under concurrent dashboard traffic, and whether background compaction competes with live queries for CPU and bandwidth.

**4. Verify whether openness is real.** Two systems can both sit on S3 + Parquet while behaving very differently: one follows an open table format like Iceberg with transparent layouts readable by other engines, while another treats S3 merely as a raw disk behind proprietary metadata, indexes, and encryption. If avoiding lock-in matters to you, verify this upfront.

## Common misconceptions

- **"S3 has tens of milliseconds of latency, so queries must be slow."** Latency and throughput are separate dimensions. A single `GET` is slower than local NVMe, but Footer pruning, columnar `Range GET`, parallel downloads, and local caching routinely deliver sub-second to few-second analytical queries.
- **"Dumping raw JSON into S3 is just as cheap—why bother with Parquet?"** JSON lowers the per-GB storage rate while shifting cost and wait time onto every query: no column pruning, weak compression, and no block statistics mean downloading and parsing entire payloads every time. Parquet is what makes cheap storage actually queryable.
- **"S3 + Parquet will replace every database."** It is reshaping analytical databases, time-series engines, and observability backends, not transactional OLTP databases. Their access patterns are fundamentally different, and both will continue to coexist.
- **"Object storage is always cheaper than local disks."** Only when file sizes are healthy, caching prevents repetitive re-scans, and compute stays in the same region. Runaway small files or uncached dashboards re-scanning S3 every minute can make API and compute bills higher than local disks.
- **"Using Parquet automatically eliminates vendor lock-in."** An open file format is only the bottom layer. If ingestion protocols, metadata catalogs, secondary indexes, and query dialects remain proprietary, migration still takes real work. Reducing lock-in takes an open file format paired with open table formats and standard ingestion protocols (such as OTLP in observability).

## Summary

Modern analytical databases are converging on S3 + Parquet not out of fashion, but as a natural division of labor built on mature cloud infrastructure. Object storage turns cheap, elastic, durable persistence into a commodity utility; Parquet turns column pruning, high compression, block statistics, and open interoperability into a shared file standard. Building on those two primitives lets engines shed their heaviest distributed storage machinery, turn compute into an elastic stateless tier, and keep tens of terabytes of observability wide events and traces online and queryable at sustainable cost. Its boundaries remain real—small-file control, fresh-write visibility, high-cardinality point-lookup indexing, and the line between analytics and OLTP are still where strong storage engineering proves itself.

## Further reading

- [Apache Parquet Documentation — File Format](https://parquet.apache.org/docs/file-format/)
- [Apache Arrow Documentation — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Apache Iceberg Documentation — Table Specification](https://iceberg.apache.org/spec/)
- Dominik Durner, Viktor Leis, Thomas Neumann, *Exploiting Cloud Object Storage for High-Performance Analytics* (PVLDB, Vol. 16, No. 11, 2023)
- Xinyu Zeng et al., *An Empirical Evaluation of Columnar Storage Formats* (PVLDB, 2023)
