## Q1
When you invoke `/swarm <task>` in Google Antigravity, what role does your main conversation assume?

### Option A
A read-only observer that cannot spawn or manage other agents.

### Option B [CORRECT]
The Coordinator, responsible for planning, spawning workers, and landing verified results.

### Option C
A background `@monitor` that only wakes up when all workers stall.

### Option D
A single-threaded worker that executes every subtask sequentially.

### Explanation
Invoking `/swarm` turns your main conversation into the **Coordinator**. Rather than writing all the code itself, it breaks the task into independent slices, briefs named workers, coordinates verification, and lands the final changes.

===

## Q2
How do workers on the Antigravity Swarm Shared Message Board wake up when needed?

### Option A
They poll the board every 5 seconds in an active loop.

### Option B
They require the user to manually restart each worker's terminal.

### Option C [CORRECT]
They sleep in `waiting` at zero token cost and wake immediately when `@mention`ed.

### Option D
Only the Coordinator can wake a worker; peers cannot message each other.

### Explanation
Swarm coordination is **event-driven**. Idle workers enter the `waiting` state (consuming zero tokens) and wake automatically when another member tags their `@name` on the shared board.

===

## Q3
Why are worker briefs posted publicly on the Swarm Board when a worker is added?

### Option A
To force every worker to execute the exact same files simultaneously.

### Option B
Because private messages are not supported anywhere in Antigravity.

### Option C
To automatically push every brief as a GitHub Pull Request comment.

### Option D [CORRECT]
So all team members and verifiers share visibility into ownership boundaries and acceptance criteria.

### Explanation
Public briefs act as the team's shared source of truth: peer workers can see which files another worker owns to avoid collisions, and `@verifier` can audit whether each worker met its stated definition of "done."

===

## Q4
What is the primary responsibility of `@monitor` in an Antigravity Swarm?

### Option A [CORRECT]
Detecting when the entire swarm has stalled and nudging the one member who can unstick it.

### Option B
Writing unit tests and reviewing every code diff before merge.

### Option C
Replacing the Coordinator whenever a worker finishes early.

### Option D
Posting progress summaries after every single tool call.

### Explanation
`@monitor` stays silent while the swarm is actively making progress. It wakes on a timer only to check if the whole swarm has stalled—and if so, tags the single member (such as `@coordinator`) who can resume progress.

===

## Q5
If worker `@backend` spawns a helper worker `@backend-db`, what happens when the Coordinator calls `kill` on `@backend`?

### Option A
`@backend-db` is automatically killed at the same time.

### Option B [CORRECT]
`@backend-db` stays alive; killing a worker does not automatically kill its helpers.

### Option C
`@backend-db` is promoted to become the new Coordinator.

### Option D
`@backend-db` is permanently locked out of the Shared Message Board.

### Explanation
Killing a worker does **not** cascade to the helpers it spawned. Either the spawning worker should `kill` its helpers before finishing, or the Coordinator must explicitly terminate any remaining helper workers.

===

## Q6
Why should you avoid overusing `@all` on the Shared Message Board?

### Option A
`@all` is a syntax error and causes the swarm to crash.

### Option B
`@all` deletes all `share` workspaces immediately.

### Option C [CORRECT]
`@all` wakes every `waiting` worker simultaneously, causing unnecessary token burn.

### Option D
`@all` only notifies `@monitor` and ignores implementation workers.

### Explanation
Idle workers in `waiting` consume zero tokens. Tagging `@all` wakes the entire roster at once even when only one member owns the next step—always `@mention` the specific owner instead.

===

## Q7
What happens to a worker's private `grep` outputs and compiler stack traces in Antigravity Swarm?

### Option A
They are broadcast automatically to every sibling worker's context window.

### Option B [CORRECT]
They stay in that worker's private context; only explicit board posts are shared with the team.

### Option C
They are permanently deleted after every tool call so the worker forgets them.

### Option D
They are written into `catalog.json` as audit metadata.

### Explanation
Each worker's internal tool calls and file reads remain private to its own context. Only messages posted to the Shared Message Board are visible to other members, keeping sibling context windows clean and focused.

===

## Q8
How should you handle a shared "magnet" file (such as `package.json` or a central `index.ts`) when multiple `share` workers run in parallel?

### Option A
Tell every worker to edit it simultaneously and resolve conflicts later.

### Option B
Delete the file until all workers finish.

### Option C [CORRECT]
Assign a single owner (or reserve updates for the Coordinator during landing) so no two parallel workers modify it.

### Option D
Switch all workers to `inherit` mode so they share the same file lock.

### Explanation
Giving two parallel `share` workers ownership of the same magnet file guarantees merge conflicts. Assign a single owner or have workers create isolated files and let the Coordinator wire the shared manifest once during landing.


