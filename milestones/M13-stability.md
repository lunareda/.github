# M13 · Stability and engineering maturity

[Roadmap](../ROADMAP.md) · **Jan–Mar 2027**

Make LunarEDA dependable for sustained everyday design work across LunarSchem,
LunarWave and LunarLayout: multi-sheet edits, long simulations, layout checks
and reopening projects without losing data or trust in results.

Use the [example projects](https://github.com/lunareda/lunarschem-examples) and
the [PDK compatibility report](https://docs.lunareda.org/reference/pdk-compatibility/)
as reference baselines, keeping results labelled by tool and PDK versions.

## Scope

- [ ] Exercise complete schematic-to-layout workflows from blank projects and
  imported sheets, verifying connectivity, undo/redo, crash recovery, save and reopen.
- [ ] Run larger hierarchical analog and mixed-signal projects, including designs
  outside the starter examples, and resolve open verification or co-simulation failures.
- [ ] Stress-test long simulations, large waveform traces and iterative layout
  edits; track elapsed time, memory use, crashes, wrong results and friction.
- [ ] Convert confirmed bugs into minimal reproducible cases and regression tests,
  and refresh PDK compatibility results for the release candidate.

## Evidence for completion

- [ ] Clean-environment installs and automated/manual end-to-end runs complete
  the target workflows without crashes, lost edits, silent connectivity faults
  or unexplained result mismatches.
- [ ] Consecutive release-candidate verification passes succeed across supported
  workflows, with tested platforms, versions and known limitations published.

**Focus** on fixing root causes rather than adding unrelated features, and keep
untested platforms or limitations explicitly documented.
