# FerroMicro

> **Pure-Rust, memory-safe, web-ready Electronic Design Automation (EDA) for open-source silicon.**

FerroMicro is building a modern, crash-free semiconductor design suite written in 100% pure Rust. Our tools are designed for high performance, modern GPU-accelerated rendering, first-class WebAssembly support, and an AI-native command architecture.

---

## The Suite

| Tool | Focus | Status | Compatibility |
| :--- | :--- | :--- | :--- |
| **[FerroSchem](https://github.com/ferromicro/ferroschem)** | Schematic capture & netlisting | In Active Development (M1 Complete) | Native `.fsch`/`.fsym`, xschem (`.sch`/`.sym`), SPICE, Verilog |
| **[FerroLayout](https://github.com/ferromicro/ferrolayout)** | IC layout editing & verification | In Active Development, built into FerroSchem | GDSII, Magic, LEF/DEF; DRC and LVS with Magic, KLayout and Netgen |
| **FerroSignal** | Waveform viewer | In Active Development, built into FerroSchem | VCD, FST, raw SPICE data |

---

## Core Principles

- 🦀 **Pure Rust (`unsafe_code = "forbid"`):** Never lose your work to a segfault. Zero memory-safety bugs in the core engine.
- 🌐 **Web & Desktop First-Class:** Runs natively on macOS, Linux, and Windows, or straight inside your browser via WebAssembly (`wasm32-unknown-unknown`) and WebGPU.
- 🤖 **AI-Native & Human-Friendly:** Every user action is an engine command (`Session::execute`). What a human can click, an AI agent or headless script can automate with full review-before-apply safety.
- 🤝 **Open Standards:** Built for open PDKs (SkyWater 130nm, GlobalFoundries 180nm, IHP SG13G2) and seamless interoperability with the broader open-source EDA ecosystem.

---

## License & Brand

All core FerroMicro tools are open-source under [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html), supplemented by GNU GPLv3 Section 7 attribution, modified-fork marking, and trademark terms ([`NOTICE`](https://github.com/ferromicro/.github/blob/main/NOTICE)).

The **FerroMicro**, **FerroSchem**, **FerroLayout**, and **FerroSignal** names, `ferromicro.org` domain, logos, and official brand assets are reserved brand marks — see our [Brand & Trademark Policy](https://github.com/ferromicro/.github/blob/main/TRADEMARK.md).
