# Spawning, Sharding (n / tasks) & Forking Context

When you spawn workers with the `swarm` tool's `add` action, you have three powerful levers for shaping how the team starts: **naming**, **sharding** (`n` or `tasks`), and **forking** (`fork`).

---

## 1. Roster Naming Rules

Every worker gets a unique roster name used for `@mentions` on the board. Antigravity enforces strict naming rules:

- Lowercase letters, digits, hyphens (`-`), and underscores (`_`) only.
- Must start with a letter or digit (`a-z`, `0-9`).
- Maximum length of **24 characters** (including any `-<k>` suffix).
- Reserved names are forbidden: `all`, `coordinator`, and `coordinator-*`.

Good names reflect ownership: `@auth-api`, `@schema-mig`, `@verifier`, `@docs`.

---

## 2. Sharding Work with `tasks` and `n`

Instead of calling `add` five separate times for identical work patterns, you can spawn a **sharded group** in a single call:

- **`tasks: [...]` (Per-Worker Slices):** Spawns `<name>-1` through `<name>-<len(tasks)>`. Each worker receives the shared `brief` combined with its specific slice target.
  - *Example:* `name: "lint"`, `tasks: ["packages/auth", "packages/billing", "packages/core"]` spawns `@lint-1`, `@lint-2`, and `@lint-3`.
- **`n: <count>` (Homogeneous Copies):** Spawns `<name>-1` through `<name>-<n>` sharing the exact same role and brief—useful when the user explicitly requests `N` parallel workers for a shared queue or competition.

---

## 3. Fresh Context vs. `fork`

By default, a spawned worker starts with a **blank conversation**. It knows nothing about your earlier back-and-forth with the Coordinator unless it is written in the `brief`.

However, if the Coordinator already spent 15 turns researching a tricky bug or building a complex mental model, re-explaining all of it in a brief wastes time and risks omitting subtle findings. In that case, use **`fork`**:

```json
{
  "action": "add",
  "name": "patcher",
  "fork": "coordinator",
  "workspace": "share",
  "brief": "Apply the fix we designed for RaceConditionX..."
}
```

| Context Mode | What the Worker Sees | Best Used When |
| :--- | :--- | :--- |
| **Fresh (Default)** | Only the public `brief` + workspace files | Independent modules with clean boundaries |
| **`fork: "coordinator"`** | Full conversation history branched from Coordinator | Deeply investigated bugs or complex specs |
| **`fork: "<member>"`** | Full conversation history branched from another worker | Handing off or splitting an active worker's research |
