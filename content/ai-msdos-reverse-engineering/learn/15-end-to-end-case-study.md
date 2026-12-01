# End-to-End Playbook: Autonomous DOS Game Spec

Let's tie every phase, Linux tool, and Antigravity primitive together into a concrete **end-to-end autonomous workflow** for reverse engineering a classic 16-bit MS-DOS action game (`GAME.EXE` + `DATA.PAK`).

---

## Phase-by-Phase Execution Blueprint

```text
[Phase 0: Setup]     Create workspace, hash original/, set AGENTS.md
       │
       ▼
[Phase 1: Triage]    Python MZ parser -> detect PKLITE -> unpack OEP
       │
       ▼
[Phase 2: Static]    Ghidra headless -> routines.json + call graph
       │
       ├─────────────────────────┐
       ▼                         ▼
[Phase 3: Assets]        [Phase 4: Runtime]
Decode DATA.PAK,         Xvfb + DOSBox-X traces,
VGA palette & sprites    RAM diffs for X/Y/HP
       │                         │
       └────────────┬────────────┘
                    ▼
[Phase 5: Verify]    @verifier + @auditor challenge all records
                    │
                    ▼
[Phase 6: Consolidate]  Generate registry/TECHNICAL_SPEC.md
```

---

## Step-by-Step Antigravity Orchestration

### 1. Launch the Campaign (`/goal` + `/swarm`)
Give the Coordinator a crisp, bounded goal:
- **Owned Input:** `original/GAME.EXE`, `original/DATA.PAK`.
- **Target Output:** `registry/TECHNICAL_SPEC.md` with 100% traced Finding Records.
- **Hard Constraint:** No guessing; every subsystem must pass `@verifier`.

### 2. Parallel Discovery (Phases 2–4)
Once `@triage` unpacks `GAME.EXE` into `extracted/GAME_unpacked.exe` and exports `evidence/routines.json`, the Coordinator spawns three parallel workers:
- **`@static-analyst`:** Maps the main game loop (`INT 08h` timer, input polling, physics, collision).
- **`@asset-analyst`:** Parses `DATA.PAK` table of contents, extracts 256-color palette, and renders sprite sheets to `extracted/sprites/*.png`.
- **`@runtime-observer`:** Boots `GAME.EXE` in headless DOSBox-X, logs `INT 21h` reads, and captures RAM diffs during Jump, Shoot, and Damage actions.

### 3. Cross-System Synthesis & Challenge Audit
The Coordinator runs a cross-system pass linking **Static + Assets + Runtime** (e.g., proving that sprite index `0x04` in `DATA.PAK` is drawn by `1000:18C0` whenever RAM `[0x4108] == 2`).

Then `@auditor` challenges any weak `PROVEN` claims, downgrading unsupported guesses to `HYPOTHESIS` or `UNRESOLVED`.

### 4. Final Deliverable
The Knowledge Integrator compiles `registry/TECHNICAL_SPEC.md` containing:
- Binary topology & memory map.
- Exact asset schemas & verified decoder scripts in `tools/`.
- Subsystem state machines, physics formulas, and interrupt behavior.
- Completeness report listing `PROVEN` vs. `UNRESOLVED` coverage.
