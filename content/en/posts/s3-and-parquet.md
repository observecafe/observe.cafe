---
title: "Why Modern Analytical Databases Choose S3 + Parquet"
date: 2026-12-29T11:30:00+08:00
draft: false
translationKey: s3-and-parquet
summary: "Many modern analytical databases, time-series stores, and observability backends build on object storage (the S3 protocol) and Apache Parquet. This post walks through three bottlenecks in self-managed storage layers, what S3 and Parquet each cover, how object-storage-first engines handle reads and writes, and where the setup hits limits on latency, small files, and point lookups."
tags: [storage, parquet, s3, observability, architecture]
categories: [deep-dive]
---

## In one sentence

Many modern analytical databases, time-series stores, and backends for logs, traces, and wide events run on object storage (the S3 protocol) paired with Apache Parquet. The reason is straightforward: the two most expensive, hardest-to-maintain parts of a database—durable storage and the on-disk file format—already have mature, general-purpose standards. Using them directly lets engineering teams focus on write buffering, indexing, caching, and query execution.

As a result, data lands directly in cheap, elastic object storage, compute nodes stay stateless, and the files themselves are no longer tied to a single database engine.

## Why self-managed storage gets harder at scale

Historically, building a distributed analytical or observability database meant managing the storage layer yourself: attach local SSDs or cloud block volumes to each node, write your own sharding, replication, and failover logic, and define a proprietary on-disk file format.

That setup runs reliably at small scale. Once data grows into terabytes or petabytes, three problems become hard to ignore:

- **Coupled storage and compute push costs up with cold data.** Extending retention from 7 days to 90 days rarely means just adding disks. You usually have to scale out entire storage nodes with CPU and memory, leaving a lot of compute sitting around for historical data that is rarely queried.
- **Operational overhead stays heavy.** Failed nodes need replica rebuilds, scaling requires moving terabytes of shards, and cross-AZ synchronization consumes bandwidth while introducing split-brain risk. Database teams often spend more time keeping data safely on disk than improving queries.
- **Data gets locked inside proprietary formats.** Once written into one engine's private files, other analytical tools, offline batch jobs, or audit scripts cannot read it directly—forcing teams to maintain export pipelines and store a second copy.

This hurts most in observability. Logs, traces, and [wide events](/posts/wide-events/) arrive at high volume with dozens or hundreds of fields per record. Most of that data is never opened after it is written, yet during an incident or a monthly [SLO](/posts/service-level-objectives/) review, engineers still expect to scan arbitrary high-cardinality dimensions in seconds. Keeping tens of days of history on local-disk clusters makes it hard to keep the bill down.

## Why S3 (object storage)

Teams do not choose object storage because it is fast. Single-request latency sits in the tens of milliseconds, files cannot be modified in place, and there are no POSIX filesystem semantics. It gets chosen for three more fundamental properties:

**1. Low cost with built-in durability.** You pay for actual bytes stored instead of pre-provisioning empty disks for peak load, at a fraction—often a fifth to a tenth—of the monthly per-GB cost of cloud block storage. Cross-AZ erasure coding, replication, and failed-drive replacement are handled underneath, letting the database drop the hardest part of distributed replication and rebalancing.

**2. Stateless compute.** With the single source of truth in object storage, compute nodes no longer carry terabytes of local state. You can spin up extra nodes to scan in parallel during query spikes and scale back down when idle; if a machine fails, you replace it without waiting hours for replicas to rebuild.

**3. High aggregate throughput over a universal API.** Calling object storage "slow" often mixes up single-request latency and total throughput. Modern cloud networks routinely provide tens to hundreds of Gbps. The VLDB 2023 paper *Exploiting Cloud Object Storage for High-Performance Analytics* showed that with high concurrency and large range reads, an analytical engine querying object storage directly can approach the throughput of a data warehouse backed by local SSD caches. On top of that, the S3 API has become a standard interface with compatible implementations across public clouds, private clouds, and on-premises clusters—building against `PUT`, `GET`, and `Range GET` works across environments.

