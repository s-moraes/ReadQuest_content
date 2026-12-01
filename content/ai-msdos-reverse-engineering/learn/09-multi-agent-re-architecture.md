# Multi-Agent RE: Subagents, Workflows & /swarm

Reverse engineering an entire MS-DOS game in a **single Antigravity conversation** quickly hits context-window saturation. Reading 20 disassembly snippets, 10 asset tables, and 5 DOSBox-X logs in one thread causes early architectural facts to be forgotten.

Google Antigravity offers three orchestration primitives to scale RE across specialized agents:

| Primitive | Best For | Execution Style |
| :--- | :--- | :--- |
| **`invoke_subagent`** | Delegating one focused task (e.g., unpack `GAME.EXE`) | Parent waits or continues; isolated context |
| **`run_workflow`** | Staged Python pipelines & parallel fan-out over 50+ routines | Code-driven DAG (`parallel`, `pipeline`, `phase`) |
| **`/swarm`** | Full autonomous RE team collaborating on a shared board | Coordinator + specialists + adversarial `@verifier` |

---

## Designing the Autonomous RE Swarm

A proven `/swarm` topology for MS-DOS reverse engineering separates **discovery** from **verification**:

```text
                  [Coordinator]
                        │
     ┌──────────────────┼──────────────────┐
     ▼                  ▼                  ▼
@static-analyst   @asset-analyst   @runtime-observer
(Ghidra / r2)     (Python / PNG)   (DOSBox-X / RAM)
     │                  │                  │
     └──────────────────┼──────────────────┘
                        ▼
               @verifier & @auditor
       (Independent re-derivation & challenge)
```

### Role Responsibilities
- **`@static-analyst`:** Runs headless Ghidra/Rizin, partitions code/data, and maps subsystem call graphs.
- **`@asset-analyst`:** Decodes sprites, palettes, tilemaps, and audio; correlates formats to `INT 21h` read calls.
- **`@runtime-observer`:** Executes controlled DOSBox-X runs, diffs RAM snapshots, and resolves dynamic jumps.
- **`@verifier`:** Never trusts another worker's summary blindly—re-runs scripts against primary bytes to confirm claims.

---

## Fanning Out with `run_workflow`

When `routines.json` lists **300 functions** across 5 subsystems, a Python workflow script using `run_workflow` can fan out `analyze_routine` subagents in parallel batches, collect structured JSON findings, and pass them to a consolidation phase—all without cluttering the Coordinator's context.
