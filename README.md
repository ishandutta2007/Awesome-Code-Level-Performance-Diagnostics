<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Code-Level Performance Diagnostics Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Code-Level-Performance-Diagnostics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Code-Level-Performance-Diagnostics?style=flat-square&color=gold" alt="GitHub Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Code-Level-Performance-Diagnostics/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Code-Level Performance Diagnostics

> **Curated List of SaaS Platforms & Open-Source GitHub Projects for Continuous Profiling, eBPF Flamegraphs, Live Production Debugging & Method-Level APM**

**Last updated: December 2026**

This repository tracks the top **SaaS observability platforms** and **open-source profiling projects** for **Code-Level Performance Diagnostics**. These tools pinpoint exact CPU bottlenecks, memory leaks, lock contention, slow SQL/database queries, and runtime exceptions down to the exact function, method, and line of code in live production environments.

**Featured categories** include continuous eBPF profiling, language-specific flamegraph profilers (Go, Java/JVM, Python, Rust, Ruby, Node.js, C/C++), dynamic non-breaking production breakpoints, and OpenTelemetry profiling backends — ideal for SREs, performance engineers, DevOps teams, and backend developers eliminating p99 latency bottlenecks.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Application Performance Monitoring (APM) and Continuous Profiling** market is estimated at **$10B–$15B+ annually** (within the broader $30B+ cloud observability sector) and is growing rapidly as cloud-native microservices and AI workloads demand sub-millisecond, line-level visibility.

