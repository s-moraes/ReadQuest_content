# Recursive Delegation: Helper Workers & Hierarchy

A swarm is not strictly limited to a flat two-level tree of one Coordinator and its direct workers. When a worker discovers that its assigned slice is larger or more complex than expected, it can recruit **helper workers** of its own.

---

## How Workers Spawn Helpers

Workers have access to `status`, `models`, and `add` actions on the `swarm` tool. When a worker calls `add` to spawn a helper:

1. **Public Attribution:** The helper's brief is posted on the Shared Message Board as authored by the spawning worker.
2. **Workspace Scoping:** The helper operates in the spawning worker's workspace (or a `share` / `branch` derived from it).
3. **Reporting Line:** The helper reports back to the spawning worker by `@mention`ing its name, keeping the Coordinator's focus uncluttered.

```text
@coordinator
  ├── @backend (owns services/)
  │     ├── @backend-db   (helper: schema & migrations)
  │     └── @backend-test (helper: integration fixtures)
  └── @frontend (owns web/)
```

---

## Permission & Ownership Boundaries

Antigravity enforces clear authority rules so workers cannot accidentally disrupt sibling tracks:

| Action | Worker | Coordinator |
| :--- | :--- | :--- |
| **`status` / `models`** | Allowed | Allowed |
| **`add` (spawn helper)** | Allowed | Allowed |
| **`model` (switch model)** | Self or own helpers only | Any member (or self) |
| **`kill` (terminate)** | Own helpers only | Any worker |
| **`title` (rename swarm)** | Not allowed | Coordinator only |

---

## Cascading Lifecycle Rules

One subtle and critical rule of swarm hierarchy: **killing a worker does not automatically kill its helpers.**

- If `@backend` spawns `@backend-db` and the Coordinator kills `@backend`, `@backend-db` remains alive on the board.
- Either `@backend` should `kill` its helpers after landing their work, or the Coordinator must explicitly clean up any remaining helper workers before finishing the swarm.
