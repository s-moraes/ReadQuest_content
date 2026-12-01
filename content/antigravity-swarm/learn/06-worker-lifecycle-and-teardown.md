# Worker States, Model Switching & Clean Teardown

A well-run swarm is economical with tokens, resilient to model quota limits, and leaves the repository clean when the job is done. Understanding the worker lifecycle is key to all three.

---

## The Four Worker States

Running `swarm` with `action: "status"` reports every member's name, pinned model, and current state:

| State | Meaning | Token Cost | How It Transitions |
| :--- | :--- | :--- | :--- |
| **`working`** | Actively executing a turn | Active | Finishes turn -> `waiting` |
| **`waiting`** | Asleep on the board | **Zero** | `@mention` wakes it -> `working` |
| **`stopped`** | Not loaded (e.g., after restart) | **Zero** | A board post naming it revives it |
| **`killed`** | Permanently terminated | **Zero** | Cannot be revived |

Because `waiting` costs nothing, **do not kill a worker just to "pause" it**. Keep it in `waiting` until you are 100% sure no follow-up fixes or verification rounds will be needed.

---

## Switching Models Mid-Flight (`action: "model"`)

Each worker is pinned to a model when spawned (defaulting to the Coordinator's model, or a specific model from `action: "models"`).

If a `waiting` worker (or the Coordinator itself) hits a quota limit, capacity bottleneck, or needs a stronger/faster model:

1. Use `swarm` with `action: "model"`, specifying `name` and `model` (and explain why).
2. The worker **keeps its entire conversation history**, is notified of the switch, and resumes any unfinished work on the new model.
3. **Never `kill` and `add` as a substitute for `model`**—doing so wipes the worker's context and creates a brand-new conversation.

---

## Clean Teardown (`action: "kill"`)

When a worker's task is verified and landed:

1. **Land the work first:** Merge or apply any changes from `share` or `branch` workspaces into the main working copy. (Push to a remote only if the user explicitly asked.)
2. **Kill the worker:** Call `swarm` with `action: "kill"`.
   - Termination is **permanent**: a killed worker cannot be revived.
   - Its `share` or `branch` workspace is **deleted** automatically.
   - Killing a worker does **not** automatically kill helper workers it spawned.

Permissions note: A worker may only `kill` or switch models for helpers it added itself, whereas the **Coordinator** can manage any member and set the swarm `title`.
