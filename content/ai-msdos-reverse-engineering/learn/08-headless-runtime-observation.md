# Phase 4: Headless Runtime Observation & Memory Tracing

Static analysis alone cannot resolve everything. Dynamic dispatch tables, self-modifying code, hardware timer interrupts (`INT 08h`), and exact player physics formulas often remain ambiguous until you **watch the game execute**.

On Linux, AI agents can run **DOSBox-X headlessly** to capture deterministic runtime evidence.

---

## Why Static Analysis Hits a Wall

Consider a routine that computes `dx = table[state]`. Static disassembly shows `mov bx, [0x4120]; shl bx, 1; call [bx + 0x2200]`. Without knowing what values `[0x4120]` takes during gameplay, the static call graph is incomplete.

Runtime observation solves this by recording **what actually happens in RAM and CPU registers** during controlled scenarios.

---

## Automating DOSBox-X on Linux

DOSBox-X can run inside a virtual framebuffer (`Xvfb`) with a scripted config (`dosbox-x.conf`), eliminating any need for a physical display:

```bash
Xvfb :99 -screen 0 640x480x24 &
DISPLAY=:99 dosbox-x -conf evidence/run_trace.conf \
  -c "mount c ./dos_run" \
  -c "c:" \
  -c "GAME.EXE" \
  -c "exit"
```

### Three High-Value Runtime Artifacts
1. **DOS/BIOS Interrupt Logs:** Logging every `INT 21h` file open/seek/read reveals the exact order and byte offsets of loaded assets.
2. **RAM Snapshots (`MEMDUMPBIN`):** Dumping the 1 MB conventional memory space at specific moments (Title Screen, Level 1 Start, Player Jump) lets Python diff scripts pinpoint exact addresses for health, score, X/Y coordinates, and RNG seeds.
3. **Deterministic Input Replay:** Injecting scripted keystrokes (e.g., `xdotool` or DOSBox-X key scripts) ensures every run is reproducible.

---

## Differential Memory Analysis (The AI Cheat-Engine Pattern)

To locate an unknown variable (such as player X-coordinate or score) without guessing:
1. Agent captures `ram_t0.bin` while standing still.
2. Agent injects `Right Arrow` for 500 ms and captures `ram_t1.bin`.
3. A Python script diffs `ram_t0.bin` and `ram_t1.bin`, filtering for 16-bit integers that increased monotonically.
4. Agent cross-references those exact RAM offsets back to `routines.json` to find the **movement physics function** in static disassembly!

This closed loop—**Runtime Diff $\rightarrow$ RAM Offset $\rightarrow$ Static Cross-Reference**—cuts weeks off subsystem reverse engineering.
