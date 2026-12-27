---
title: "What Is eBPF"
date: 2026-12-27T14:30:00+08:00
draft: false
translationKey: ebpf
summary: "eBPF is a sandboxed execution engine inside the Linux kernel that collects network, system call, application protocol, and profiling signals without changing kernel source code or application code. This post explains its origins and mechanics, and focuses on how eBPF is used in zero-code instrumentation, continuous profiling, kernel-level drill-down, and alongside OpenTelemetry and wide events."
tags: [ebpf, linux, observability, profiling, instrumentation]
categories: [deep-dive]
---

## In one sentence

eBPF (Extended Berkeley Packet Filter) is a controlled sandbox execution mechanism inside the Linux kernel. It lets you dynamically load small, event-driven programs into the kernel to observe—or intervene in—networking, system calls, and function execution without modifying kernel source code, compiling kernel modules, or touching application code.

In the context of observability, think of it as a kernel-level probe layer built into the operating system: instead of wiring an SDK into every application process to see requests and performance, you stand at the kernel boundary shared by all processes and get a unified view of what is happening across the host.

## Why it exists

Before eBPF, observing or extending the Linux kernel meant choosing between two awkward paths.

One was modifying kernel source code, waiting for upstream acceptance, and upgrading kernels—a cycle measured in years. The other was writing loadable kernel modules (LKMs). Modules are flexible, but they run with full kernel privileges: a single null pointer dereference or infinite loop can panic the entire host, and modules often need to be recompiled every time the kernel version changes.

Application-level instrumentation has its own blind spots. A production cluster commonly runs a mix of Go, Java, Python, Rust, and C++ services alongside off-the-shelf databases, reverse proxies, and third-party binaries. Integrating SDKs into every process, keeping versions aligned, and rolling out upgrades takes real engineering effort. For closed-source proxies or legacy binaries without available source code, application-level instrumentation is often not even an option.

The name eBPF comes from classic BPF (cBPF), created in 1992 for packet filtering (the mechanism behind `tcpdump`). Starting around 2014 (Linux 3.18), the community expanded it into a general-purpose register architecture and execution engine that attaches not only to network packets, but also to kernel functions, tracepoints, performance events, and user-space functions. Over the past decade, eBPF has grown into a foundation for three cloud-native domains: networking, runtime security, and observability. This post focuses on its role in observability.

## How it works

From bytecode to telemetry, an eBPF program goes through four core stages: hooks, the verifier, the JIT compiler, and data channels.

```text
User-space loader (bytecode)
        │
        ▼
  ┌───────────┐   Checks memory bounds, null pointers, termination
  │  Verifier │─────────────────────────────────▶ Rejected if unsafe
  └─────┬─────┘
        │ Passed
        ▼
  ┌───────────┐   Compiles to native host instructions
  │    JIT    │
  └─────┬─────┘
        ▼
  Attached to kernel/user-space hooks (kprobe / tracepoint / uprobe / perf / socket)
        │
        ▼  Writes on event trigger
  eBPF Maps / Ring Buffer ──▶ User-space agent ──▶ Metrics / Traces / Profiles backend
```

- **Hooks**: eBPF programs do not run in a background loop; they are event-driven. Common hooks include kernel function entry/exit (`kprobe`/`kretprobe`), stable kernel tracepoints (`tracepoint`), user-space function probes (`uprobe`), network sockets and data paths (`socket`, `tc`, `XDP`), and timer-driven performance events (`perf_event`).
- **Verifier**: This is what makes running custom code inside a production kernel viable. Before loading a program, the in-kernel verifier statically checks every execution path to ensure there are no out-of-bounds memory accesses, no uninitialized registers, and that every loop has a bounded count and terminates. Anything unsafe is rejected outright rather than risking a host crash.
- **JIT compilation**: Bytecode that passes verification is just-in-time compiled into native CPU instructions for the host architecture, running at near-native kernel speed.
- **Maps and Ring Buffer**: After aggregating counters or extracting event payloads in kernel space, the program passes data to a user-space agent through key-value Maps or a Ring Buffer. Aggregating counts and histograms directly inside the kernel sharply reduces the volume of data copied across the kernel-user boundary.

Early eBPF workflows required kernel headers on every target host to compile programs on the fly. Later Linux releases added BTF (BPF Type Format) and CO-RE (Compile Once – Run Everywhere), allowing a program compiled once to relocate kernel struct offsets automatically at load time—making production rollout far simpler.

