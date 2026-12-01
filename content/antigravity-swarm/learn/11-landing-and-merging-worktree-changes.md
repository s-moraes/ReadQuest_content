# Landing & Merging Worktree Changes Safely

Giving parallel authors `share` or `branch` workspaces eliminates mid-flight file collisions—but those isolated changes still have to come back together cleanly into your main working copy.

---

## The 4-Step Landing Workflow

Before calling `kill` on any `share` or `branch` worker, the Coordinator follows a strict landing sequence:

1. **Verify Readiness:** Confirm `@verifier` (or the worker's test run) passed inside the isolated workspace.
2. **Inspect the Diff:** Review modified files and commit history from the worker's workspace before integrating.
3. **Merge or Apply into Main Working Copy:** Bring the worker's branch/commits into the Coordinator's workspace, resolving any overlapping edits sequentially.
4. **Run Combined Integration Check:** After landing *all* parallel workers, run the full build/test suite once on the unified tree to catch cross-module regressions.

```text
@api (share A) ──┐
                 ├──> Inspect & Merge into Main ──> Combined Test ──> kill
@ui  (share B) ──┘
```

---

## Handling Cross-Worker Conflicts

Even with strict file ownership, two workers occasionally touch a shared barrel file (`index.ts`), schema, or configuration:

- **Land smallest/foundational slices first** (for example, `@schema` before `@api`, and `@api` before `@ui`).
- **Keep `share` workers in `waiting`** until the combined integration test passes—if a merge exposes a subtle bug, you can `@mention` the original worker while its context is still intact.

---

## Local Landing vs. Remote Push

By default, landing a worker's work means integrating it into your **local working copy** (or local branch). Never push swarm branches to a remote repository unless the user explicitly asks you to push.
