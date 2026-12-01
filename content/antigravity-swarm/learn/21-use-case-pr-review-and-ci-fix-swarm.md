# Use Case 6: Large PR Review & Multi-Track CI Fix

## Problem Scenario
A 45-file Pull Request is blocked by **three independent CI failures** (typecheck/lint errors in `packages/web`, broken unit tests in `services/auth`, and outdated API docs/snapshots) while also needing a thorough architectural review.

---

## Why Common Solutions Fail
- **Single-Agent Serial Loop:** Fixing lint, then auth tests, then snapshots one by one wastes time, and a single reviewer skimming 45 files easily misses subtle performance or concurrency bugs.
- **Overlapping Edits:** Asking two uncoordinated agents to "fix CI" in the same directory causes conflicting edits to lockfiles or shared types.

---

## Why `/swarm` Is Applicable
- **Parallel Specialist Reviewers (`inherit`):** `@rev-arch` and `@rev-perf` inspect the diff concurrently without modifying files, posting line-referenced findings on the Shared Board.
- **Disjoint CI Fixers (`share`):** `@fix-web`, `@fix-auth`, and `@fix-docs` repair their exact failure tracks in isolated `share` worktrees.
- **Unified Pre-Landing Gate:** `@verifier` validates all fixes together before you commit or update the PR.

---

## How to Apply `/swarm`
1. **Review & Triage Simultaneously:**
   - Spawn `@rev-arch` (`inherit`) to audit design/edge cases on the 45-file diff.
   - Spawn `@fix-web`, `@fix-auth`, and `@fix-docs` (`share`) with strict directory ownership matching each failing CI job.
2. **Coordinate on the Board:**
   - If `@rev-arch` spots a bug in `services/auth`, it tags `@fix-auth` directly on the board so the fix is folded into `@fix-auth`'s worktree.
3. **Land & Verify Locally:**
   - Merge all `share` diffs into the local branch, run lint + unit tests + snapshot checks once, and `kill` all workers.
