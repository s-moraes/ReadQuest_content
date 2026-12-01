# Human-in-the-Loop Steering & Live Interventions

`/swarm` is autonomous by design, but you are never locked out while it runs. Knowing *when* and *how* to steer an active swarm saves wasted turns without breaking parallel momentum.

---

## Three Ways to Steer a Live Swarm

| Intervention | How to Trigger | Best Used When |
| :--- | :--- | :--- |
| **Course-Correct via Coordinator** | Reply in the main chat canvas | Scope changes, priority shifts, or landing rules change |
| **Direct Trajectory Steering** | Select a worker in `/swarm board` (`Alt+S`) | One worker is stuck on a specific error or wrong assumption |
| **Board `@mention` Nudge** | Post a message tagging `@worker` | A worker finished without tagging the next owner |

---

## When to Intervene vs. Wait

Not every friction point needs human intervention. Let the swarm's built-in loops work first:

- **Let it run** when `@verifier` is sending concrete test failures back to `@api`—that adversarial loop is doing its job.
- **Let `@monitor` handle** brief silences if a worker is just finishing a build.
- **Intervene immediately** if:
  1. Two workers are editing overlapping files due to an ambiguous brief.
  2. A worker is repeating the same failing command 3+ times.
  3. You realize a requirement changed mid-flight and continuing would waste worktree effort.

---

## Steering Without Wiping Context

If a worker is drifting, avoid `kill` + `add` unless its workspace is irreparably broken. Instead, have the Coordinator (or yourself on the board) post a focused correction tagging `@worker`—the worker wakes from `waiting` with all of its prior file reads and context intact.
