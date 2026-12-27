<div align="center">

<img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunareda.svg" width="120" alt="">

# LunarEDA

**Open-source tools for designing chips, written in Rust.**

Draw a circuit, simulate it with its digital parts, read the waveforms, and draw and check the layout.<br>
On your desktop or in your browser, with the open PDKs SKY130, GF180MCU and IHP SG13G2.

[Website](https://lunareda.org) ·
[Download](https://github.com/lunareda/lunarschem/releases/latest) ·
[Web app](https://schem.lunareda.org) ·
[Docs](https://docs.lunareda.org) ·
[Examples](https://github.com/lunareda/lunarschem-examples)

<img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/demo.gif" width="960" alt="LunarSchem, sped up, making one PWM LED driver: a new project, a Verilog block typed in and laid out, transistors placed and wired around it, one simulation of both, the chip layout wired together, DRC and LVS that pass, and the waveforms before and after layout plotted together">

<sub>From an empty folder to one simulation of Verilog and SKY130 transistors, then the layout checks of a finished chip from the examples. Recorded in the app and sped up.</sub>

</div>

## The tools

| | Tool | What it is for | |
| :---: | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarschem.svg" width="40" alt=""> | **[LunarSchem](https://github.com/lunareda/lunarschem)** | Schematics, simulation, Verilog and VHDL. The app that holds it all together | [![Checks](https://github.com/lunareda/lunarschem/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarschem/actions/workflows/check.yml) |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarwave.svg" width="40" alt=""> | **[LunarWave](https://github.com/lunareda/lunarwave)** | Waveforms from SPICE `.raw`, VCD and FST files | [![Checks](https://github.com/lunareda/lunarwave/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarwave/actions/workflows/check.yml) |
| <img src="https://raw.githubusercontent.com/lunareda/.github/main/profile/images/lunarlayout.svg" width="40" alt=""> | **[LunarLayout](https://github.com/lunareda/lunarlayout)** | Chip layouts in GDSII, with DRC, LVS and extraction | [![Checks](https://github.com/lunareda/lunarlayout/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/lunareda/lunarlayout/actions/workflows/check.yml) |

LunarWave and LunarLayout are built into LunarSchem, so one download is all you need. Each also works on its own.

## Where to start

- **New here?** [Draw and simulate your first schematic](https://docs.lunareda.org/start/first-schematic/).
- **Want the whole path?** The [mixed-signal tutorial](https://docs.lunareda.org/start/mixed-led-driver/) puts Verilog and
  transistors in one chip, simulates both and checks the layout.
- **Learning from finished designs?** [Seven of them](https://github.com/lunareda/lunarschem-examples), from an op-amp to a
  buck converter, on SKY130.
- **Coming from xschem?** Your `.sch` and `.sym` files open in LunarSchem, and it saves them back.

## What we care about

- **Your work is safe.** The code is Rust with `unsafe` forbidden, and a damaged file gives an error, not a crash.
- **Your files stay yours.** Designs are plain text on your disk. There are no accounts and no analytics.
- **It works with the tools you know.** ngspice, xschem, Magic, KLayout, Netgen, Icarus Verilog, Verilator, GHDL and
  LibreLane.
- **Everything can be scripted.** What you can click, a script or an AI agent can do too. An agent's edits wait for your
  review, and one switch turns AI features off.

## Take part

Report a problem or send a change in the repository of the tool it is about; for LunarSchem, start with
[CONTRIBUTING.md](https://github.com/lunareda/lunarschem/blob/main/CONTRIBUTING.md). The docs are in
[docs.lunareda.org](https://github.com/lunareda/docs.lunareda.org) and the website in
[lunareda.org](https://github.com/lunareda/lunareda.org).

<sub>The tools are free software under GPL-3.0-or-later. The LunarEDA names and logos follow the
[trademark policy](https://github.com/lunareda/.github/blob/main/TRADEMARK.md).</sub>