## What problems it solves in observability

Application instrumentation tells you what the code itself reports. Yet many production incidents live in the seams outside application code: packet drops in the kernel network stack, CPU starvation caused by a noisy neighbor container, intermittent DNS resolution timeouts, threads stalled on file descriptors or locks, or a third-party gateway and legacy service with no instrumentation at all.

Sitting at the operating system layer, eBPF fills two specific gaps:

- **Horizontal coverage of blind spots**: As long as processes run on the same Linux host—regardless of language, source availability, or SDK integration—any traffic passing through system calls, network sockets, or CPU scheduling can be observed uniformly by a single host-level eBPF agent.
- **Vertical drill-down across boundaries**: For the same incident, you can move from application-level HTTP latency down into TCP retransmissions, kernel runqueue delays, disk I/O latency, and exact function call stacks, closing the gap between infrastructure monitoring and application performance visibility.

In practice, observability teams rely on eBPF across three main areas.

## Zero-code instrumentation: golden signals, protocol parsing, and baseline tracing

Most teams first encounter eBPF observability through its zero-code workflow: deploy a DaemonSet on each node and automatically pull running services into your telemetry view without modifying application code, adding startup flags, or restarting processes.

The mechanism generally works in three steps:

1. Attach probes to kernel socket I/O (such as `tcp_sendmsg` and `tcp_recvmsg`) or system call boundaries to capture byte streams and timestamps entering and leaving each process.
2. Recognize common application protocols—HTTP/1.1, HTTP/2, gRPC, and major database and message queue protocols—to parse request methods, routes, status codes, SQL operations, and latencies, producing RED metrics (Rate, Errors, Duration) and service dependency maps automatically.
3. Handle encrypted HTTPS/TLS traffic. At the kernel socket layer, TLS traffic is ciphertext and unreadable as HTTP. To observe it, eBPF attaches `uprobe` hooks to plaintext read/write functions in TLS libraries (such as OpenSSL's `SSL_write`/`SSL_read` or Go's `crypto/tls` entry points), capturing protocol headers before encryption and after decryption—no certificate changes and no man-in-the-middle proxy required.

For distributed tracing, eBPF agents read inbound W3C `traceparent` headers and, under supported execution models, correlate or propagate context to outbound requests made by the same thread or goroutine to assemble baseline cross-service traces. Even when a cluster still contains legacy services nobody wants to touch, the service map no longer turns into a black hole.

Still, this approach has natural boundaries. It sees what enters and leaves at protocol boundaries, not how code branches internally, and it cannot read business fields like order IDs, tenant IDs, payment channels, or feature flags. Under complex asynchronous thread pools, coroutine schedulers, or custom binary protocols, context propagation can also break.

## Continuous profiling and kernel-level drill-down

If zero-code metrics solve "seeing your services first," continuous profiling and kernel-level drill-down solve "why it is slow and which exact function is responsible."

Traditional profiling often means SSHing into a host to capture a one-off sample or enabling a language-specific profiler that carries high overhead and only sees a single runtime's user-space stack. An eBPF-based continuous profiler uses kernel `perf_event` timers to sample at a fixed frequency (for example, 19 Hz or 99 Hz), recording both kernel and user-space call stacks currently running on CPU into an eBPF Map, aggregating them, and exporting periodically.

This brings three practical advantages:

- **Host-wide collection with mixed-language stacks**: A single agent covers C/C++, Rust, and Go alongside Java, Python, and Node.js stacks unwound using runtime metadata—stitching user-space business functions, runtime libraries, system calls, and kernel functions into a single flame graph.
- **Low enough overhead to stay on in production**: With controlled sampling rates and in-kernel aggregation, extra host CPU usage is typically kept around 1%. When an incident hits, you do not have to wait for it to happen again to capture a profile; you inspect the flame graph from the incident window directly.
- **Linking code hotspots to request context**: Emerging profiling specifications—including OpenTelemetry's Profiles signal—attach `trace_id` and `span_id` references to sampled stack frames. From a slow Span, you can drill straight into whether those hundreds of milliseconds went into serialization, regex matching, or lock contention.

Beyond CPU flame graphs, eBPF is equally useful for kernel-level latency diagnosis:

