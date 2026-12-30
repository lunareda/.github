# M16 · Design optimization and experiment data

[Roadmap](../ROADMAP.md) · **Aug–Sep 2027**

Turn M14 measurements and M15 parameterized layouts into a reproducible
optimization and benchmarking pipeline.

## Scope

- [ ] Define declarative tunable parameters, bounds, matching groups, operating
  conditions and multi-constraint specification briefs (including practical area,
  noise or mismatch bounds so solutions remain physically realistic).
- [ ] Log full run provenance (environment, tool and PDK versions, seed, inputs,
  realized netlist, cost, raw measurements and failure reason) with strict cache
  invalidation on model, corner or setting changes and bounded parallelism.
- [ ] Benchmark a hand baseline against simple search and at least one
  conventional optimizer under fixed simulation budgets across multiple briefs.
- [ ] Version the experiment dataset, keep related corner and design variants
  grouped so evaluation splits remain leak-free, verify reuse licenses and freeze
  the benchmark protocol before training any model.

## Evidence for completion

- [ ] The hand baseline and seeded conventional search reproduce from scratch in
  a clean environment within declared tolerances, with infeasible designs,
  timeouts and failures accounted for explicitly.
- [ ] Summary reports recompute deterministically from stored records, cached
  and fresh runs agree and held-out evaluation briefs contain no leakage.

**Defer** distributed cluster scheduling until profiled local execution proves
to be the bottleneck.
