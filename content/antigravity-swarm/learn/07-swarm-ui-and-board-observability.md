# The Swarm UI, /swarm board & Overview Pane

Running multiple agents in parallel is only useful if you can see what they are doing, spot bottlenecks, and steer them without losing your bearings. Antigravity provides dedicated observability surfaces in both the **Desktop App** and the **CLI (`agy`)**.

---

## 1. The Swarm UI (Desktop App & Side Pane)

Inside Antigravity, the Swarm UI side pane gives you a live dashboard of the active team:

- **Overview:** Displays the swarm's high-level goal (set via `action: "title"`), grouped work streams, and visual progress/screenshot timelines maintained by the Coordinator.
- **Board:** The real-time feed of briefs, `@mention` handoffs, verification reports, and status updates.
- **Members:** Live roster showing each worker's name, pinned model, workspace mode, and state (`working`, `waiting`, `stopped`, `killed`).
- **Graph / Timeline:** Visualizes who spawned whom, active execution spans, and message dependencies.

---

## 2. `/swarm board` in the Antigravity CLI

When working in the terminal with `agy`, you do not need a GUI window to inspect the swarm:

- Run **`/swarm board`** or press **`Alt+S`** in the CLI TUI to open the full-screen interactive Swarm Board.
- From the board, you can:
  - Read real-time debates between workers and `@verifier`.
  - Inspect active tool calls and file edits per worker.
  - Jump directly into an individual agent's trajectory to inspect its reasoning or steer it.
  - Scrub through the timeline graph to see when each phase completed.

---

## 3. Keeping the Overview Useful

In an active `/swarm` session, the Coordinator maintains the Swarm UI Overview (via the `swarm_pane` conventions) so you get a clean executive summary rather than having to read 200 raw board messages:

```text
Swarm Title: "Migrate Auth Service to OAuth2"
  [Group 1: Core Token Engine]   @token-worker  (Done)
  [Group 2: API Middleware]      @api-worker    (Working)
  [Group 3: Integration Suite]   @verifier      (Waiting)
```

If a worker appears stuck, checking **Members** + **Board** immediately tells you whether it is `working` on a long test run or `waiting` because someone forgot to `@mention` it.
