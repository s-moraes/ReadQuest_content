# Workspace Modes: inherit, share & branch

Running four coding agents in parallel sounds great—until two of them edit the same file, run `git status`, or trigger a build in the same directory at the exact same moment. Antigravity Swarm solves this with three explicit **workspace modes** selected when spawning a worker.

---

## Comparing the Three Workspace Modes

| Mode | Underlying Mechanism | Best For | Cleanup Behavior |
| :--- | :--- | :--- | :--- |
| **`inherit`** (default) | Shares the Coordinator's working directory | Read-only researchers, verifiers, docs | No extra workspace to delete |
| **`share`** | Isolated working copy sharing `.git` storage (worktree-like) | Parallel code authors editing files simultaneously | Deleted permanently on `kill` |
| **`branch`** | Full isolated clone of the repository | Risky experiments, destructive builds, independent repos | Deleted permanently on `kill` |

---

## 1. `inherit`: Shared Workspace

With `workspace: "inherit"`, the worker operates directly inside your active project directory.

- **Use it for:** Codebase explorers, reviewers, `@monitor`, or a single writer when no other agent is modifying files.
- **Avoid it for:** Multiple concurrent writers. Two `inherit` writers running builds or editing overlapping files will race and corrupt each other's working tree.

---

## 2. `share`: Parallel Authors Without Storage Bloat

With `workspace: "share"`, each worker gets its own isolated working copy backed by the parent's shared repository directory (similar to a `git worktree` or `hg share`).

```text
Main Repo (.git)
  ├── Coordinator (inherit) -> main working tree
  ├── @api        (share)   -> isolated working copy A
  └── @ui         (share)   -> isolated working copy B
```

- **Why `share` is the sweet spot for authors:** It gives `@api` and `@ui` completely independent file trees and build caches without duplicating gigabytes of `.git` history or `node_modules`/repo objects.
- **Landing work:** Before calling `kill` on a `share` worker, the Coordinator must inspect, merge, or cherry-pick the worker's changes into the main workspace.

---

## 3. `branch`: Full Isolation

With `workspace: "branch"`, Antigravity creates a completely separate clone for the worker.

- **Use it for:** Experimental refactors, modifying repo-wide git hooks/config, or running heavy test suites that mutate repository-level state.
- **Trade-off:** Higher disk and startup cost than `share`.

---

## Golden Rule: Land Before You Kill

Calling `swarm` with `action: "kill"` **permanently deletes** a worker's `share` or `branch` workspace. Always verify and land (merge/cherry-pick/patch) a worker's commits or edits into your main working copy **before** killing it.
