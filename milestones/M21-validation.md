# M21 · Silicon characterization and platform review

[Roadmap](../ROADMAP.md) · **Oct–Dec 2028+**

Compare measured hardware against the frozen M19 predictions using the M20 bench
pipeline, and review overall platform maturity and next-stage priorities.
Complete the software and simulation review in Q4 2028 even if shuttle delivery
extends silicon bring-up into 2029.

## Scope

- [ ] When packaged samples arrive, log sample IDs, calibration, operating
  conditions and raw bench measurements across available devices, reporting
  observed spread.
- [ ] Compare hardware results against frozen schematic and extracted
  predictions for each variant, investigating discrepancies before recalibrating
  any model.
- [ ] Report separately whether the silicon functions, how closely predictions
  matched measurements and whether ML reduced design effort—including failures
  and uncertainty.
- [ ] Review installation, interoperability, regression health and open
  limitations across LunarSchem, LunarWave and LunarLayout to guide the next
  release and roadmap.

## Evidence for completion

- [ ] Archive raw datasets, analysis scripts, versioned comparisons and a
  reproducible report; if silicon samples are still in fabrication, publish the
  simulation study with hardware validation clearly marked pending until
  measurements complete.
- [ ] Document the release review and carry unfinished items forward cleanly.

**Defer** broad yield or cross-process claims based on a small sample of dies.
