## Q1
In Google Antigravity, when should you prefer `run_workflow` over a single subagent or manual conversation?

### Option A
When you only need to check the SHA-256 hash of a single file.

### Option B [CORRECT]
When fanning out parallel analysis across dozens of independent routines and aggregating structured results.

### Option C
When you want the AI to click buttons inside a GUI hex editor.

### Option D
When running an interactive DOS game manually for fun.

### Explanation
`run_workflow` excels at code-driven DAG orchestration (`parallel`, `pipeline`, `phase`)—such as analyzing 300 functions in parallel batches and consolidating the JSON results.

===

## Q2
What is the key difference between a `PROVEN` and an `INFERRED` Finding Record?

### Option A
`PROVEN` claims are written by the Coordinator, while `INFERRED` claims are written by users.

### Option B
`INFERRED` claims do not require any citations at all.

### Option C [CORRECT]
`PROVEN` claims are verified directly from primary bytes or runtime traces; `INFERRED` claims are logically deduced from proven prerequisites.

### Option D
`PROVEN` means the code was copied from an open-source GitHub repository.

### Explanation
Strict epistemic tagging prevents overclaiming. `PROVEN` requires direct primary evidence (exact offsets, tool output, or runtime traces), whereas `INFERRED` explicitly marks a logical deduction from proven facts.

===

## Q3
Why should exploratory RE workers write to candidate folders rather than directly overwriting `registry/canonical_findings.jsonl`?

### Option A
Linux does not allow two Python processes to write files in the same hour.

### Option B
JSONL files cannot be read by Antigravity subagents.

### Option C [CORRECT]
Separating candidate discovery from canonical integration prevents parallel write conflicts and enforces an independent verification gate.

### Option D
So that failed hypotheses are automatically deleted without leaving a trace.

### Explanation
An append-only canonical registry updated only after `@verifier` confirmation prevents race conditions, preserves audit history, and ensures unverified guesses never pollute the final spec.

===

## Q4
During a long-running `/goal` RE campaign, how does the agent survive context compaction without losing progress?

### Option A
By keeping all 100,000 lines of assembly inside chat messages.

### Option B
By disabling all file writes until the final turn.

### Option C [CORRECT]
By checkpointing deterministic artifacts in `evidence/` and phase state in `registry/progress.json` on disk.

### Option D
By restarting the Linux machine after every phase.

### Explanation
The filesystem acts as durable memory. Recording verified findings and phase milestones on disk allows an agent to resume cleanly after context compaction or session restarts.

===

## Q5
What is the primary job of `@verifier` in an autonomous clean-room RE team?

### Option A
To search the web for leaked source code matching the DOS game.

### Option B [CORRECT]
To independently re-derive claims from primary binary bytes and reject unsupported assumptions.

### Option C
To speed up analysis by approving every worker's summary without reading offsets.

### Option D
To compress unpacked binaries back into PKLITE format.

### Explanation
Zero-trust independent verification eliminates self-confirmation bias. `@verifier` checks the cited offsets, re-runs micro-emulation or scripts, and rejects any claim that lacks primary evidence.

===

## Q6
In Antigravity `/swarm` mode, why should `@asset-analyst` and `@runtime-observer` run in `share` workspaces rather than sharing a single `inherit` directory?

### Option A
`inherit` workspaces cannot execute Python scripts on Linux.

### Option B [CORRECT]
`share` gives each writer an isolated working copy (worktree), preventing file collisions on decoder scripts and `./dos_run/` state.

### Option C
`share` automatically uploads every unpacked `.EXE` to GitHub.

### Option D
`@verifier` requires `share` mode to read files.

### Explanation
Workers that edit files (`tools/*.py`) or run stateful emulators (`./dos_run/`) need `share` isolation so concurrent runs do not overwrite each other's changes. Read-only `@verifier` agents can stay on `inherit`.

===

## Q7
During Cross-System Synthesis, what usually explains a contradiction where Static Analysis sees a 16-byte enemy struct in RAM while Asset Analysis sees 12-byte enemy records on disk?

### Option A
One of the two agents must be hallucinating and should be deleted immediately.

### Option B
MS-DOS compresses all RAM structs by 25% automatically.

### Option C [CORRECT]
The loader reads 12 static bytes from disk and initializes 4 extra runtime bytes (e.g., velocity or state flags) in RAM.

### Option D
Ghidra always adds 4 padding bytes to every x86 loop.

### Explanation
Disk asset records often omit transient runtime fields (velocity, animation timers, pointers). Cross-system synthesis traces the loader routine to reconcile disk vs. RAM layouts.

===

## Q8
What should an Adversarial Challenge Auditor (`@auditor`) do when it discovers that a `PROVEN` Finding Record contradicts newer primary evidence?

### Option A
Silently delete the old record from `canonical_findings.jsonl` without logging anything.

### Option B
Ignore the conflict so the specification finishes faster.

### Option C [CORRECT]
Append a new record with a `supersedes` link pointing to the flawed record, preserving full audit history.

### Option D
Downgrade the entire game to `UNRESOLVED` and wipe `evidence/`.

### Explanation
Append-only canonical registries never rewrite history silently. Appending a superseding record preserves traceability and documents why the earlier claim was corrected.
