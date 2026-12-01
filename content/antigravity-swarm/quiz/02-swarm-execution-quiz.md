## Q1
Which workspace mode should you assign to multiple workers that edit code in parallel within the same repository?

### Option A
`inherit`, because all workers should write to the root directory simultaneously.

### Option B [CORRECT]
`share`, because each worker gets an isolated working copy sharing `.git` storage.

### Option C
`branch`, because `share` does not isolate file edits between workers.

### Option D
`none`, because swarm workers cannot access local files.

### Explanation
`workspace: "share"` gives each author its own isolated working copy backed by the parent's shared repository storage (like a `git worktree`), preventing concurrent write collisions without duplicating `.git` history. `inherit` shares the same directory and is meant for readers, verifiers, or single writers.

===

## Q2
What happens if you call `swarm` with `action: "kill"` on a `share` or `branch` worker before merging its changes?

### Option A
The worker is paused in `waiting` and its files are moved to `git stash`.

### Option B
Its commits are automatically pushed to `origin/main`.

### Option C [CORRECT]
The worker is permanently terminated and its isolated workspace is deleted.

### Option D
The worker enters `stopped` and can be revived by `@mention`ing it.

### Explanation
`kill` is permanent: a killed worker cannot be revived, and its `share` or `branch` workspace is deleted immediately. Always inspect and land (merge/apply) a worker's changes into your main working copy before killing it.

===

## Q3
When spawning a worker with `action: "add"`, what does passing `fork: "coordinator"` do?

### Option A [CORRECT]
Branches the new worker's conversation from the Coordinator's history instead of starting blank.

### Option B
Creates a new GitHub fork of the remote repository.

### Option C
Spawns two identical copies of the worker for redundancy.

### Option D
Prevents the worker from posting on the shared message board.

### Explanation
By default, a newly added worker starts with a fresh conversation and only sees its brief. Setting `fork: "coordinator"` (or another member's name) branches the new worker from that member's conversation history, preserving deep prior research.

===

## Q4
A `waiting` worker hits a model quota limit. What is the recommended way to switch it to another model?

### Option A
`kill` the worker and `add` a new one with the new model.

### Option B
Delete its workspace and restart the Antigravity app.

### Option C
Ask `@monitor` to rewrite the worker's brief.

### Option D [CORRECT]
Use `action: "model"` with the worker's name and new model so it keeps its conversation history.

### Explanation
`action: "model"` switches a `waiting` worker (or the Coordinator) to a new model while preserving its full conversation history and resuming unfinished work. You should never `kill` and `add` as a substitute for `model`.

===

## Q5
After landing changes from multiple `share` workers into the Coordinator's main working copy, what should you do before calling `kill`?

### Option A
Immediately push all temporary worktree branches to `origin/main`.

### Option B [CORRECT]
Run a combined integration build/test on the unified tree while workers remain in `waiting`.

### Option C
Delete `.git` inside the main repository to reset workspace state.

### Option D
Re-spawn every worker with `n: 2` to double-check their briefs.

### Explanation
Keeping workers in `waiting` costs zero tokens. Running a combined integration check on the unified working copy *before* calling `kill` ensures that if landing exposed a cross-module bug, you can still `@mention` the responsible worker with its full context intact.

===

## Q6
If you omit the `model` field when spawning a worker with `action: "add"`, which model does the worker run on?

### Option A
Always the smallest `flash_lite` model regardless of the Coordinator.

### Option B
A random model chosen from `action: "models", all: true`.

### Option C [CORRECT]
The Coordinator's own active model.

### Option D
It fails with an error because `model` is required on `add`.

### Explanation
When `model` is omitted on `add`, the worker defaults to running on the **Coordinator's own model**. You only need to specify `model` when the user asks for another model or when switching tiers via `action: "model"`.

