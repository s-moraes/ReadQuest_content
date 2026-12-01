# End-to-End Swarm Operator Checklist

Running `/swarm` reliably at scale comes down to repeatable operator discipline. Use this checklist from kickoff to teardown on every multi-agent task.

---

## 1. Before Launching `/swarm`
- Confirm the task actually has **independent parallel tracks** or benefits from an adversarial `@verifier`.
- Identify natural module/file boundaries so authors will not collide.

## 2. Kickoff & Briefing
- Set a clear swarm **`title`** so the Overview pane stays readable.
- Assign **`share`** workspaces to parallel code authors; keep readers and `@verifier` on **`inherit`**.
- Verify every brief includes: **ownership**, **goal**, **what "done" looks like**, and **who to `@mention` next**.

## 3. Mid-Flight Monitoring
- Keep idle workers in **`waiting`** (zero token cost) rather than killing them early.
- Use **`/swarm board` (`Alt+S`)** or the Swarm UI to watch handoffs and spot repeated retries.
- Switch models with **`action: "model"`** if a member hits quota—never `kill` and `add`.

## 4. Verification, Landing & Teardown
- Require **`@verifier`** to run real builds/tests and inspect diffs before accepting any slice.
- **Land** (`merge` / `cherry-pick` / apply) all `share` or `branch` changes into the main working copy **first**.
- Run a **final combined test suite** on the unified tree.
- Call **`kill`** on finished workers (and any helpers they spawned) only after the combined check is green.
- Push to a remote **only** if explicitly requested by the user.
