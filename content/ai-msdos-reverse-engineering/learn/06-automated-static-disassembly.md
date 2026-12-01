# Phase 2: Automated Static Disassembly & Call Graphs

Once the binary is unpacked and its `MZ` segments are mapped, Phase 2 automates **static disassembly, code/data partitioning, and call-graph construction** without manual GUI clicking.

---

## 1. Segment-Aware Headless Disassembly

In 16-bit x86, a disassembler needs the **relocation table** applied so far calls and segment references resolve to consistent logical segments. Both Ghidra and Rizin handle `MZ` relocations automatically when configured for 16-bit Real Mode.

### Exporting a Machine-Readable Routine Catalog
Instead of dumping 150,000 lines of raw assembly into the AI's context window, the agent runs a post-script that exports a compact `evidence/routines.json`:

```json
{
  "address": "1000:04A2",
  "size_bytes": 84,
  "callers": ["1000:0110"],
  "callees": ["1000:08F0"],
  "interrupts": ["INT 21h/3Fh"],
  "string_refs": ["LEVEL%02d.DAT"]
}
```

This **index-first pattern** lets the AI agent scan 800 routines in 10 KB of JSON, identify high-value targets (e.g., routines calling `INT 21h` or `INT 10h`), and only request full disassembly for one function at a time.

---

## 2. Partitioning Code vs. Data

MS-DOS binaries frequently embed lookup tables (sine tables, jump tables, font bitmaps) directly inside code segments (`CS`). Automated recursive-descent disassemblers (`rizin` `aaa` or Ghidra) can misclassify data as invalid opcodes—or miss functions reached only via **computed jump tables**:

```asm
; Common 16-bit C switch/jump table pattern
shl  bx, 1
jmp  word ptr cs:[bx + 0x12A0]
```

### How AI Agents Resolve Jump Tables
1. The static script flags `jmp [bx + imm]` or `call [si]` patterns.
2. The AI inspects the surrounding 15 instructions to find the upper bound (`cmp ax, 0x07; ja default`).
3. A Python helper reads the 8 `uint16` offsets at `CS:0x12A0` and feeds those entry points back into Ghidra/Rizin to discover previously hidden routines.

---

## 3. Reachability & Subsystem Clustering

By traversing the exported call graph from the entry point (`CS:IP`) and interrupt handlers (`INT 08h`, `INT 09h`), the agent clusters routines into functional islands:
- **File I/O & Archive Loader:** Clusters around `INT 21h` (`3Dh`, `3Fh`, `42h`).
- **Renderer / Blitter:** Clusters writing to segment `0xA000` or `OUT 3C8h`.
- **Audio Engine:** Clusters writing to ports `0x388` (AdLib) or `0x220` (Sound Blaster).
- **Unreached / Dead Code:** Functions with 0 callers (often leftover debug menus or unused library routines).