## Why Parquet

Object storage alone is not enough. Dumping raw JSON or plain-text logs straight into S3 keeps storage cheap, but every query has to download full files and parse them line by line, saturating both network bandwidth and CPU.

Apache Parquet addresses how to read as little data as possible over high-latency object storage and process it fast once read. A Parquet file is laid out roughly like this:

```text
+------------------------------------------------------------+
| Magic Number ("PAR1")                                      |
+------------------------------------------------------------+
| Row Group 1                                                |
|   ├── Column A Chunk (Page 1, Page 2, ...)                 |
|   ├── Column B Chunk (Page 1, Page 2, ...)                 |
|   └── Column C Chunk (Page 1, Page 2, ...)                 |
+------------------------------------------------------------+
| Row Group 2                                                |
|   ├── Column A Chunk ...                                   |
|   └── ...                                                  |
+------------------------------------------------------------+
| Footer Metadata                                            |
|   ├── Schema definition                                    |
|   ├── Byte offsets for each Row Group / Column Chunk       |
|   └── Statistics (Min / Max / Null Count) + Bloom Filter   |
+------------------------------------------------------------+
| Footer Length (4 bytes) | Magic Number ("PAR1")            |
+------------------------------------------------------------+
```

This layout brings four direct benefits on object storage:

- **Column pruning with HTTP `Range GET`.** Analytical queries often touch only three or four out of eighty fields (such as timestamp, status code, channel, and duration). The engine reads the Footer at the end of the file to find the byte offsets for those columns, then uses `Range GET` to fetch only them—the remaining dozens of columns never cross the network. This saves substantial traffic for [wide events](/posts/wide-events/) with many fields.
- **High compression that reduces both storage and read volume.** Values in the same column share a type and repeat locally. Combining dictionary encoding, run-length encoding (RLE), and delta encoding with Zstd or Snappy typically compresses structured events to roughly a tenth of their raw JSON size.
- **Block-level skipping via statistics (predicate pushdown).** The Footer and Page Index record min/max values and null counts for every Row Group and Page, and can also store Bloom filters. When filtering by time range, status code, or service name, reading the Footer alone lets the engine skip most non-matching blocks.
- **Open format suited to vectorized execution.** Decoded columnar data maps straight into columnar in-memory layouts (such as Apache Arrow), where CPU SIMD instructions can aggregate batches without converting row by row into objects. Because the format is open, offline jobs and other engines can read the same files directly instead of going through one system.

## The four layers that turn it into a database

S3 handles durable persistence for large immutable objects, and Parquet handles the columnar file layout. Together they are still not a database—they do not solve real-time writes, small-file growth, multi-file transactional consistency, or hot-query latency. Modern object-storage-first (also called zero-disk) architectures typically add four layers on top:

```text
Write stream (OTLP / SQL / Batch)
        │
        ▼
  Ingest nodes (in-memory buffer + WAL to disk/object storage for durability)
        │  Batch, sort, columnar-encode, periodic PUT
        ▼
  ┌────────────────────────────────────────────────────────┐
  │                Object Storage (S3 API)                 │
  │    Immutable Parquet files + Metadata Manifest         │
  └───────────────┬────────────────────────────────┬───────┘
                  │ Background compaction          │ Range GET (by column/block)
                  ▼                                ▼
      Merge small files / expire       Stateless query nodes (+ local NVMe/RAM read cache)
```

