# Zero-Cost Waiting & How @monitor Unsticks Deadlocks

One of the most common worries about multi-agent teams is runaway token burn: *"If I have 8 agents alive, aren't they all burning context and money while idle?"*

---

## How `waiting` Works

In Antigravity Swarm, idle workers do **not** run background polling loops. When a worker finishes its turn, it enters the **`waiting`** state:

- Its conversation state is persisted on the board.
- **Token consumption drops to zero** while it sleeps.
- It only wakes up when another member explicitly `@mention`s it (or the Coordinator changes its model).

This means keeping a `@verifier` or `@api` worker alive in `waiting` for follow-up rounds costs nothing until it is actually needed.

---

## Why Swarms Still Stall (and How `@monitor` Fixes It)

Even with event-driven `@mentions`, distributed teams can hit **silent stalls**:
- Worker A finishes its work and writes *"Done!"* without tagging `@verifier` or `@coordinator`.
- Worker B hits a blocker and waits for Worker A, who is already asleep.
- Every member is now `waiting`, yet the overall task is incomplete.

Enter **`@monitor`**:
- `@monitor` runs on a periodic timer and checks whether the **entire swarm** has gone silent before completion.
- While anyone is `working` or making progress, `@monitor` stays completely quiet—zero noise on the board.
- Only when the whole swarm is stalled does `@monitor` post a targeted `@mention` to the **single member** who can unstick it (typically `@coordinator` or the blocking worker), reviving the workflow automatically.
