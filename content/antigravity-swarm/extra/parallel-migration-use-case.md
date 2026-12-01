# Parallel Repo Migration with Sharded Workers

Imagine upgrading a 6-module repository from an old HTTP client to a new async client. Doing it sequentially in one agent session risks context rot and takes 6x as long. Here is how a Coordinator executes it with `/swarm`.

---

## Step 1: Plan & Shard (`tasks`)

Instead of writing code itself, the Coordinator inspects the 6 modules, confirms they share a common interface, and spawns a **sharded worker group** with `workspace: "share"`:

```json
{
  "action": "add",
  "name": "mig",
  "workspace": "share",
  "tasks": [
    "modules/auth",
    "modules/billing",
    "modules/orders",
    "modules/inventory",
    "modules/notifications",
    "modules/reporting"
  ],
  "brief": "Migrate your assigned module from LegacyClient to AsyncClient. Keep public signatures intact, run the module's unit tests, and tag @verifier when green."
}
```

This single call spawns `@mig-1` through `@mig-6`, each in its own isolated `share` working copy so builds and file edits never collide.

---

## Step 2: Adversarial Verification (`@verifier`)

The Coordinator also spawns `@verifier` in `inherit` mode (or checking each worktree) to:
- Verify no worker modified shared interface files outside its module.
- Confirm every module's test suite actually ran and passed.
- Flag any subtle behavioral regressions back to `@mig-k` on the board.

---

## Step 3: Land & Clean Up

Once `@verifier` signs off on all 6 slices:
1. The Coordinator merges/applies each `share` workspace's clean diff into the main working copy.
2. Runs the full repository integration test suite once on the combined tree.
3. Calls `kill` on `@mig-1`..`@mig-6` and `@verifier`, deleting the temporary worktrees cleanly.
