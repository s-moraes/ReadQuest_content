# Swarm Board Coordination & Workspace Isolation for RE

When running an autonomous MS-DOS reverse engineering team in Antigravity `/swarm` mode, multiple agents work concurrently—some reading immutable binaries, others writing Python decoders, and others running `dosbox-x`. Without clear **workspace isolation** and **board protocols**, workers overwrite each other's scripts and corrupt shared evidence.

---

## Choosing the Right Workspace Mode per Role

| Swarm Worker | Role Type | Workspace Mode | Why |
| :--- | :--- | :--- | :--- |
| **`@static-analyst`** | Reader + JSON exporter | `inherit` (or `share`) | Reads `original/`, writes only to its own `evidence/static/` |
| **`@asset-analyst`** | Tool author (`tools/*.py`) | `share` (worktree) | Edits Python decoders concurrently without colliding |
| **`@runtime-observer`** | Emulator runner | `share` (worktree) | Isolated `./dos_run/` prevents lock/save-state races |
| **`@verifier`** | Read-only auditor | `inherit` | Inspects primary bytes & worker outputs without mutating |

---

## Event-Driven `@mention` Handoffs

Workers in `/swarm` sleep at **zero token cost** (`waiting` state) until tagged on the shared board. A clean RE handoff chain looks like:

```text
@triage   -> "@static-analyst unpacked GAME.EXE at extracted/GAME_unpacked.exe"
@static   -> "@asset-analyst @runtime-observer routines.json ready;
              SPRITES.DAT opened at 1000:1A20 (INT 21h/3Dh)"
@asset    -> "@verifier decoded 48 sprites via tools/decode_sprites.py"
@verifier -> "@coordinator FR-ASSET-001..012 CONFIRMED"
```

### Rules for High-Signal Board Messages
- **Cite exact paths and offsets**—never post vague *"I found the sprite loader"* updates.
- **State ownership in the brief:** Each worker owns a distinct output folder (`evidence/static/`, `evidence/assets/`, `evidence/runtime/`) so parallel writes never conflict.
- **Keep `original/` untouched:** No worker ever writes inside `original/`.
