## Q1
In a full-stack feature delivery (`@api` + `@ui` + `@verifier`), why is `/swarm` superior to two isolated `invoke_subagent` calls?

### Option A
`invoke_subagent` cannot read files in a Git repository.

### Option B [CORRECT]
`@api` and `@ui` can coordinate schema changes directly on the Shared Board without Coordinator relay bottlenecks.

### Option C
`/swarm` skips running tests so features ship faster.

### Option D
`/swarm` forces `@api` and `@ui` to edit the same directory via `inherit`.

### Explanation
With `invoke_subagent`, subagents only report back to the parent, forcing the parent to relay every contract update. In `/swarm`, `@api` and `@ui` work in isolated `share` workspaces while handing off finalized payload types directly on the Shared Board.

===

## Q2
When migrating 10 independent monorepo packages across a breaking SDK upgrade, which `swarm` feature lets you spawn all 10 slice workers cleanly?

### Option A
Setting `fork: "all"` on a single worker.

### Option B
Running `action: "title"` ten times.

### Option C [CORRECT]
Passing `tasks: [...]` with `workspace: "share"` in a single `add` call.

### Option D
Assigning all 10 workers to `workspace: "inherit"`.

### Explanation
Passing `tasks` in `action: "add"` spawns `@mig-1` through `@mig-10` with per-package targets combined with a shared brief, and `workspace: "share"` isolates each package's edits and test runs.

===

## Q3
During a multi-hypothesis production incident triage, what is the best way to hand off the proven root cause from `@inv-auth` to a hotfix writer?

### Option A
Kill `@inv-auth` first and hope `@hotfix` rediscovers the bug from scratch.

### Option B [CORRECT]
Spawn `@hotfix` with `fork: "inv-auth"` and `workspace: "share"` so it inherits the full investigation context.

### Option C
Ask `@monitor` to write the hotfix directly into production.

### Option D
Tag `@all` to have all three investigators edit the same middleware file simultaneously.

### Explanation
Using `fork: "inv-auth"` branches `@hotfix`'s conversation directly from the winning investigator's deep context, while `workspace: "share"` gives it an isolated working copy to implement and test the fix safely.

===

## Q4
Why does an adversarial `@verifier` add critical value in a security remediation swarm?

### Option A
It disables unit tests so security patches merge without friction.

### Option B
It automatically uploads private keys to the Shared Board.

### Option C
It replaces the need for explicit file ownership in worker briefs.

### Option D [CORRECT]
It brings an independent context to construct bypass checks and catch cross-endpoint gaps the patcher missed.

### Explanation
Self-reviewing security patches suffers from confirmation bias. An independent `@verifier` tests for bypasses, alternate routes, and missing negative test cases before the Coordinator lands any `share` worktree.

===

## Q5
In a legacy test-coverage blitz across 15 modules, how does `@verifier` prevent shallow "coverage-padding" tests?

### Option A
By deleting production code that lacks tests.

### Option B [CORRECT]
By auditing test diffs for meaningless mocks, missing error branches, and rejecting weak suites back to `@cov-k`.

### Option C
By running every worker in `inherit` mode so they overwrite each other's test files.

### Option D
By disabling assertions so all 15 suites pass on the first try.

### Explanation
Sharded workers in `share` worktrees write module tests concurrently, while an adversarial `@verifier` inspects the actual assertions and edge-case coverage, bouncing shallow or mock-heavy tests back to the responsible worker before landing.

===

## Q6
When using `/swarm` to review a 45-file PR and fix three disjoint CI failures at the same time, which workspace setup is safest?

### Option A
Run all reviewers and CI fixers in `inherit` mode.

### Option B
Run reviewers in `branch` mode and fixers in `inherit` mode.

### Option C [CORRECT]
Run read-only reviewers (`@rev-arch`) in `inherit` and disjoint CI fixers (`@fix-web`, `@fix-auth`, `@fix-docs`) in `share`.

### Option D
Run only `@monitor` and let it fix all three CI failures sequentially.

### Explanation
Read-only reviewers do not modify files, so `inherit` is fast and lightweight for them. Disjoint CI fixers edit code and run build/test commands in parallel, so `share` prevents file-write and build-cache collisions while keeping board coordination intact.

