# Research plan · Layout-aware analog design

[Roadmap](ROADMAP.md)

**Research question.** Can a locally trained model reduce the number of
post-layout simulations needed to meet analog circuit specifications across
unseen design briefs while maintaining the success rate of conventional
optimization?

Start with one open process and one fixed, layout-sensitive analog topology.
Evaluate amortization across held-out specification briefs (rather than a single
fixed brief where cold-start optimization already converges quickly), and treat
generalization to other circuits and processes as separate experiments. A
reproducible simulation study stands on its own regardless of fabrication
schedules.

| Stage | Research focus | Evidence |
| --- | --- | --- |
| M13–M15 | Identify the bottlenecks that remain after core tool stability and layout automation | Profiled runs, extraction discrepancies and layout sensitivity measurements |
| M16 | Fix the benchmark protocol, constraints, baselines and held-out splits | Frozen protocol, hand baseline and conventional optimizer reproduced in a clean environment |
| M17 | Test whether a local model saves schematic sizing effort across unseen briefs | Held-out comparison with SPICE verification, overhead, abstentions and breakeven cost |
| M18 | Test whether a layout-aware model improves on schematic-only ranking and simple heuristics | Equal-budget comparison with fresh DRC, LVS and parasitic extraction |
| M19–M21 | Measure how well schematic and extracted predictions hold on fabricated silicon | Frozen predictions, rehearsed test plan, bench measurements when available and uncertainty |

Compare hand sizing, conventional optimization, learned schematic ranking and
layout-aware ranking on the same eligible tasks. Use repeated seeds and report
success within budget, simulations and extractions to first valid design,
elapsed time and uncertainty. Count failures, invalid candidates and timeouts.
Report data generation and training costs separately from inference and
verification costs. Keep the conventional method as the default whenever a model
does not demonstrate a verified gain.

Publish all inputs permitted for redistribution, environment versions, code,
model recipes, results and failure analysis. Keep final evaluation briefs out of
model selection and tuning.
