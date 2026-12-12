# Awesome-Code-Level-Performance-Diagnostics

# Top Code-Level Performance Diagnostics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Continuous Profiling, eBPF Flamegraphs, Live Production Debugging & Method-Level APM*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Code-Level Performance Diagnostics**. These tools pinpoint exact CPU bottlenecks, memory leaks, lock contention, slow database queries, and runtime exceptions down to the exact function, method, and line of code in production environments.

**Examples** include Dynatrace Code-Level Diagnostics, Datadog Continuous Profiler, Sentry, New Relic, AppDynamics, Rookout, Lightrun, Raygun, Polar Signals, and Pyroscope (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for continuous eBPF profiling, language-specific flamegraph profilers, dynamic non-breaking breakpoints, and OpenTelemetry profiling backends — ideal for SREs, performance engineers, and backend developers eliminating latency bottlenecks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Code-Level Diagnostics](https://dynatrace.com)**  
  AI-powered deep code-level visibility automatically capturing method-level execution hotspots, thread contention, and slow SQL statements without code changes.

- **[Datadog Continuous Profiler](https://datadoghq.com)**  
  Always-on production profiler correlating CPU, wall-clock, memory allocation, and lock profiles directly with distributed APM traces and source lines.

- **[New Relic CodeStream & Continuous Profiling](https://newrelic.com)**  
  Full-stack observability platform uniting IDE code-level telemetry, eBPF continuous profiling, and method-level transaction traces.

- **[Cisco AppDynamics](https://appdynamics.com)**  
  Enterprise APM platform offering deep code-level transaction snapshots, call-graph diagnostics, and runtime memory leak detection for JVM and .NET workloads.

- **[Sentry](https://sentry.io)**  
  Developer-first error tracking and code-level performance monitoring platform featuring function-level continuous profiling, flamegraphs, and stack-trace diagnostics.

- **[Lightrun](https://lightrun.com)**  
  Developer observability platform enabling real-time dynamic logs, virtual breakpoints, and code-level performance metrics in live production without redeploys.

- **[Rookout (Acquired by Dynatrace)](https://dynatrace.com)**  
  Live production debugging solution allowing engineers to set non-breaking breakpoints and inspect live variable states and call stacks on the fly.

- **[Polar Signals Cloud](https://polarsignals.com)**  
  Managed continuous profiling platform powered by open-source Parca, delivering fleet-wide eBPF CPU and memory flamegraphs with minimal overhead.

- **[Grafana Cloud Profiles (Pyroscope)](https://grafana.com)**  
  Hosted continuous profiling service correlating line-level flamegraphs with metrics, logs, and distributed traces in Grafana.

- **[Raygun APM & Crash Reporting](https://raygun.com)**  
  Code-level performance diagnostics and crash reporting suite tracing slow requests directly to problematic methods and source commits.

## Open-Source GitHub Projects

- **[Grafana Pyroscope](https://github.com)**  
  High-scale open-source continuous profiling platform storing and querying CPU, memory, and mutex flamegraphs across Go, Java, Python, Rust, .NET, and eBPF.

- **[Parca](https://github.com)**  
  Continuous profiling platform for analyzing CPU and memory usage down to the line number over time using eBPF (`parca-agent`) and pprof compatibility.

- **[OpenTelemetry eBPF Profiler](https://github.com)**  
  Whole-system, cross-language continuous profiler donated by Elastic to OpenTelemetry, capturing mixed native and managed stack traces with <1% overhead.

- **[async-profiler](https://github.com)**  
  Low-overhead sampling CPU, allocation, wall-clock, and lock profiler for the JVM that avoids the Safepoint bias problem and outputs flamegraphs/JFR.

- **[py-spy](https://github.com)**  
  Sampling profiler for Python programs written in Rust that inspects live production Python processes and generates flamegraphs without modifying code or restarting.

- **[rbspy](https://github.com)**  
  Low-overhead sampling CPU profiler for Ruby written in Rust, capable of attaching to running production Ruby processes safely.

- **[pprof (Google)](https://github.com)**  
  Foundational visualization and analysis tool for profiling data, rendering interactive call graphs, top functions, and source-annotated disassembly.

- **[FlameGraph (Brendan Gregg)](https://github.com)**  
  Canonical stack trace visualizer converting profiled call stacks from `perf`, eBPF, DTrace, and language profilers into interactive SVG flamegraphs.

- **[eBPF Exporter / bpftrace](https://github.com)**  
  High-level tracing language for Linux eBPF enabling custom on-the-fly kernel and user-space function latency histograms and stack diagnostics.

- **[Pixie](https://github.com)**  
  CNCF-incubating Kubernetes observability tool using eBPF to automatically collect continuous flamegraphs, full-body HTTP/SQL requests, and resource metrics without instrumentation.

- **[Clinic.js](https://github.com)**  
  Open-source suite (`Doctor`, `Bubbleprof`, `Flame`, `HeapProfiler`) for diagnosing event-loop delays, async bottlenecks, and memory leaks in Node.js applications.

- **[0x](https://github.com)**  
  Single-command Node.js profiling tool that generates interactive V8 flamegraphs to pinpoint hot JavaScript and native C++ code paths.

- **[Samply](https://github.com)**  
  Command-line CPU profiler for macOS and Linux converting native symbolicated stack samples into the rich Firefox Profiler web UI.

- **[Bytehound](https://github.com)**  
  High-performance memory profiler for Linux written in Rust that tracks every allocation with full backtraces to eliminate native memory leaks.

- **[Memray](https://github.com)**  
  Bloomberg's open-source memory profiler for Python tracking allocations in Python code, native C/C++ extensions, and allocator calls with flamegraph reports.

- **[Scalene](https://github.com)**  
  High-performance, line-level CPU, GPU, and memory profiler for Python distinguishing Python execution time from native C/library overhead.

- **[Eclipse Memory Analyzer (MAT) / HeapHero](https://github.com)**  
  Fast, feature-rich Java heap dump analyzer for finding memory leaks, retained object trees, and GC roots in production JVM snapshots.

- **[Perfetto](https://github.com)**  
  Google's open-source production profiling and system-wide execution tracing suite with a high-performance timeline UI for multi-gigabyte traces.

- **[Gperftools (Google Performance Tools)](https://github.com)**  
  High-performance multi-threaded `tcmalloc` implementation paired with CPU and heap-checking profilers for C/C++ services.

### Additional Strong Open-Source Options

- **[OpenTelemetry SDKs & Auto-Instrumentation](https://github.com)** for span-level method tracing and trace-to-profile exemplars.
- **[Jaeger](https://github.com)** and **[Grafana Tempo](https://github.com)** for correlating distributed request spans with continuous code profiles.
- **[Valgrind (Callgrind / Massif)](https://github.com)** and **[Linux perf](https://github.com)** for deep instruction-level cache miss and branch misprediction diagnostics.
- **[Inferno](https://github.com)** for high-speed Rust port of the FlameGraph stack-collapsing and SVG rendering pipeline.
- Many community **pprof + OTLP** bridges for unifying multi-language runtime profiles into a single queryable store.

**Frameworks for building custom systems**: Combine **Grafana Pyroscope** or **Parca**, **OpenTelemetry eBPF Profiler**, **async-profiler / py-spy**, and **Grafana Tempo** for end-to-end, line-level production diagnostics.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Continuous profilers and eBPF agents require Linux kernel compatibility checks (typically kernel 4.19+ or 5.8+ with BTF enabled) and should be benchmarked under peak production load.
- Live production debugging tools and memory dump analyzers can capture sensitive runtime variables or PII; enforce strict RBAC, redaction, and encryption controls.

---

**Made for SREs, performance engineers, kernel hackers, and backend developers.**  
Let's make code-level performance diagnostics more open, low-overhead, and transparent.
