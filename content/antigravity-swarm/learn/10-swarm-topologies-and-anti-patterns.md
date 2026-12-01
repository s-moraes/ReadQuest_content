# Swarm Topologies & Coordination Anti-Patterns

How you wire `@mention` handoffs on the Shared Message Board determines whether your swarm finishes cleanly in minutes or spins in circles burning tokens.

---

## Common Swarm Topologies

| Topology | Flow Pattern | Best For |
| :--- | :--- | :--- |
| **Fan-Out / Fan-In** | `@coordinator -> @w1, @w2, @w3 -> @coordinator` | Independent module refactors, sharded audits |
| **Producer-Consumer** | `@api -> @ui` (direct peer handoff) | Full-stack features where UI depends on API types |
| **Pipeline + Gate** | `@research -> @impl -> @verifier -> @coordinator` | High-risk bug fixes or architecture migrations |

```text
Producer-Consumer + Gate:
  @coordinator
     ├── @api ──(@ui: types ready)──> @ui
     │                                 │
     └──────────(@verifier: check) <───┘
                     │
               (@coordinator: green)
```

---

## Four Coordination Anti-Patterns to Avoid

1. **`@all` Broadcast Storms:**
   Tagging `@all` wakes every `waiting` worker at once, turning zero-cost sleepers into concurrent token burners. Always tag the exact `@member` responsible.

2. **Coordinator-as-Relay Bottleneck:**
   Forcing `@api` to report to `@coordinator` just so `@coordinator` can copy-paste a file path to `@ui` wastes turns. Let `@api` tag `@ui` directly on the board.

3. **Unbounded Ping-Pong Loops:**
   If `@impl` and `@verifier` disagree on a requirement, they can bounce fixes back and forth indefinitely. Cap review loops (for example, 2–3 rounds) and escalate unresolved conflicts to `@coordinator`.

4. **Over-Swarming Sequential Work:**
   Spawning four workers for a tightly coupled, single-file refactor adds coordination overhead without parallelism. Use a single agent or one `invoke_subagent` instead.
