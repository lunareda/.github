<div align="center">

<img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunareda.svg" width="120" alt="">

# LunarEDA

**Building the future of open-source chip design.**

LunarEDA is an open-source platform for analog, digital and mixed-signal IC design.<br>
Draw a schematic, simulate transistors alongside digital logic, then check the layout and see how the wiring changes the waveforms.

Built in Rust for macOS, Linux and Windows. You can also draw and simulate in your browser.

[Website](https://lunareda.org) ·
[Download](https://github.com/lunareda/lunarschem/releases/latest) ·
[Web app](https://schem.lunareda.org) ·
[Documentation](https://docs.lunareda.org) ·
[Examples](https://github.com/lunareda/lunarschem-examples) ·
[Roadmap](https://github.com/lunareda/.github/blob/main/ROADMAP.md)

<img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/demo.gif" width="960" alt="LunarSchem, sped up, making one PWM LED driver: a new project, a Verilog block typed in and laid out, transistors placed and wired around it, one simulation of both, the chip layout wired together, DRC and LVS that pass, and the waveforms before and after layout plotted together">

<sub>From a new project to a checked chip layout on SKY130: Verilog and transistors in one simulation, then the layout, its checks, and a run with the layout's wires. Recorded in the app, sped up, with one wait cut.</sub>

</div>

## Our vision

We want students, independent engineers and small research teams to be able to take a circuit from
an idea to a measured chip with open tools.

Imagine an amplifier that settles too slowly after layout. Would you resize a transistor, change
the compensation capacitor or move two devices closer together? We want LunarEDA to help you
compare those options, explain the trade-offs and test the predictions on silicon.

[Read our vision](https://github.com/lunareda/.github/blob/main/VISION.md)

## The LunarEDA ecosystem

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Tool | What it is for | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Checks&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :---: | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarschem.svg" width="40" alt=""> | **[LunarSchem](https://github.com/lunareda/lunarschem)** | Draw schematics, combine Verilog or VHDL with transistor circuits and run mixed-signal simulations. | [![Checks](https://github.com/lunareda/lunarschem/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarschem/actions/workflows/check.yml) |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarwave.svg" width="40" alt=""> | **[LunarWave](https://github.com/lunareda/lunarwave)** | Compare waveforms, measure timing and analyze frequency response using SPICE `.raw`, VCD and FST files. | [![Checks](https://github.com/lunareda/lunarwave/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarwave/actions/workflows/check.yml) |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarlayout.svg" width="40" alt=""> | **[LunarLayout](https://github.com/lunareda/lunarlayout)** | Edit GDSII layouts, check design rules and connectivity, and extract parasitics. | [![Checks](https://github.com/lunareda/lunarlayout/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarlayout/actions/workflows/check.yml) |

LunarSchem includes LunarWave, LunarLayout and ngspice. You can also use LunarWave and
LunarLayout as standalone applications or Rust libraries.

The desktop tools work with the SKY130, GF180MCU and IHP SG13G2 process design kits (PDKs).
Follow the [toolchain guide](https://docs.lunareda.org/toolchains/) to set up a PDK, digital
simulators and layout checks.

## Start designing

- [Draw your first schematic](https://docs.lunareda.org/start/first-schematic/). Build a CMOS inverter and read its output waveform.
- [Recreate the demo](https://docs.lunareda.org/start/mixed-led-driver/). Combine a Verilog PWM controller with a transistor output stage and check the chip layout.
- [Explore the example projects](https://github.com/lunareda/lunarschem-examples). Start with a small digital block or study a complete buck converter simulation.
- [Bring an xschem design](https://docs.lunareda.org/guides/xschem/). Open existing `.sch` and `.sym` files and resolve missing parts.

## Engineering principles

- **Protect design work.** LunarSchem offers to recover unsaved edits after a crash. The Rust code forbids `unsafe`.
- **Keep files local.** Schematics are plain text and layouts are GDSII. There are no accounts or analytics.
- **Make checks reproducible.** We publish [PDK compatibility results](https://docs.lunareda.org/reference/pdk-compatibility/),
  including disagreements with the underlying tools and known limits.
- **Work with open tools.** We use ngspice, Magic, KLayout, Netgen, Icarus Verilog, Verilator, GHDL and LibreLane (on macOS and Linux).
- **Keep automation under your control.** Scripts and agents use the same commands as the editor.
  You review AI edits by default, and you can turn off all AI features.

## Where we're going

Our first priorities are reliability and analog and mixed-signal design. We'll continue developing
the digital tools alongside them.

| Focus | What we plan to do |
| --- | --- |
| Everyday reliability | Build real circuits end to end, verify behavior across platforms, and fix issues as they surface. |
| Analog and mixed-signal design | Make it easier to explore device behavior, tune parameters and compare trade-offs across operating conditions. |
| Physical design | Generate layouts that respect matching and symmetry, and estimate how wiring affects performance. |
| Local machine learning | Train models to suggest transistor sizes and layout changes, then verify the suggestions through simulation. |
| Silicon validation | Fabricate an experimental chip and compare its measured behavior with our predictions. |

[Explore the 2027–2028 roadmap](https://github.com/lunareda/.github/blob/main/ROADMAP.md)

## Research and collaboration

We welcome engineers, students, researchers and universities interested in circuit optimization,
machine learning for EDA, physical design and experimental silicon.

One question we're studying is whether a locally trained model can reduce the number of post-layout
simulations needed to meet a specification. You can help by reproducing a reference design,
proposing a benchmark or sharing a circuit that exposes a limitation.

[Research plan](https://github.com/lunareda/.github/blob/main/RESEARCH.md)

## Contributing

Report a problem or propose a change in the repository for the tool you use. A small circuit,
the tool versions and the result you expected make a bug report easier to reproduce.

[LunarSchem contribution guide](https://github.com/lunareda/lunarschem/blob/main/CONTRIBUTING.md) ·
[Documentation source](https://github.com/lunareda/docs.lunareda.org) ·
[Website source](https://github.com/lunareda/lunareda.org)

<sub>The tools are free software under GPL-3.0-or-later. The LunarEDA names and logos follow the
[trademark policy](https://github.com/lunareda/.github/blob/main/TRADEMARK.md).</sub>
