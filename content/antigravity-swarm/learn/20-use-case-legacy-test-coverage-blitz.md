# Use Case 5: Legacy Module Test-Coverage Blitz

## Problem Scenario
You inherited a legacy service with **15 core business modules** and almost zero unit or integration tests. You cannot safely refactor the service until every module has reliable regression coverage.

---

## Why Common Solutions Fail
- **Serial Single-Agent Writing:** Generating tests for 15 modules in one session fills the context window quickly, causing later test files to drop setup helpers or miss edge cases.
- **Unverified Bulk Generation:** Automated scripts or blind subagents often emit shallow "happy-path" tests that mock away the real logic just to make assertions pass.
- **Shared Build Contention:** Running 15 test suites in one directory causes port, temp-file, and coverage-report collisions.

---

## Why `/swarm` Is Applicable
- **Sharded Parallelism (`tasks`):** One `add` call splits the 15 modules into isolated `share` worktrees so every worker runs its own test runner cleanly.
- **Adversarial Quality Gate (`@verifier`):** `@verifier` inspects each new test suite specifically for meaningless mocks, missing error paths, and untested boundary conditions.
- **Shared Board Fixtures:** If `@cov-1` discovers a reusable test-factory pattern, it posts the path on the board so peers adopt it.

---

## How to Apply `/swarm`
1. **Shard by Module (`tasks` + `share`):**
   - Brief every `@cov-k` worker to cover happy paths, null/boundary inputs, and error branches without weakening production code.
2. **Enforce Adversarial Review:**
   - `@verifier` reviews each worker's test diff, runs the module's tests, and rejects trivial coverage-padding back to `@cov-k`.
3. **Land & Run Full Suite:**
   - Merge all verified test files into the main working copy, run the full coverage report once, and `kill` the workers.
