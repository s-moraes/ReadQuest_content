# The Coordinator, Workers, Verifiers & @monitor

An Antigravity Swarm is not a chaotic free-for-all of identical bots. Every member has an explicit roster name, a clear scope, and a distinct responsibility within the team.

---

## 1. The Coordinator

When you invoke `/swarm`, your main chat session becomes the **Coordinator**. Its job is orchestration, not solo implementation:

- **Decomposes the Goal:** Analyzes the repository and splits the request into non-overlapping work slices.
- **Spawns & Briefs Workers:** Uses the `swarm` tool (`add` action) to launch named workers with crisp ownership boundaries and a definition of "done."
- **Assigns Workspaces:** Decides which workers share the root workspace (`inherit`) and which need isolated working copies (`share` or `branch`).
- **Lands & Cleans Up:** Reviews verified changes, merges or applies worktree outputs, and terminates finished workers with `kill`.

---

## 2. Workers

**Workers** are specialized agents spawned under lowercase roster names (for example, `@api`, `@ui`, `@parser`, or sharded groups like `@fix-1` through `@fix-4`).

By default, a newly added worker starts with a **fresh conversation** and sees nothing from the Coordinator's prior chat. It relies entirely on:
- Its public **brief** posted on the Swarm Board.
- The codebase inside its assigned workspace.
- Messages sent to it via `@mention` on the board.

Workers can also spawn **helper workers** of their own if a sub-task grows unexpectedly, though a worker may only `kill` or change models for the helpers it created itself.

---

## 3. Verifiers

A **Verifier** (often named `@verifier` or `@qa`) is a dedicated adversarial or validation agent. Instead of trusting a worker's claim that "tests pass," the Verifier:

- Runs the actual build and test suites in the target workspace.
- Inspects diffs against the original requirements and edge cases.
- Posts concrete failure reports directly to the responsible `@worker` on the board, creating a tight fix-and-recheck loop before the Coordinator reports back to you.

---

## 4. `@monitor`: The Silent Safety Net

Long-running multi-agent sessions can occasionally stall—two workers might wait on each other, or a worker might finish without tagging the Coordinator.

`@monitor` is a specialized background watcher that:
- Stays completely silent while agents are actively making progress.
- Wakes up on a timer only to check if the **entire swarm** has stalled.
- Pings the single member who can unstick the workflow (for example, nudging `@coordinator` or `@verifier`), preventing silent deadlocks without spamming the board.

---

## Role Summary

| Role | Primary Focus | Typical Workspace |
| :--- | :--- | :--- |
| **Coordinator** | Planning, briefing, merging, user reporting | `inherit` (main workspace) |
| **Worker (Author)** | Implementing assigned files or modules | `share` (worktree) or `branch` |
| **Worker (Reader)** | Auditing, researching, or documenting | `inherit` |
| **Verifier** | Running tests, challenging diffs, gating quality | `inherit` or target worktree |
| **`@monitor`** | Detecting whole-swarm stalls on a timer | `inherit` |
