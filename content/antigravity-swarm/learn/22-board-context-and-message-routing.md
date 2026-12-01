# Board Context, Message Persistence & Routing

A common misconception about multi-agent teams is that every worker sees every other worker's raw tool calls. In Antigravity Swarm, **only board messages are shared**—internal reasoning and tool noise stay private to each agent.

---

## Private Context vs. Public Board

| Layer | Visible To | Example |
| :--- | :--- | :--- |
| **Worker Private Context** | Only that worker | `grep` results, file reads, stack traces, intermediate drafts |
| **Shared Message Board** | All swarm members + User | Public briefs, `@mention` handoffs, `@verifier` reports, status updates |

Because internal tool output never leaks onto the Shared Board, `@ui` does not burn context reading the 40 compiler errors `@api` fixed privately before posting `"@ui: API types ready"`.

---

## What Happens When a Worker Wakes Up

When a `waiting` worker is `@mention`ed on the board:

1. Its persisted conversation state is loaded (or revived if `stopped`).
2. New board posts relevant to the team since its last turn are delivered into its context.
3. The worker executes its turn privately, posts a concise summary/handoff back to the board, and returns to `waiting`.

---

## Routing Hygiene

- **Keep board posts concise and actionable:** Summarize *what changed*, *which tests ran*, and *who is next*—never paste 500-line logs onto the board.
- **Explicit `@mention`s drive routing:** A message without `@name` does not wake anyone; always end handoffs with the exact target (`@verifier`, `@ui`, or `@coordinator`).
