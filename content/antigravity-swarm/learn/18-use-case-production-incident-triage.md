# Use Case 3: Multi-Hypothesis Production Incident Triage

## Problem Scenario
Production suddenly exhibits intermittent `504 Gateway Timeout` errors after a deploy. Three plausible causes exist: (1) a database connection-pool leak, (2) a cache stampede in the session layer, or (3) a blocking call introduced in new auth middleware.

---

## Why Common Solutions Fail
- **Serial Single-Agent Debugging:** Testing hypotheses one by one burns precious Mean Time to Resolution (MTTR).
- **Confirmation Bias:** A single agent often latches onto the first suspicious log line and spends 10 turns trying to force-fit a fix to the wrong subsystem.
- **Context Overload:** Dumping 3 subsystems' logs, SQL queries, and middleware code into one thread obscures the real root cause.

---

## Why `/swarm` Is Applicable
- **Concurrent Hypothesis Testing:** Three read-only investigators run in parallel (`inherit` workspace), each isolated from the others' bias.
- **Evidence-Based Board Synthesis:** Investigators post concrete stack traces, query plans, or git-blame findings publicly on the board.
- **Context-Preserving `fork`:** Once the true root cause is proven, the Coordinator `fork`s the winning investigator's deep context directly into a `share` hotfix worker.

---

## How to Apply `/swarm`
1. **Wave 1 — Parallel Triage (`inherit`):**
   - `@inv-db`: Inspects pool config, recent migrations, and long-running queries.
   - `@inv-cache`: Audits TTLs, key invalidation, and stampede locks.
   - `@inv-auth`: Diffs recent middleware commits for blocking I/O.
2. **Wave 2 — Targeted Hotfix (`fork` + `share`):**
   - `@coordinator` reviews the board, kills dead-end investigators, and spawns `@hotfix` with `fork: "inv-auth"` and `workspace: "share"`.
3. **Wave 3 — Regression Gate:**
   - `@verifier` writes or runs a reproduction test proving the timeout is resolved before landing locally.
