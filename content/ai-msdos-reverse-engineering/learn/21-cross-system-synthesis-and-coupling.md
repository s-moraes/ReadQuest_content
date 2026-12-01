# Cross-System Synthesis: Linking Code, Assets & State

Individual specialists excel at isolated subsystems: `@static-analyst` maps functions, `@asset-analyst` decodes sprites, and `@runtime-observer` diffs RAM. However, a game only makes sense when those pieces are **coupled together**.

**Cross-System Synthesis** is the autonomous phase that connects independent subsystem findings into a unified architectural model.

---

## Three Types of Cross-System Coupling

| Coupling Type | Example in an MS-DOS Game | How Agents Prove It |
| :--- | :--- | :--- |
| **Shared State** | Physics writes `DS:[0x4108]`; Renderer reads `DS:[0x4108]` | Match RAM address across both `routines.json` clusters |
| **Timing / IRQ** | `INT 08h` increments `tick_count`; AI runs every 4th tick | Correlate ISR write offset with main-loop `cmp` |
| **Asset-to-Code** | `LEVEL1.DAT` byte `0x05` spawns Enemy Type 5 at `1000:34A0` | Link `INT 21h/3Fh` buffer offset to switch table |

---

## Resolving Cross-Subsystem Contradictions

Cross-system synthesis frequently exposes subtle bugs in earlier hypotheses:

```text
Static Analyst says:  "Enemy struct is 16 bytes (SI += 16)"
Asset Analyst says:   "LEVEL1.DAT enemy records are 12 bytes"
                              │
                              ▼
Cross-System Agent investigates loader @ 1000:2100:
  -> Reads 12 bytes from disk, then zero-initializes 4 bytes
     for runtime velocity (vx, vy) in RAM!
```

Both specialists were right about their own slice; only cross-system synthesis explains the 12-byte disk vs. 16-byte RAM transformation.

---

## Mapping the Top-Level Game State Machine

By tracing where `INT 09h` (keyboard) and `0xA000:0000` (VRAM) dispatchers branch, the synthesis agent reconstructs the global state machine (`TITLE_SCREEN` $\rightarrow$ `DEMO_LOOP` $\rightarrow$ `IN_GAME` $\rightarrow$ `PAUSED` $\rightarrow$ `GAME_OVER`) and documents every shared global variable that triggers transitions.
