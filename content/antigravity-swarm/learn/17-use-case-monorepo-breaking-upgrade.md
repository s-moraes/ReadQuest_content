# Use Case 2: Monorepo-Wide Breaking Library Upgrade

## Problem Scenario
A core internal SDK or ORM releases a breaking major version (v2 to v3) affecting **10 independent packages** in a monorepo (`packages/auth`, `packages/billing`, `packages/orders`, etc.). Each package has its own test suite and subtle usage patterns.

---

## Why Common Solutions Fail
- **Regex / AST Codemods:** Handle mechanical renames well, but fail on semantic changes (such as async error signatures or changed transaction lifecycles).
- **Single Agent:** Migrating 10 packages sequentially fills the context window by package 3; by package 7, the agent forgets earlier conventions and introduces inconsistent workarounds.
- **Unverified Bulk Edits:** Editing all 10 packages in one working tree makes it impossible to run isolated per-package builds cleanly in parallel.

---

## Why `/swarm` Is Applicable
- **Sharded Parallelism (`tasks`):** One `add` call with `tasks: [...]` spawns `@mig-1` through `@mig-10` with a shared migration brief and per-package slice targets.
- **Worktree Isolation (`share`):** Every sharded worker runs `npm test` / `gradle test` in its own working copy without locking shared build outputs.
- **Shared Board Alignment:** If `@mig-2` discovers a shared helper edge case, it posts on the board so peers and `@verifier` stay aligned.

---

## How to Apply `/swarm`
1. **Seed a Pilot or Shared Rules:** Document the 3–4 migration rules clearly in the shared `brief`.
2. **Shard with `tasks`:**
   ```json
   {
     "action": "add",
     "name": "mig",
     "workspace": "share",
     "tasks": ["packages/auth", "packages/billing", "..."],
     "brief": "Upgrade your package to SDK v3. Run its unit tests and tag @verifier."
   }
   ```
3. **Gate & Land:** `@verifier` checks every package's test output and diff consistency; Coordinator lands all `share` branches locally, runs workspace-wide typecheck, then calls `kill`.