1. **Write buffering and WAL**: New records are not written to S3 one by one. Ingest nodes batch them in memory by time or partition while writing to a write-ahead log (WAL—many newer designs also flush small WAL batches straight to low-latency object storage or a lightweight log layer) for durability. Once a size or time threshold is hit, the batch is encoded into Parquet and uploaded in a single `PUT`.
2. **Background compaction**: Frequent flushes produce many small Parquet files, which slow down scans and raise API request charges. Background jobs asynchronously merge small files into larger ones (tens to hundreds of MB), re-sort them by hot dimensions like timestamp and service name to improve min/max pruning, and remove expired data.
3. **Metadata manifest and snapshots (Manifest / Catalog)**: Object storage does not provide cross-file transactions on its own. The database keeps a metadata manifest (or uses an open table format like Apache Iceberg) listing which Parquet files belong to the current valid snapshot and what ranges they cover. Updating the manifest atomically after uploads finish ensures readers always see a consistent view.
4. **Local disks demoted to read-only cache**: Query nodes still use local NVMe drives and RAM to cache hot blocks and Footers, but local disk no longer holds the only copy of any data. Cache hits return in sub-second time; restarting or replacing a node simply falls back to S3, cutting operational complexity significantly.

Comparing the two approaches side by side:

| Dimension | Traditional local-disk / block storage | S3 + Parquet decoupled storage |
|---|---|---|
| Storage & compute | Tightly coupled; adding storage often requires adding compute | Decoupled; compute nodes scale elastically with query load |
| Durability & replicas | Database manages sharding, replication, and failover | Handled by the underlying object store |
| Long-term retention cost | High; often split into hot clusters plus hard-to-query cold archives | Low; weeks to years of data stay in one tier, always queryable |
| Format & ecosystem | Proprietary format tied to a single engine | Open columnar format readable directly by multiple engines |
| Main challenges | Slow scaling, heavy shard rebalancing on node failure | Small-file control, write visibility, point-lookup indexes, API fees |

## A concrete example

Take the payment service from earlier posts.

Every day, the payment path emits several terabytes of [wide events](/posts/wide-events/) and trace spans through [OpenTelemetry](/posts/open-telemetry/). Everyday dashboards mostly look at the last 15 minutes, but when debugging edge-case failures or reviewing quarterly incidents, the team often needs failure details from 25 days ago for a specific `tenant.id`, `service.version`, and `payment.channel`—the arbitrary-dimension drill-down covered in [What Is Observability](/posts/what-is-observability/).

On a local-SSD cluster, budget limits usually kept hot data to 7 days. Older records were either deleted or packed into cold archives; looking up an event from 25 days ago meant waiting half an hour or even hours just to restore data.

After switching to an S3 + Parquet backend:

1. Collectors send wide events and spans to ingest nodes, which sort them in memory by `service.name` and timestamp and flush a Parquet file to object storage every few tens of seconds, at roughly a tenth of the raw JSON size. Background compaction periodically merges small files into hundred-megabyte blocks.
2. Routine dashboards and live incident queries covering the last hour or two hit hot blocks in memory and local NVMe cache on query nodes, with response times close to a local-disk cluster.
3. To inspect 502 errors from version `2.4.1` on a specific channel 25 days ago, the query engine checks the manifest for that day's Parquet files, reads the Footers to skip Row Groups without 502s or that version, and runs concurrent `Range GET` calls for just four columns—`timestamp`, `tenant.id`, `downstream.duration.ms`, and `error.type`—returning results in seconds.
4. Querying data from 5 minutes ago or 60 days ago goes through the same entry point and the same dataset, with no cold-tier migration or manual restore.

## Real costs and boundaries

This architecture is widely adopted, but it is far from universal. Five hard constraints need to be accounted for before choosing or deploying it:

