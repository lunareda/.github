# LunarEDA roadmap · 2027–2028

[Vision](VISION.md) · [Research plan](RESEARCH.md)

In 2027 we focus on making everyday analog, digital and mixed-signal design
dependable, improving analysis and layout automation, and testing whether a
locally trained model helps a designer reach circuit specifications sooner.
In 2028 we extend the comparison to physical design and prepare an experimental
test chip for silicon characterization.

## Milestones

Each link describes the goals, scope and completion checks. Dates are target
windows rather than hard deadlines; incomplete items stay open until verified.

| Plan | Target | Focus | Evidence to review |
| --- | --- | --- | --- |
| [M13](milestones/M13-stability.md) | Jan–Mar 2027 | Stability and engineering maturity | Clean-environment end-to-end checks pass with no critical failures |
| [M14](milestones/M14-advanced-engineering.md) | Apr–May 2027 | Advanced analog and mixed-signal analysis | Reproducible operating-point, corner and specification comparisons |
| [M15](milestones/M15-physical-design.md) | Jun–Jul 2027 | Physical design automation | Parameterized constrained layouts pass DRC, LVS and extraction |
| [M16](milestones/M16-optimization.md) | Aug–Sep 2027 | Design optimization and experiment data | Reproducible multi-brief benchmark and conventional search baseline |
| [M17](milestones/M17-machine-intelligence.md) | Oct–Dec 2027 | Local models for schematic design | Held-out comparison against conventional search with SPICE verification |
| [M18](milestones/M18-intelligent-layout.md) | Jan–Mar 2028 | Intelligent physical design | Verified post-layout comparison against a simple layout heuristic |
| [M19](milestones/M19-experimental-silicon.md) | Apr–Jun 2028 | Integrated design and experimental chip | Frozen design package, signoff checks and rehearsed test plan |
| [M20](milestones/M20-tapeout.md) | Jul–Sep 2028 | Tapeout and test readiness | Submission package and receipt (or documented slip) plus verified bench setup |
| [M21](milestones/M21-validation.md) | Oct–Dec 2028+ | Silicon characterization and platform review | Traceable comparison results, release review and next-stage plan |

## Parallel tracks

| Track | 2027 | 2028 |
| --- | --- | --- |
| Software | Exercise LunarSchem, LunarWave and LunarLayout together on complete projects. Automate repeated measurements and constrained layout edits. | Integrate verified local suggestions into editing and close the loop from extraction back to sizing. |
| Research | Define the problem, multi-brief benchmark protocol and conventional baselines before training. Run the first schematic model comparison in Q4. | Measure layout-aware improvements and publish methods, costs, uncertainty and negative results. |
| Silicon | Scope process access, shuttle windows, area, budget and lab constraints early. Select a measurable candidate block and fallback path. | Freeze the comparison chip, submit when approved and characterize returned samples (extending into 2029 if shuttle delivery lands later). |
| Open ecosystem | Turn recurring bugs and limitations into regression tests, examples and documentation. | Publish reproducible artifacts, reusable blocks and replication guides. |

## How to review progress

Review milestone checklists at the end of each quarter, link concrete evidence,
record known limitations and adjust scope as needed. Detailed task plans for
each active milestone are defined when work on that milestone begins. A shuttle
or fabrication delay leaves the software and simulation studies free to proceed.

Report a reproducible issue in the affected tool's repository with the smallest
shareable circuit, tool versions, expected behavior and observed result.
