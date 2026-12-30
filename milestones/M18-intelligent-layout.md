# M18 · Intelligent physical design

[Roadmap](../ROADMAP.md) · **Jan–Mar 2028**

Combine M15 parameterized layout generation, M16 experiment tracking and M17
offline review controls on a layout-sensitive analog block where placement and
routing parasitics meaningfully affect specifications.

## Scope

- [ ] Fix load, bias, startup, settling window and extraction settings, and
  separate routing parasitics from device and junction model differences.
- [ ] Represent devices, nets, constraints and placement geometry as a
  structured graph, comparing a simple parasitic predictor against a learned
  graph model where data permits.
- [ ] Rank a bounded set of legal placement and routing edits, surfacing
  affected nets, predicted shifts and uncertainty, and benchmark against a
  simple short-wire placement heuristic.
- [ ] Close the loop back to schematic sizing when extraction violates a
  specification, regenerating the layout and re-running verification after every
  accepted schematic or physical edit.

## Evidence for completion

- [ ] Held-out layouts report prediction error, runtime and extractions needed
  to reach specification under equal budgets against the baseline heuristic.
- [ ] Every recommended final layout passes fresh DRC and LVS and meets all
  agreed limits under fresh extracted simulation.

**Defer** unrestricted automatic layout generation. Retain the simple heuristic
if learning does not show a verified improvement.
