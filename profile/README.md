<div align="center">

<img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunareda.svg" width="120" alt="">

# LunarEDA

**Open-source tools for designing chips, written in Rust.**

Draw a circuit, simulate it with its digital parts, read the waveforms, and draw and check the layout.<br>
On your desktop, with the open PDKs SKY130, GF180MCU and IHP SG13G2. You can draw and simulate in your browser too.

[Website](https://lunareda.org) ·
[Download](https://github.com/lunareda/lunarschem/releases/latest) ·
[Web app](https://schem.lunareda.org) ·
[Docs](https://docs.lunareda.org) ·
[Examples](https://github.com/lunareda/lunarschem-examples)

<img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/demo.gif" width="960" alt="LunarSchem, sped up, making one PWM LED driver: a new project, a Verilog block typed in and laid out, transistors placed and wired around it, one simulation of both, the chip layout wired together, DRC and LVS that pass, and the waveforms before and after layout plotted together">

<sub>From a new project to a checked chip layout on SKY130: Verilog and transistors in one simulation, then the layout, its checks, and a run with the layout's wires. Recorded in the app, sped up, with one wait cut.</sub>

</div>

## The tools

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Tool | What it is for | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Checks&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
| :---: | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarschem.svg" width="40" alt=""> | **[LunarSchem](https://github.com/lunareda/lunarschem)** | **Open-Source Chip Design, from Schematic to Layout.** Schematics, simulation, Verilog and VHDL, in the app that holds it all together | [![Checks](https://github.com/lunareda/lunarschem/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarschem/actions/workflows/check.yml) |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarwave.svg" width="40" alt=""> | **[LunarWave](https://github.com/lunareda/lunarwave)** | Waveforms from SPICE `.raw`, VCD and FST files | [![Checks](https://github.com/lunareda/lunarwave/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarwave/actions/workflows/check.yml) |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarlayout.svg" width="40" alt=""> | **[LunarLayout](https://github.com/lunareda/lunarlayout)** | Chip layouts in GDSII, with DRC, LVS and extraction | [![Checks](https://github.com/lunareda/lunarlayout/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarlayout/actions/workflows/check.yml) |

LunarWave and LunarLayout are built into LunarSchem, so one download brings all three, and ngspice with them. Each also
works on its own. For PDKs, Verilog, VHDL and layout checks, [install some open-source tools](https://docs.lunareda.org/toolchains/)
once.

## Where to start

- **New here?** [Draw and simulate your first schematic](https://docs.lunareda.org/start/first-schematic/).
- **Want the whole path?** The [mixed-signal tutorial](https://docs.lunareda.org/start/mixed-led-driver/) puts Verilog and
  transistors in one chip, simulates both and checks the layout.
- **Learning from finished designs?** [The examples](https://github.com/lunareda/lunarschem-examples) go from a small
  Verilog block to a buck converter. Most use SKY130; a few need no PDK.
- **Coming from xschem?** LunarSchem opens and saves `.sch` and `.sym` files. When it does not find the symbol of a
  part, it tells you which one.

## What we care about

- **Your work is safe.** The code is Rust with `unsafe` forbidden, and after a crash LunarSchem offers your unsaved
  edits again.
- **Your files stay yours.** Schematics are plain text and layouts are GDSII, on your own disk. There are no accounts and
  no analytics.
- **It works with the tools you know.** ngspice, Magic, KLayout, Netgen, Icarus Verilog, Verilator, GHDL and
  LibreLane (on macOS and Linux).
- **Everything can be scripted.** What you can click, a script or an AI agent can do too. The AI Assistant's edits wait for
  your review unless you choose otherwise, and one switch turns AI features off.

## Take part

Report a problem or send a change in the repository of the tool it is about; for LunarSchem, start with
[CONTRIBUTING.md](https://github.com/lunareda/lunarschem/blob/main/CONTRIBUTING.md). The docs are in
[docs.lunareda.org](https://github.com/lunareda/docs.lunareda.org) and the website in
[lunareda.org](https://github.com/lunareda/lunareda.org).

<sub>The tools are free software under GPL-3.0-or-later. The LunarEDA names and logos follow the
[trademark policy](https://github.com/lunareda/.github/blob/main/TRADEMARK.md).</sub>