- **Networking and protocol stack**: Track TCP retransmissions, connection resets (RST), handshake latency, and DNS lookup latency per Pod or process to separate network trouble from service slowness.
- **Scheduling and blocking**: Measure runqueue latency—how long a runnable thread waits before getting CPU time—to spot immediately when container CPU throttling (CFS throttling) is inflating tail latency.
- **I/O and system calls**: Measure latency distributions for block device reads/writes, file locks, and specific system calls to pinpoint disk jitter or synchronous flush stalls.

Application instrumentation rarely sees these signals: application code only knows that a `write()` call blocked for 200ms, not whether it stalled on a kernel buffer, a network queue, or host CPU contention.

## How it splits work with OpenTelemetry and wide events

As noted in [What Is OpenTelemetry](/posts/open-telemetry/), the OTel community has brought eBPF directly into its official collection ecosystem along two main tracks:

- **OpenTelemetry eBPF Instrumentation (OBI)**: Captures metrics and baseline Spans for HTTP, gRPC, database, and messaging protocols from outside the process using eBPF, adhering to OTel semantic conventions and exporting over OTLP to a Collector.
- **OpenTelemetry eBPF Profiler**: A host-level continuous profiling agent emitting the OTel Profiles signal, bringing system-wide and cross-language flame graphs into the same telemetry pipeline.

Together, they turn eBPF from a standalone kernel tool into another collection layer within OpenTelemetry—speaking the same semantic conventions and flowing through OTLP into the same Collector as SDK telemetry.

Even so, eBPF does not replace application SDKs or [wide events](/posts/wide-events/). They sit at different layers and see complementary facts:

| Dimension | eBPF zero-code collection | Application SDK / Wide events |
|---|---|---|
| Integration | Deployed per host/node; no code changes | Added as SDK or agent; shipped with code |
| Coverage | Whole-host processes, polyglot stacks, third-party binaries, kernel layer | Instrumented first-party services and business code |
| Strongest signals | Network/TCP, syscalls, baseline RED metrics, continuous profiling | Full distributed traces, high-cardinality wide events, business metrics |
| Business context | Minimal (cannot see tenant, order, or feature flags) | Complete; any business dimension can be attached |
| Context propagation | Relies on protocol parsing and runtime heuristics; fragile in complex async flows | Explicit propagation inside the app; high accuracy |
| Best fit | Rapidly closing blind spots, low-level performance and infrastructure drill-down | Deep business debugging, SLO measurement, tailored observability |

One line sums up the split: **eBPF lights up the foundation and blind spots; SDKs and wide events explain business semantics.** Mature setups typically layer both: core first-party services emit structured wide events and precise [SLO](/posts/service-level-objectives/) metrics via OTel SDKs, while a cluster-wide eBPF layer covers uninstrumented legacy services, gateways, and database proxies and provides always-on profiling and network telemetry.

## A concrete example

Return to the payment service. Suppose the payment path now sits behind a shared C++ egress proxy maintained by the infrastructure team, responsible for mutual TLS and connection pooling with upstream payment channels. That proxy ships as a binary without the business team's OTel SDK.

One afternoon, payment API p95 latency jumps from 180ms to 600ms, firing an SLO burn-rate alert. The team starts with the workflow from [What Is Observability](/posts/what-is-observability/) and [wide events](/posts/wide-events/):

1. Querying payment service wide events shows the added latency sits inside `downstream.duration.ms`, affecting multiple payment channels rather than just one.
2. Pivoting to distributed traces shows the outbound Span from the payment service stalling for 400ms. Because the egress proxy has no SDK instrumentation, the trace stops at a black box, while upstream channels report normal response times.
3. Switching to host-level eBPF telemetry reveals over 300ms of latency between requests entering the proxy and leaving toward upstream channels, with no notable TCP retransmissions or packet drops on the wire.
4. Pulling the eBPF continuous profiling flame graph for the same window shows the proxy process burning heavy CPU inside OpenSSL TLS handshake functions, while kernel scheduling metrics show the container repeatedly hitting CPU throttling.
5. Correlating the flame graph with proxy connection metrics exposes the cause: a recent certificate rotation misconfiguration broke keep-alive connection pooling, forcing a full TLS handshake on every request, saturating the proxy container's CPU quota, and slowing down every channel behind it.

Wide events and traces narrowed the problem to the downstream proxy hop; eBPF protocol metrics, scheduling latency, and always-on flame graphs opened that uninstrumented black box and pointed straight to TLS handshakes and CPU throttling. With both layers connected, the root cause was isolated in one pass without modifying proxy code or guessing.

