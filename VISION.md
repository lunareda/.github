# LunarEDA — Vision

We want an individual engineer, a student or a small lab to be able to explore
thousands of circuit designs, understand the trade-offs and take a design all
the way to measured silicon using open tools on hardware they control.

Our first focus is analog and mixed-signal design. We want to bring circuit
simulation, physical design and locally trained machine learning models into
one environment, alongside the digital logic needed to control and test a chip.

## The future we want to build

Imagine designing an amplifier that meets its specifications on the schematic.
After you lay it out, the output takes too long to settle. Which change would
help most — resizing a transistor, adjusting the compensation capacitor or
moving two devices closer together?

We want LunarEDA to help you answer that question while you design.

- Set limits for gain, bandwidth, noise, power and area. Explore circuit
  configurations and see which requirements compete with each other.
- Select a transistor and compare sizing suggestions with its simulated
  operating point and the device characterization curves.
- Estimate how placement and wiring will affect performance before routing.
  Generate layout options that respect symmetry, matching and process rules.
- Compare those estimates with simulations using parasitics extracted from
  each layout. Check the alternatives across process, supply and temperature.
- See which changes helped, which failed and why. Review each edit, keep the
  ones you understand and undo the rest.
- When the chip comes back, compare bench measurements with the predictions
  saved before fabrication. Use the differences to improve the next design.

## Research directions

### Intelligent circuit design

Train local models to recognize circuit structures and use device behavior,
bias conditions and design constraints to suggest changes directly on the
schematic. Show the evidence behind a suggestion and flag unfamiliar designs
where the model may be unreliable.

### Design exploration

Combine numerical optimization, parallel simulation and machine learning to
find promising alternatives. Measure how many simulations and how much time
each method needs to reach the same specifications.

### Schematic and layout co-design

Bring physical effects into sizing decisions early. When extraction reveals
a problem, trace it back to the relevant nets and devices so the designer
can compare changes to the schematic and the layout together.

### Learning from silicon

Fabricate experimental circuits with comparable hand-designed, conventionally
optimized and ML-assisted variants. Measure how closely each matches its
predictions. Evaluate separately whether the design method saved engineering time.

### Open semiconductor research

Make it practical for another lab to reproduce a result, challenge an assumption
or test a new algorithm on the same circuits. Share benchmarks, training recipes,
designs and measurements wherever their licenses and permissions allow.

## Our principles

- **Open by design.** Build on open tools and formats. Document the inputs,
  versions and steps needed to repeat an experiment.
- **Local and optional intelligence.** Keep designs and models under the
  engineer's control. Ordinary editing and verification must work with ML off.
- **Engineering rigor.** Protect saved work and connectivity. Clearly distinguish
  predictions, simulations and bench measurements, including uncertainty and failures.
- **Human understanding.** Make the trade-offs visible and every proposed edit
  reviewable and reversible.
- **Process portability.** Separate process-specific models and rules from
  reusable design methods. State which processes each method has been tested on.
- **Silicon validation.** Test claims against fabricated devices and report
  where the measurements disagree with the models.

## Beyond the first chip

We want the same open environment to support increasingly complex digital,
analog and mixed-signal systems. A student should be able to study a working
circuit, an engineer to adapt it to a new specification, and a research group
to build on the results.

[Explore the 2027–2028 roadmap](ROADMAP.md) · [Read the research plan](RESEARCH.md)
