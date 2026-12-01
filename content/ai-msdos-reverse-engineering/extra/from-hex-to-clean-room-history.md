# From Manual Hex Editors to Autonomous Clean-Room Specs

Reverse engineering MS-DOS software has undergone three major eras over the past 35 years—evolving from solitary manual debugging to auditable, multi-agent AI pipelines.

---

## Era 1: The 1990s (SoftICE, Debug.com & Hex Editors)

In the 1990s, reversing a DOS game meant running **DEBUG.COM** or **SoftICE** on bare-metal MS-DOS:
- Setting hardware breakpoints on `INT 21h` or `0xA000:0000`.
- Scribbling segment maps on graph paper.
- Zero automated decompilation; every subroutine was traced by hand.

---

## Era 2: The 2000s–2010s (IDA Pro, Ghidra & DOSBox Debugger)

Interactive disassemblers (**IDA Pro**, and later open-source **Ghidra**) introduced graph views, FLIRT signatures for Turbo C / Watcom libraries, and pseudo-C decompilation. Combined with **DOSBox**, communities could document classic engines—but a single game still took months or years of volunteer effort.

---

## Era 3: Autonomous AI + Linux Toolchains

Today, combining **headless Linux RE tools** with **Google Antigravity** changes the bottleneck from typing scripts to **verifying evidence**:

| Era | Primary Bottleneck | Output Format |
| :--- | :--- | :--- |
| **1990s Manual** | Human reading raw hex/asm | Informal text notes |
| **2010s Interactive** | Manual xref & struct labeling | `.idb` / `.gzf` database |
| **Autonomous AI** | Verification & clean-room rigor | Traceable `PROVEN` spec |

The goal is no longer just "figuring out how it works"—it is producing an **independently verified, clean-room technical specification** where every single formula and file format is backed by reproducible Linux scripts.
