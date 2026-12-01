# Why AI Changes MS-DOS Reverse Engineering

Reverse engineering a classic MS-DOS game manually is an exercise in patience. A 1992 action or RPG title often ships as a 200 KB `MZ` executable, a handful of overlay files, and dozens of undocumented `.DAT`, `.PAK`, or `.VOC` archives. Decoding it by hand means weeks of staring at 16-bit x86 disassembly, cross-referencing `INT 21h` calls, and guessing RLE sprite headers in a hex editor.

AI coding agents—especially when paired with a **Linux CLI toolchain** and **Google Antigravity**—shift the human role from manual hex-crunching to **orchestrating verifiable analysis pipelines**.

---

## Manual RE vs. AI-Assisted Autonomous RE

| Dimension | Manual RE | AI-Assisted Autonomous RE |
| :--- | :--- | :--- |
| **Initial Triage** | Hours running `strings`, `file`, hex dumps | Seconds via scripted Python + agent summary |
| **Disassembly** | Linear reading in IDA/Ghidra GUI | Headless `analyzeHeadless` / `r2` + AI synthesis |
| **Asset Formats** | Trial-and-error Python scripts | Agent writes, runs, and visualizes decoders |
| **Runtime Tracing** | Manual breakpoints in DOSBox debugger | Scripted DOSBox-X dumps correlated to code |
| **Documentation** | Ad-hoc notes in a text file | Traceable Finding Records + verified specs |

---

## What AI Excels At vs. Where It Fails

AI models are pattern-recognition engines, not deterministic CPUs. Understanding that boundary is the difference between a rigorous technical specification and plausible-sounding fiction.

### High-Leverage AI Strengths
- **Boilerplate & Glue Scripting:** Writing Python parsers for `MZ` headers, `struct.unpack` decoders, and Ghidra/Radare2 automation scripts in seconds.
- **Idiomatic x86 Recognition:** Identifying standard compiler prologues (Borland Turbo C, Watcom C, Microsoft C), `rep movsb` memory copies, and `INT 10h` Mode 13h (`0xA000:0000`) video loops.
- **Hypothesis Generation:** Proposing what a 40-instruction math routine does (e.g., fixed-point sine lookup or CRC-16) and immediately writing a unit test to verify it against captured runtime values.

### Chronic AI Weaknesses
- **Raw Hex Hallucination:** Asking an LLM to "read this 64 KB hex dump" produces fabricated offsets and invented opcodes.
- **Segment:Offset Arithmetic:** Confusing `DS:DX` with flat 32-bit pointers, or miscalculating physical addresses (`(seg << 4) + off`).
- **Overclaiming:** Labeling an unexecuted dead-code branch as "confirmed physics logic" without runtime or cross-reference proof.

---

## The Core Principle: Tools Compute, AI Reasons

```text
  [Raw DOS Binary & Assets]
             │
             ▼
  [Deterministic Linux Tools] ──► (Python, Ghidra, r2, DOSBox-X)
             │                     Exact bytes, xrefs, RAM dumps
             ▼
  [Google Antigravity Agents] ──► Reason, hypothesize, cross-check
             │
             ▼
  [Verified Technical Spec]   ──► Every claim linked to an offset
```

Never let the LLM do math, parse binary headers mentally, or guess memory layouts. Have the agent **write deterministic Linux scripts** to extract exact facts, then reason over those facts.
