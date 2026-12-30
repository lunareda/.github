# M15 · Physical design automation

[Roadmap](../ROADMAP.md) · **Jun–Jul 2027**

Connect schematic sizing and analog constraints to repeatable physical layouts
in LunarLayout, starting on one documented open PDK.

## Scope

- [ ] Build on LunarLayout's parametric device generators to preserve stable
  device identity, named pins, fingers and contacts across sizing edits, and
  flag stale layouts automatically.
- [ ] Express matching, symmetry and connectivity constraints, supporting
  interdigitated or common-centroid placement, dummies and guard rings where
  required.
- [ ] Implement procedural or constraint-driven routing for target analog blocks
  and record area, wire lengths and extracted parasitics across revisions.
- [ ] Run DRC, LVS and parasitic extraction (including wiring resistance where
  supported and needed) with post-layout simulations across selected corners.

## Evidence for completion

- [ ] Regenerating multiple legal parameter sets of a constrained analog block
  preserves constraints, passes DRC and LVS and produces fresh extracted
  measurements.
- [ ] Deliberate spacing and wiring faults on disposable copies are caught by
  DRC and LVS and clear cleanly after repair.

**Defer** general-purpose automatic routing across arbitrary topologies and
multiple PDKs. Isolate any extraction tool disagreements before using extracted
results as experiment or training data.
