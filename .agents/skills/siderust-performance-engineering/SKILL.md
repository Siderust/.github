---
name: siderust-performance-engineering
description: Profile and optimize Siderust bottlenecks or evaluate performance regressions and claims with comparable benchmarks.
---

# Siderust performance engineering

Apply `PERF-001` and `PERF-002` to scientific performance work. Start with the owning crate's benches for a localized path and the benchmark suite guide (`benches/docs/benchmarking.md` relative to the workspace root) for ecosystem comparisons.

1. Identify the workload, metric, and scientific acceptance criteria. For example, measure time per propagation over a stated orbit and time span, with fixed force models, datasets, and error tolerances. Match enabled features, build profile, toolchain, hardware, and thread settings for baseline and candidate. Separate setup, data loading, and warm-up from steady-state execution when those costs answer different questions.
2. Measure the baseline and profile a representative run. Let the evidence distinguish algorithmic work from allocation, copying, cache misses, I/O, or contention. Change the measured bottleneck and use the smallest design that captures the gain.
3. Compare repeated runs under equivalent conditions. Record the command, revisions, configuration, workload, observed variability, and relevant resource tradeoffs. If variability obscures the difference or a comparable baseline is unavailable, state what remains unmeasured.
4. Verify precision, validity bounds, result completeness, and failure behavior against the applicable contract. When the optimization changes the computation, use the scientific validation skill to verify it. For approximate event search, exercise missed or merged events and verify boundary accuracy as applicable under `OBS-002`.

When a measured optimization affects documented guarantees, resource trade-offs, or benchmark instructions, reconcile the affected claims with verified evidence using the [documentation workflow](../siderust-rust-engineering/references/documentation.md).
