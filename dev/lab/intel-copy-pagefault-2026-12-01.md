# Large-copy routing, 2026-12-01

The candidate lowers the Intel cached-copy prefetch crossover from 64 MiB to
2 MiB. It reuses `copy_huge_prefetch_sse2`; smaller routes, fill functions,
stack protection and unwind processing are unchanged.

The motivating `byte_size_array` query copies 4,000,000-byte arrays during
materialization and replication. The current CI binaries reproduced a
10.3–10.4% median slowdown on the Xeon Platinum 8175M, with equal logical
allocation and minor-fault counts but more kernel time in the REP route.
This host differs from the CI Sapphire Rapids CPU.

A same-process comparison of the actual processed archives retained all
162 timings across `evex`, `evex512i` and `evex512ri`. The candidate reduced
warm-page streaming medians by 21–24% and fresh-page medians by 12–16%.
All 127 output rows were checked after every sample.

The earlier adverse reuse cases documented in `intel-large-copy-2026-11-11.md`
remain relevant. A short new reuse control also retained adverse wall-time
cells. A separate longer control retained all 520 timings and measured thread
CPU time and scheduler wait: its largest adverse median was 3.9%, while
16–32 MiB medians improved. This does not retrospectively explain every old
sample or establish an improvement on every CPU or workload.

The 2 MiB cutoff is a measured candidate, not an optimal or universal bound.
The cutoff-size sweep, protected-boundary contracts and application/CI
validation remain separate gates. The prefetch instruction is not modeled by
the symbolic executor, so no new unbounded object-code proof is claimed.

Related: https://github.com/ClickHouse/ClickHouse/pull/130343
