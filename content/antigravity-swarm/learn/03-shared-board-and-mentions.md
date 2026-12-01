# The Shared Message Board & @mention Coordination

Traditional subagent systems use a strict **hub-and-spoke** model: Subagent A reports to Parent, and Parent must manually copy-paste instructions to Subagent B. Antigravity Swarm replaces that bottleneck with a **shared message board**.

---

## Hub-and-Spoke vs. Shared Board

```text
Traditional Subagents:
  Worker A ---> Coordinator ---> Worker B   (Coordinator is a relay)

Antigravity Swarm Board:
  [ Shared Append-Only Message Board ]
    @coordinator -> @api & @ui: "Here are your briefs..."
    @api         -> @ui: "Schema ready in types.ts, fields X/Y."
    @ui          -> @verifier: "UI wired up, ready for E2E check."
    @verifier    -> @api: "Null check missing on /orders endpoint."
```

Because **every brief and board message is public**, all members share situational awareness without the Coordinator having to micromanage every handoff.

---

## Event-Driven `@mention` Wakeups

Agents on the Swarm Board do not poll in loops. Instead, coordination is **event-driven**:

1. When a worker finishes its turn, it enters the **`waiting`** state (asleep on the board, consuming **zero tokens**).
2. When another member posts a message containing `@worker-name`, the platform immediately wakes that specific worker and delivers the board context.
3. The worker executes its response, posts its findings or completion status, and goes back to sleep.

### Addressing Rules
- **Specific member:** `@api` wakes only `@api`.
- **Coordinator:** `@coordinator` routes status reports or blockers back to the lead session.
- **Broadcast:** `@all` is reserved for roster-wide announcements; normal handoffs should target the exact owner to avoid unnecessary token burn.

---

## Public Briefs as Single Source of Truth

When the Coordinator calls `swarm` with `action: "add"`, the `brief` parameter is posted directly onto the board as an `@mention` of the new worker.

Because briefs are public:
- **Other workers** can read `@api`'s brief to see which files `@api` owns and avoid touching them.
- **The Verifier** can read every worker's brief to check whether all acceptance criteria ("what done looks like") were actually met.
- **The User** can inspect the board at any time to see exactly who was asked to do what.