The sector is **moderately concentrated at the enterprise tier**—dominated by large multi-product observability suites (Datadog, Dynatrace, Cisco AppDynamics, New Relic, Grafana Labs)—while remaining **highly fragmented at the developer-first and open-source layers**, where specialized eBPF profilers, language-specific flamegraph tools, and live debugging startups compete on low overhead and developer ergonomics.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Continuous Profiler](https://datadoghq.com)** | Always-on production profiler correlating CPU, wall-clock, memory allocation, and lock profiles directly with distributed APM traces and source lines. | Starts at **$19–$23/profiled host/month** standalone, or **$40–$48/host/month** bundled with APM Enterprise (includes 4 profiled containers/host). | **14-day free trial** with full feature access on a limited number of hosts (no permanent free tier). | ~$63B–$67B market cap (~$4.28B TTM revenue) |
| **[Cisco AppDynamics](https://appdynamics.com)** | Enterprise APM platform offering deep code-level transaction snapshots, call-graph diagnostics, and runtime memory leak detection for JVM and .NET workloads. | Infrastructure starts at **$6/CPU core/month**; APM/Premium starts at **$33/CPU core/month**; Enterprise starts at **$50/CPU core/month** (billed annually). | **7-day to 30-day free trial** (7 days via AWS Marketplace; up to 30-day PoC via direct enterprise request). | Cisco: ~$63.3B FY26 annual revenue (~$66.9B TTM) |
| **[Dynatrace Code-Level Diagnostics](https://dynatrace.com)** | AI-powered deep code-level visibility automatically capturing method-level execution hotspots, thread contention, and slow SQL statements without code changes. | Foundation & Discovery starts at **$7/host/month**; Infrastructure at **$29/host/month**; Full-Stack at **$58/8 GiB host/month** ($0.01/GiB-hour). | **15-day free trial** with full platform access in sandbox/playground environments (no permanent free tier). | ~$13B–$14B market cap (~$2.18B TTM revenue) |
| **[Rookout (Acquired by Dynatrace)](https://dynatrace.com)** | Live production debugging solution allowing engineers to set non-breaking breakpoints and inspect live variable states and call stacks on the fly. | Embedded in Dynatrace DPS: **$3.60/container/month** ($0.005/container-hour) for code monitoring; Full-Stack from **$58/8 GiB host/month** with unlimited user seats. | **15-day free trial** of the unified Dynatrace platform (no permanent free tier). | Acquired by Dynatrace (~$13B–$14B market cap) |
| **[Grafana Cloud Profiles (Pyroscope)](https://grafana.com)** | Hosted continuous profiling service correlating line-level flamegraphs with metrics, logs, and distributed traces in Grafana. | Pro plan starts at **$19/month** platform fee plus usage (metrics from $6.50/1k active series; logs from $0.05/GB processed). | **Free forever tier**: 10,000 active metric series, 50 GB logs/traces, **14-day retention**, 1 stack, community support. | Grafana Labs: ~$9B valuation (~$600M+ ARR) |
| **[New Relic CodeStream & Continuous Profiling](https://newrelic.com)** | Full-stack observability platform uniting IDE code-level telemetry, eBPF continuous profiling, and method-level transaction traces. | Standard plan starts at **$10/month** for the first Full Platform user (**$99/month** per additional user, up to 5); data overage at **$0.40/GB**. | **Free forever tier**: **100 GB/month** telemetry ingest, **1 Full Platform user**, unlimited Basic users, 8-day retention, 500 synthetic checks/month. | ~$6.5B acquisition valuation (~$1B ARR) |
| **[Sentry](https://sentry.io)** | Developer-first error tracking and code-level performance monitoring platform featuring function-level continuous profiling, flamegraphs, and stack-trace diagnostics. | Team plan starts at **$26/month** (billed annually; $29/month monthly) with unlimited users, 50k errors, 5M spans, 50 replays, and 5 GB logs. | **Free forever Developer tier**: **1 user**, **5,000 errors/month**, 5M spans, 50 session replays, and 5 GB logs (no PAYG overages). | ~$3B+ valuation (~$128M ARR est.) |
| **[Polar Signals Cloud](https://polarsignals.com)** | Managed continuous profiling platform powered by open-source Parca, delivering fleet-wide eBPF CPU and memory flamegraphs with minimal overhead. | Pro tier starts at **$50 per 100 million samples/month** (pay-as-you-go) with unlimited collaborators and 30-day retention. | **14-day free trial** of the full Pro tier with **14-day data retention** and standard rate limits. | Acquired by Dash0 (~$1B valuation; Polar Signals pre-exit ~$25M–$50M est.) |
| **[Lightrun](https://lightrun.com)** | Developer observability platform enabling real-time dynamic logs, virtual breakpoints, and code-level performance metrics in live production without redeploys. | Paid Pro/Enterprise plans scale per developer seat/active agent (estimated **$1,000+/developer/year** via marketplace/enterprise quotes). | **Free forever tier** for individual developers/sandbox testing (basic IDE debugging; excludes RBAC, audit logs, SSO/SCIM, and auto-investigations). | ~$250M–$500M valuation (~$5M–$10M ARR est.) |
| **[Raygun APM & Crash Reporting](https://raygun.com)** | Code-level performance diagnostics and crash reporting suite tracing slow requests directly to problematic methods and source commits. | APM starts at **$80/month** (billed annually; ~$120/month monthly) including **100,000 reserved traces/month**, unlimited users & apps. | **14-day free trial** across APM, Crash Reporting, and RUM (no credit card required). | ~$14.5M ARR est. ($1.4M–$2M raised) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub stars (descending):*

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  CNCF graduated distributed tracing platform for monitoring and troubleshooting complex microservices, correlating request spans with code-level latency bottlenecks.

- **[FlameGraph (Brendan Gregg)](https://github.com/brendangregg/FlameGraph)** [![GitHub stars](https://img.shields.io/github/stars/brendangregg/FlameGraph?style=social&color=white)](https://github.com/brendangregg/FlameGraph/stargazers)  
  Canonical stack trace visualizer converting profiled call stacks from `perf`, eBPF, DTrace, and language profilers into interactive SVG flamegraphs.

- **[py-spy](https://github.com/benfred/py-spy)** [![GitHub stars](https://img.shields.io/github/stars/benfred/py-spy?style=social&color=white)](https://github.com/benfred/py-spy/stargazers)  
  Sampling profiler for Python programs written in Rust that inspects live production Python processes and generates flamegraphs without modifying code or restarting.

- **[Memray](https://github.com/bloomberg/memray)** [![GitHub stars](https://img.shields.io/github/stars/bloomberg/memray?style=social&color=white)](https://github.com/bloomberg/memray/stargazers)  
  Bloomberg's open-source memory profiler for Python tracking allocations in Python code, native C/C++ extensions, and allocator calls with flamegraph reports.

- **[Scalene](https://github.com/plasma-umass/scalene)** [![GitHub stars](https://img.shields.io/github/stars/plasma-umass/scalene?style=social&color=white)](https://github.com/plasma-umass/scalene/stargazers)  
  High-performance, line-level CPU, GPU, and memory profiler for Python distinguishing Python execution time from native C/library overhead.

- **[Grafana Pyroscope](https://github.com/grafana/pyroscope)** [![GitHub stars](https://img.shields.io/github/stars/grafana/pyroscope?style=social&color=white)](https://github.com/grafana/pyroscope/stargazers)  
  High-scale open-source continuous profiling platform storing and querying CPU, memory, and mutex flamegraphs across Go, Java, Python, Rust, .NET, and eBPF.

- **[bpftrace](https://github.com/bpftrace/bpftrace)** [![GitHub stars](https://img.shields.io/github/stars/bpftrace/bpftrace?style=social&color=white)](https://github.com/bpftrace/bpftrace/stargazers)  
  High-level tracing language for Linux eBPF enabling custom on-the-fly kernel and user-space function latency histograms and stack diagnostics.

- **[pprof (Google)](https://github.com/google/pprof)** [![GitHub stars](https://img.shields.io/github/stars/google/pprof?style=social&color=white)](https://github.com/google/pprof/stargazers)  
  Foundational visualization and analysis tool for profiling data, rendering interactive call graphs, top functions, and source-annotated disassembly.

- **[async-profiler](https://github.com/async-profiler/async-profiler)** [![GitHub stars](https://img.shields.io/github/stars/async-profiler/async-profiler?style=social&color=white)](https://github.com/async-profiler/async-profiler/stargazers)  
  Low-overhead sampling CPU, allocation, wall-clock, and lock profiler for the JVM that avoids the Safepoint bias problem and outputs flamegraphs/JFR.

- **[Gperftools (Google Performance Tools)](https://github.com/gperftools/gperftools)** [![GitHub stars](https://img.shields.io/github/stars/gperftools/gperftools?style=social&color=white)](https://github.com/gperftools/gperftools/stargazers)  
  High-performance multi-threaded `tcmalloc` implementation paired with CPU and heap-checking profilers for C/C++ services.

- **[Perfetto](https://github.com/google/perfetto)** [![GitHub stars](https://img.shields.io/github/stars/google/perfetto?style=social&color=white)](https://github.com/google/perfetto/stargazers)  
  Google's open-source production profiling and system-wide execution tracing suite with a high-performance timeline UI for multi-gigabyte traces.

- **[Pixie](https://github.com/pixie-io/pixie)** [![GitHub stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  CNCF-incubating Kubernetes observability tool using eBPF to automatically collect continuous flamegraphs, full-body HTTP/SQL requests, and resource metrics without instrumentation.

- **[Clinic.js](https://github.com/clinicjs/node-clinic)** [![GitHub stars](https://img.shields.io/github/stars/clinicjs/node-clinic?style=social&color=white)](https://github.com/clinicjs/node-clinic/stargazers)  
  Open-source suite (`Doctor`, `Bubbleprof`, `Flame`, `HeapProfiler`) for diagnosing event-loop delays, async bottlenecks, and memory leaks in Node.js applications.

- **[Grafana Tempo](https://github.com/grafana/tempo)** [![GitHub stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)  
  High-volume, minimal-dependency distributed tracing backend that integrates seamlessly with Pyroscope for trace-to-profile exemplars.

- **[Parca](https://github.com/parca-dev/parca)** [![GitHub stars](https://img.shields.io/github/stars/parca-dev/parca?style=social&color=white)](https://github.com/parca-dev/parca/stargazers)  
  Continuous profiling platform for analyzing CPU and memory usage down to the line number over time using eBPF (`parca-agent`) and pprof compatibility.

- **[Bytehound](https://github.com/koute/bytehound)** [![GitHub stars](https://img.shields.io/github/stars/koute/bytehound?style=social&color=white)](https://github.com/koute/bytehound/stargazers)  
  High-performance memory profiler for Linux written in Rust that tracks every allocation with full backtraces to eliminate native memory leaks.

- **[Tokio Console](https://github.com/tokio-rs/console)** [![GitHub stars](https://img.shields.io/github/stars/tokio-rs/console?style=social&color=white)](https://github.com/tokio-rs/console/stargazers)  
  Diagnostic and debugging tool for asynchronous Rust (`tokio`) applications, surfacing task-level poll durations, wakers, and async resource contention in real time.

- **[Samply](https://github.com/mstange/samply)** [![GitHub stars](https://img.shields.io/github/stars/mstange/samply?style=social&color=white)](https://github.com/mstange/samply/stargazers)  
  Command-line CPU profiler for macOS and Linux converting native symbolicated stack samples into the rich Firefox Profiler web UI.

- **[Netflix Vector](https://github.com/Netflix/vector)** [![GitHub stars](https://img.shields.io/github/stars/Netflix/vector?style=social&color=white)](https://github.com/Netflix/vector/stargazers)  
  On-host performance monitoring framework exposing high-resolution system, CPU, and eBPF flamegraph metrics in real time.

- **[0x](https://github.com/davidmarkclements/0x)** [![GitHub stars](https://img.shields.io/github/stars/davidmarkclements/0x?style=social&color=white)](https://github.com/davidmarkclements/0x/stargazers)  
  Single-command Node.js profiling tool that generates interactive V8 flamegraphs to pinpoint hot JavaScript and native C++ code paths.

- **[OpenTelemetry eBPF Profiler](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-ebpf-profiler?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/stargazers)  
  Whole-system, cross-language continuous profiler donated by Elastic to OpenTelemetry, capturing mixed native and managed stack traces with <1% overhead.

- **[rbspy](https://github.com/rbspy/rbspy)** [![GitHub stars](https://img.shields.io/github/stars/rbspy/rbspy?style=social&color=white)](https://github.com/rbspy/rbspy/stargazers)  
  Low-overhead sampling CPU profiler for Ruby written in Rust, capable of attaching to running production Ruby processes safely.

- **[Austin](https://github.com/P403n1x87/austin)** [![GitHub stars](https://img.shields.io/github/stars/P403n1x87/austin?style=social&color=white)](https://github.com/P403n1x87/austin/stargazers)  
  Zero-instrumentation frame stack sampler for CPython written in pure C, ideal for lightweight CPU and memory profiling in production.

- **[Inferno](https://github.com/jonhoo/inferno)** [![GitHub stars](https://img.shields.io/github/stars/jonhoo/inferno?style=social&color=white)](https://github.com/jonhoo/inferno/stargazers)  
  High-speed Rust port of the FlameGraph stack-collapsing and SVG rendering pipeline.

**Frameworks for building custom systems**: Combine **Grafana Pyroscope** or **Parca**, **OpenTelemetry eBPF Profiler**, **async-profiler / py-spy**, and **Grafana Tempo** for end-to-end, line-level production diagnostics.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Continuous profilers and eBPF agents require Linux kernel compatibility checks (typically kernel 4.19+ or 5.8+ with BTF enabled) and should be benchmarked under peak production load.
- Live production debugging tools and memory dump analyzers can capture sensitive runtime variables or PII; enforce strict RBAC, redaction, and encryption controls.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Code-Level-Performance-Diagnostics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Code-Level-Performance-Diagnostics&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Code-Level Performance Diagnostics**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your engineering team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
