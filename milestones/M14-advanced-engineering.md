# M14 · Advanced analog and mixed-signal analysis

[Roadmap](../ROADMAP.md) · **Apr–May 2027**

Make device behavior, design trade-offs and multi-corner verification easy to
inspect interactively across representative analog and mixed-signal circuits.

## Scope

- [ ] Inspect transistor operating points and device characterization curves
  (such as gm/Id) directly alongside the schematic, with process, bias, geometry
  and units recorded.
- [ ] Sweep key design parameters interactively and compare waveforms,
  measurements and worst-case process, voltage and temperature (PVT) corners
  across revisions in LunarWave.
- [ ] Connect specification limits to testbench measurements and report passed,
  failed, skipped and non-converging checks clearly.
- [ ] Add sensitivity analysis, and pilot mismatch and Monte Carlo yield checks
  where the underlying PDK models support them, recording seeds, sample counts
  and uncertainty.
- [ ] Scope fabrication access, shuttle windows, area, budget and lab equipment
  constraints to inform later silicon choices.

## Evidence for completion

- [ ] Parameter and corner comparisons reproduce cleanly from saved revisions,
  matching raw simulation measurements within declared tolerances.
- [ ] Schematic versus extracted discrepancies on a mixed-signal test case are
  detected, traced and explained from explicit model assumptions.

**Defer** statistical yield claims where process models cover global corners
only, and keep the initial specification workflow focused on core metrics.
