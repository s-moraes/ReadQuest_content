# Long-Running Autonomous Loops & /goal Execution

Reverse engineering a full MS-DOS game—from binary triage through every subsystem, asset format, and cross-system interaction—cannot finish in a single 30-second turn. It requires **multi-phase, long-running autonomous execution**.

Google Antigravity supports this via `/goal` mode, `schedule` timers, and resumable state checkpoints.

---

## How `/goal` Changes Agent Behavior

When you launch a campaign with `/goal`, the agent commits to an explicit end-state (e.g., *"Produce a verified technical specification covering all executables, assets, and core gameplay loops in `registry/spec.md`"*). Instead of stopping after Phase 1, the agent:
1. Executes Phase 1 (Source Inventory) and validates outputs.
2. Advances automatically to Phase 2 (Static Analysis), Phase 3 (Assets), and Phase 4 (Runtime).
3. Uses a **state ledger** (`registry/progress.json`) so if context compacts or a session restarts, it resumes from the last completed milestone.

---

## Using `schedule` & `@monitor` to Prevent Stalls

Autonomous runs—especially those invoking `dosbox-x` or `analyzeHeadless`—can stall if a subprocess hangs or a `/swarm` worker waits on an ambiguous `@mention`:
- **Command Timeouts:** Always wrap `dosbox-x` in explicit timeouts (`NotificationTimeoutSeconds` or `timeout 30s`) so a frozen DOS game never blocks the pipeline indefinitely.
- **Swarm `@monitor`:** In `/swarm` mode, a lightweight monitor wakes on a timer, checks if all workers are idle with unfinished goals, and nudges the Coordinator or stuck worker.

---

## Checkpointing Against Context Compaction

Long campaigns will trigger context compaction. To ensure **zero knowledge loss** across an overnight run:

```text
  [Phase N Completes]
         │
         ├──► Write deterministic artifacts to evidence/
         ├──► Append verified records to registry/
         ├──► Update registry/phase_status.json
         └──► Summarize only file paths + counts in chat
```

Because the **filesystem is the true memory**, an agent waking up after compaction simply reads `registry/phase_status.json` and continues seamlessly.