- **Poor fit for high-frequency single-row updates and millisecond OLTP.** Object storage cannot be modified in place, and Parquet is an immutable format built for batch reads and writes. Workloads doing tens of thousands of balance updates per second, single-row state changes, and strict transactions still require row-oriented OLTP databases. Trying to mutate individual rows frequently on Parquet means constantly writing delete files, which quickly drives read amplification and compaction costs out of control.
- **Small files degrade performance and inflate API bills.** Flushing batches that are too small, or splitting directories across tens of thousands of tenants at once, quickly fills object storage with kilobyte-sized files. Scan speeds drop sharply, and `PUT`, `GET`, and `LIST` request fees can exceed storage costs themselves.
- **Real-time visibility and tail latency jitter.** Batch flushing means a delay of seconds to tens of seconds before new records land in Parquet. Making data queryable within two seconds of ingest requires merging unflushed hot data in memory or WAL with historical Parquet files on S3 at query time, which adds real implementation complexity. Object storage also has occasional hundred-millisecond tail spikes, so live dashboards and high-concurrency queries need local caching, prefetching, or hedged requests, alongside proper isolation so background compaction does not compete with live queries for CPU and bandwidth.
- **High-cardinality point lookups require extra indexes.** Min/max statistics prune ordered columns like timestamps effectively, but do little for randomly distributed fields like `trace_id`, `order.id`, or `user.id`—nearly every Row Group's min/max range will contain the target ID. Getting millisecond point lookups by `trace_id` still requires careful sort-key design, Bloom filters, or additional inverted/secondary indexes.
- **Cross-region transfer fees are easy to miss.** Object storage stays cheap only when compute nodes and buckets live in the same region. Pulling large volumes of data across regions can turn egress fees into the biggest part of the bill.

When evaluating options, three checks cover most of what matters: whether your workload is primarily append-only writes with range scans and aggregations; whether your retention window is long enough to justify it (keeping only 3 days of ultra-hot data in memory gains little from object storage); and whether the system actually uses an open table format rather than treating S3 as a raw disk while locking metadata and indexes in proprietary formats.

## Common misconceptions

- **"S3 latency is tens of milliseconds, so queries must be slow."** A single `GET` is slower than local NVMe, but analytical queries depend on post-pruning throughput and cache hit rate. With Footer skipping, columnar `Range GET`, parallel fetches, and local caching, sub-second to few-second responses are common.
- **"Dumping JSON straight into S3 also saves money—why bother with Parquet?"** JSON is cheap to store, but it lacks column pruning, compresses poorly, and has no block-level statistics. Every query has to download and deserialize entire text payloads, giving back the storage savings in scan time and compute.
- **"Object storage is always cheaper than local disks."** Only when file sizes are reasonable, caching works, and compute sits in the same region as storage. Unchecked small files, or uncached dashboards re-scanning S3 every minute, can easily push API and compute bills above local disks.
- **"Using Parquet eliminates vendor lock-in."** The file format is only the bottom layer. If ingestion protocols, metadata catalogs, secondary indexes, and query dialects are all proprietary, migration is still hard. What actually reduces lock-in is pairing an open file format with an open table format and standard ingestion protocols (such as OTLP in observability).

## Summary

The move toward S3 + Parquet in modern analytical databases is a division of labor made possible by mature infrastructure: object storage handles cheap, durable persistence, while Parquet handles column pruning, high compression, and block-level skipping at the file layer. With those two pieces in place, databases no longer have to carry the full weight of distributed storage, compute can scale with query demand, and tens of terabytes of observability wide events and traces can stay online and queryable at manageable cost. Small-file control, fresh-write visibility, high-cardinality point-lookup indexes, and the boundary with OLTP remain real engineering problems—and those layers built on top of S3 and Parquet are usually what determine whether a system works well in practice.

## Further reading

- [Apache Parquet Documentation — File Format](https://parquet.apache.org/docs/file-format/)
- [Apache Arrow Documentation — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Apache Iceberg Documentation — Table Specification](https://iceberg.apache.org/spec/)
- Dominik Durner, Viktor Leis, Thomas Neumann, *Exploiting Cloud Object Storage for High-Performance Analytics* (PVLDB, Vol. 16, No. 11, 2023)
- Xinyu Zeng et al., *An Empirical Evaluation of Columnar Storage Formats* (PVLDB, 2023)
