# Debugging Stalls, Deadlocks & Board Forensics

When a multi-agent run slows down or goes quiet, the **Members**, **Board**, and **Graph / Timeline** views give you everything you need to pinpoint the root cause in seconds.

---

## Diagnostic Decision Tree

```text
Swarm feels stuck
  ├── Any member in "working"?
  │     └── YES -> Inspect its active tool call (long build/test or retry loop?)
  │
  └── ALL members in "waiting" or "stopped"?
        ├── "stopped" -> Post on board naming the member to revive it
        └── "waiting" -> Read last 5 Board posts:
              ├── Missing @mention? -> Tag the next owner
              └── Circular dependency? -> Coordinator breaks tie & assigns order
```

---

## Reading the Four Signals

| Symptom | What It Usually Means | Fix |
| :--- | :--- | :--- |
| Worker `working` for >5 min | Long compilation, E2E suite, or hanging command | Inspect its trajectory in `/swarm board` |
| All workers `waiting`, no progress | Someone said "Done" without `@mention`ing next owner | Tag `@verifier` or `@coordinator` (or let `@monitor` nudge) |
| Worker `stopped` after restart | Session reloaded; worker not yet re-hydrated | Post a board message naming `@worker` to revive it |
| Repeated `@impl <-> @verifier` posts | Ambiguous spec or conflicting acceptance criteria | Coordinator clarifies requirement on the board |

---

## Timeline & Graph Forensics

After a swarm finishes—or if a phase took unexpectedly long—scrubbing the **Timeline / Graph** view reveals:
- **Serial bottlenecks:** Phases where workers waited unnecessarily on one slow track.
- **Brief gaps:** Workers that had to ask clarifying questions because their initial brief omitted file paths or test commands.
- **Verification loops:** How many rounds `@verifier` needed before signing off.
