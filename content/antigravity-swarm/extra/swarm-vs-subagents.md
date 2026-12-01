# Choosing Between /swarm, Subagents & Workflows

Google Antigravity offers three distinct multi-agent mechanisms: **`invoke_subagent`**, **`run_workflow`**, and **`/swarm`**. Picking the right one keeps token costs low and execution fast.

---

## Decision Matrix

| Primitive | Best For | Communication Model | User Visibility |
| :--- | :--- | :--- | :--- |
| **`invoke_subagent`** | Single delegated task (e.g., codebase survey or focused fix) | Point-to-point (`send_message`) | Background subagent list |
| **`run_workflow`** | Programmatic fan-out/fan-in over 10+ files or staged Python pipelines | Code-orchestrated (`parallel`, `pipeline`) | Workflow execution output |
| **`/swarm`** | Dynamic, collaborative multi-track tasks needing peer handoffs & QA | Public Shared Board + `@mentions` | Swarm UI / `/swarm board` |

---

## When to Pick Each

### 1. Use `invoke_subagent` when:
- You need one or two isolated helpers (for example, `research` to scan 30 files and return a summary).
- The subtasks do not need to talk directly to each other.

### 2. Use `run_workflow` when:
- Orchestration itself is deterministic code—like running the exact same audit prompt across 50 modules and aggregating JSON results.
- You want a repeatable Python script (`parallel`, `pipeline`, `phase`) rather than free-form agent negotiation.

### 3. Use `/swarm` when:
- Agents need **peer-to-peer coordination** on a shared board (`@api` notifying `@ui`, `@verifier` challenging `@api`).
- You want live observability via the **Swarm Board** (`Alt+S` in CLI or the Swarm UI pane).
- The task is broad, open-ended, and benefits from parallel isolated worktrees (`share`) plus an adversarial `@verifier` and `@monitor`.
