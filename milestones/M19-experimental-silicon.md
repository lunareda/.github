# M19 · Integrated design and experimental chip

[Roadmap](../ROADMAP.md) · **Apr–Jun 2028**

Select a measurable test-chip candidate informed by the M14 fabrication scoping
and M16–M18 results, confirming process, area, pad/test access, budget and lab
instrumentation before freezing the architecture.

## Scope

- [ ] Include comparable hand-designed, conventionally optimized and ML-assisted
  variants on the same die where area and pin budgets allow, with matched loads
  and observation paths (documenting any compromises).
- [ ] Integrate bias, reset, pads, supplies and digital test control, verifying
  startup without testbench-only stimuli and ensuring every variant is
  observable.
- [ ] Freeze schematics, layouts, tool/PDK versions, constraints and predicted
  performance ranges; complete block- and top-level DRC, LVS, extraction, corner
  and statistical signoff checks plus provider-specific requirements.
- [ ] Rehearse the full measurement procedure on simulated data, defining sample
  tracking, instrument settings, operating conditions and acceptance limits.

## Evidence for completion

- [ ] A versioned design package reproduces all final schematic and post-layout
  comparisons cleanly and traces every metric to an observable test point.
- [ ] Signoff results, known risks and a go/no-go readiness record are archived
  (with peer review where feasible before committing fabrication budget),
  keeping simulation and silicon evidence strictly separate.

**Defer** secondary blocks that jeopardize the primary comparison. Keep a
simulation-only research publication path independent of fabrication access.
