# M17 · Local models for schematic design

[Roadmap](../ROADMAP.md) · **Oct–Dec 2027**

Train a compact local model on frozen M16 data to suggest transistor sizing and
compensation edits for a fixed analog topology, working fully offline without a
chat session.

## Scope

- [ ] Compare a simple baseline model against a more complex model only when
  benchmark data justifies it, keeping the training recipe, dataset version and
  valid input range paired with the artifact.
- [ ] Keep model inference compatible with LunarEDA's local-first architecture
  (user-loaded weights, no bundled model, honoring the master AI off switch and
  preserving ordinary editing when no model is configured).
- [ ] Display predicted metric shifts, uncertainty and affected specifications,
  withhold out-of-range suggestions and verify shortlisted edits in SPICE across
  required corners before marking them verified.
- [ ] Apply approved edits through existing commands as a single undoable step,
  and run a repeated-seed comparison against conventional search across held-out
  briefs (tracking inference, verification and amortized training costs).

## Evidence for completion

- [ ] Suggestions can be inspected, SPICE-verified, applied and undone offline;
  unverified or failed simulations cannot appear as verified recommendations.
- [ ] Publish the full comparison, including negative results and breakeven
  training costs. Promote the model only if it reduces effort at equal or better
  success; otherwise retain conventional search as default.

**Defer** arbitrary topology synthesis and claims about unseen processes.