## How to implement

If you are introducing eBPF observability in production, a practical rollout looks like this:

**1. Verify your kernel and environment baseline first.** Modern eBPF tools (including OBI and most CO-RE collectors) generally require Linux 5.8+ with BTF enabled (confirm `/sys/kernel/btf/vmlinux` exists on hosts). Forcing them onto older kernels usually leads to missing features and brittle compatibility workarounds.

**2. Start with blind-spot services and continuous profiling.** Do not rush to rip out working application SDKs. The highest-return entry points are bringing uninstrumented gateways, legacy services, and polyglot workloads under baseline visibility, and rolling out low-overhead host-wide continuous profiling.

**3. Reuse your existing OTel pipeline.** Pick eBPF agents that emit OTLP and follow OTel semantic conventions so data flows into your existing Collector, enriched with consistent cluster, node, and namespace Resource attributes rather than creating a separate silo.

**4. Keep privileges tightly scoped.** Loading eBPF programs requires elevated privileges. On Linux 5.8+, prefer granular capabilities such as `CAP_BPF`, `CAP_PERFMON`, and `CAP_NET_ADMIN` over granting full `privileged: true` containers, and lock down image provenance and change approvals for the agent.

**5. Budget the collector's own overhead.** Individual eBPF executions are fast, but attaching probes to high-frequency paths (such as every memory allocation or hot kernel helper) or streaming unaggregated raw events to user space can still burn host CPU. Monitor the agent's own CPU, memory, and dropped-event counters continuously.

**6. Set clear expectations for two-layer observability.** Make sure teams understand the boundary: eBPF handles baseline coverage and low-level diagnostics, while business dimensions, custom error codes, and exact SLO definitions still belong in application instrumentation.

## Common misconceptions

- **"With eBPF, we no longer need to write instrumentation code."** eBPF excels at generic protocols, networking, resources, and call stacks, not business semantics. Answering which tenant, promotion, or routing rule caused checkout failures still requires application-level wide events and custom attributes.
- **"eBPF has zero overhead."** It is low overhead, not zero overhead. The higher the probe trigger rate and the heavier the user-space protocol parsing or stack unwinding, the more visible the CPU and memory cost. High-frequency paths still need in-kernel aggregation or sampling.
- **"eBPF automatically stitches complete traces across every microservice."** It works well for synchronous HTTP/gRPC calls, but across thread pools, event loops, asynchronous message queues, or custom binary protocols, kernel-only observation cannot reliably preserve context end to end.
- **"Any Linux machine can run modern eBPF tools out of the box."** eBPF capabilities depend heavily on kernel version and distro configuration (BTF, Ring Buffer, specific helpers). If your fleet still runs 4.x kernels, validate compatibility before rolling out.
- **"eBPF is a monitoring product or specific tool."** eBPF is a foundational capability built into the Linux kernel, not a single piece of software. A wide ecosystem of networking, security, and observability tools—including official OpenTelemetry collectors—is built on top of it.
- **"Running code inside the kernel must be dangerous."** Compared to traditional kernel modules, eBPF programs pass strict static checks by the verifier, providing a much stronger safety boundary. Still, they can inspect data across processes on the host, so capability scoping and supply-chain controls remain essential.

## Summary

eBPF turns the previously closed Linux kernel into a safely programmable observation layer. Through hooks, the verifier, JIT compilation, and Maps, engineers can inspect network stacks, system calls, application protocols, and cross-language flame graphs without modifying kernel or application code. In observability, its real value is not replacing SDKs or wide events, but covering polyglot and black-box blind spots, making continuous profiling safe to run all the time, and bridging the last mile from application metrics down to kernel behavior. Let eBPF cover the foundation, let application instrumentation carry business semantics, and unify both through OpenTelemetry into a single pipeline.

## Further reading

- [eBPF.io — What is eBPF?](https://ebpf.io/what-is-ebpf/)
- [Linux Kernel Documentation — BPF Documentation](https://docs.kernel.org/bpf/)
- [OpenTelemetry — eBPF Instrumentation (OBI)](https://opentelemetry.io/docs/zero-code/obi/)
- [OpenTelemetry eBPF Profiler (GitHub)](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)
- Brendan Gregg, *BPF Performance Tools: Linux System and Application Observability*
