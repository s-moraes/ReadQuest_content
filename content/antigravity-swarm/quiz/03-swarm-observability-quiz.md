## Q1
In the Antigravity CLI (`agy`), how do you open the full-screen interactive Swarm Board?

### Option A
Run `git status --swarm` in a separate terminal.

### Option B [CORRECT]
Run `/swarm board` or press `Alt+S` inside the CLI TUI.

### Option C
Edit `~/.gemini/antigravity-cli/settings.json` to enable `board_mode`.

### Option D
Call `invoke_subagent` with `TypeName: "board"`.

### Explanation
The Antigravity CLI provides `/swarm board` (and the `Alt+S` keyboard shortcut) to open the live full-screen Swarm Board, where you can inspect debates, tool calls, member trajectories, and the timeline graph.

===

## Q2
Which of the following is NOT one of the four essential elements of an effective worker brief?

### Option A
Explicit file or module ownership boundaries.

### Option B
Concrete acceptance criteria ("what done looks like").

### Option C
Who to `@mention` next upon completion.

### Option D [CORRECT]
A copy of the Coordinator's entire raw terminal history.

### Explanation
Effective briefs are crisp and self-contained: they specify ownership, goal/context, concrete acceptance criteria, and who to `@mention` next. Dumping raw terminal history bloats the worker's fresh context; if prior context is genuinely needed, use `fork` instead.

===

## Q3
Why is an independent `@verifier` preferred over having each implementation worker self-verify?

### Option A
Implementation workers are not allowed to run shell commands.

### Option B
`@verifier` automatically bypasses all repository test suites.

### Option C [CORRECT]
`@verifier` brings a fresh, unbiased context to run real tests and catch cross-boundary mismatches.

### Option D
`@verifier` is the only agent that can read Markdown files.

### Explanation
An independent `@verifier` avoids self-confirmation bias, inspects actual diffs against the original brief, runs test suites directly, and catches integration mismatches between parallel workers before the Coordinator lands the work.

===

## Q4
Which roster name is INVALID when adding a worker to an Antigravity Swarm?

### Option A
`auth-api`

### Option B
`mig_1`

### Option C [CORRECT]
`coordinator-helper`

### Option D
`verifier`

### Explanation
Worker roster names must be lowercase (`a-z`, `0-9`, `-`, `_`), start with a letter or digit, be at most 24 characters long, and **cannot** be `all`, `coordinator`, or `coordinator-*`.

===

## Q5
You check the Swarm UI **Members** tab after a restart and see a worker in the `stopped` state. How do you revive it?

### Option A
You cannot revive it; `stopped` is permanent like `killed`.

### Option B [CORRECT]
Post a message on the Shared Message Board naming (`@mention`ing) that worker.

### Option C
Delete its `share` worktree and re-create the swarm from scratch.

### Option D
Run `swarm` with `action: "title"` using the worker's name.

### Explanation
Unlike `killed` (which is permanent), `stopped` simply means the worker is not currently loaded (for example, after an app/CLI restart). Posting a message on the board naming that worker automatically revives it.

===

## Q6
During an active swarm, `@verifier` flags a failing test and tags `@api` to fix it. What should the operator do?

### Option A
Immediately `kill` both `@api` and `@verifier` and restart.

### Option B
Manually edit `@api`'s `share` worktree files while `@api` is `working`.

### Option C [CORRECT]
Let the `@verifier` <-> `@api` fix-and-recheck loop run, intervening only if it exceeds 2–3 rounds or loops on the same error.

### Option D
Tag `@all` on the board so every worker tries to fix `@api`'s test simultaneously.

### Explanation
The adversarial `@verifier` <-> `@worker` loop is designed to catch and fix regressions before the Coordinator lands changes. Operators should let it run and step in only if there is an unbounded loop, repeated identical failure, or spec ambiguity.

