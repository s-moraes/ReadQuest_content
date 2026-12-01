# From Single Agent to /swarm: Why Swarms Exist

A single AI coding agent is remarkably effective when a task is linear and localized: edit two files, run a unit test, fix a type error, and commit. However, as soon as an engineering task spans multiple independent modules, requires simultaneous research and implementation, or demands adversarial review, a single-agent loop hits a structural wall.

---

## The Single-Agent Bottleneck

In a single conversation, every tool call, file read, compiler warning, and test stack trace accumulates in **one context window**. Three failure modes emerge quickly on broad tasks:

1. **Context Pollution:** Reading 30 files across backend, frontend, and CI configs crowds out early architectural constraints.
2. **Serial Latency:** One agent can only edit, build, and test one track at a time, even when tracks are completely independent.
3. **Self-Confirmation Bias:** The same context that wrote a buggy shortcut is often the worst reviewer of that shortcut.

---

## Enter `/swarm` in Google Antigravity

Typing `/swarm <your task>` in Google Antigravity (across the Desktop App, CLI `agy`, or IDE extensions) shifts your main conversation from a solo coder into a **Coordinator** managing a live, multi-agent team.

```text
Single Agent:
  [Prompt] -> Read A -> Edit A -> Read B -> Edit B -> Test -> Done

/swarm Mode:
  [Prompt] -> Coordinator
                ├── @backend  (isolated worktree)
                ├── @frontend (isolated worktree)
                ├── @docs     (shared workspace)
                └── @verifier (adversarial test & diff audit)
```

---

## Key Capabilities of Antigravity Swarm

| Capability | How It Works | Why It Matters |
| :--- | :--- | :--- |
| **Role Specialization** | Coordinator plans; Workers build; Verifiers challenge | Prevents context rot and self-review bias |
| **Shared Message Board** | Agents post updates and `@mention` peers publicly | Enables peer-to-peer handoffs without parent bottlenecks |
| **Workspace Isolation** | `share` (worktree) or `branch` (clone) per writer | Eliminates file-write collisions during parallel edits |
| **Zero-Cost Waiting** | Idle workers sleep on the board at 0 token cost | Lets large teams stay alive for follow-ups cheaply |
| **Built-in Observability** | Swarm UI pane and CLI `/swarm board` (`Alt+S`) | Full transparency into diffs, timelines, and debates |

---

## When Should You Trigger `/swarm`?

Not every task needs a swarm. Spawning a team has coordination overhead, so reserve `/swarm` for work with **clear parallel tracks or high verification stakes**:

- **Good fit:** Multi-file feature builds, cross-module refactors, parallel bug-fixing across independent packages, or full-stack changes needing dedicated QA verification.
- **Poor fit:** Quick single-file edits, simple Q&A, or tightly coupled sequential debugging where every next step depends on the previous line's output.
