# Clean-Room Governance & Independent Verification

If the goal of reverse engineering an MS-DOS game is to write a **clean-room reimplementation**, documentation, or open-source engine port, two governance failures can invalidate the entire effort: **source contamination** and **self-confirmation bias**.

---

## 1. Clean-Room Source Governance

Clean-room engineering requires a strict boundary between **authorized primary artifacts** (your legally owned original `.EXE` and `.DAT` files) and **unauthorized external material** (leaked source code, copyrighted symbol leaks, or third-party decompilations).

### Enforcing Clean-Room Rules in Antigravity
- **Sandbox Isolation:** Keep `BypassSandbox: false` and disable web search for analysis workers so they cannot accidentally pull leaked source snippets from the internet into the spec.
- **Provenance Manifest:** Every fact in `registry/spec.md` must trace back to a file hash in `original/inventory.json`—never to an unverified blog post or external repo.
- **Contamination Protocol:** If an unauthorized file is ever discovered in the workspace, halt integration, quarantine the file, and mark affected records as tainted until re-derived purely from the binary.

---

## 2. Independent Verification (Zero-Trust Review)

Never allow the same agent that discovered a finding to be its final approver. In Antigravity, pair every analyst with an **Independent Verifier** subagent or swarm worker:

```text
  [@static-analyst] ──► Claims FR-014 ("Damage = Base * 2")
                               │
                               ▼
  [@verifier] (Fresh context, sees ONLY claim + offset)
      1. Reads GAME.EXE @ 1000:3C10 independently
      2. Checks whether Base is shifted (shl ax, 1)
      3. Runs Unicorn test on those exact bytes
      4. Verdict: CONFIRMED or REJECTED
```

### Adversarial Challenge Audits
Before consolidating the final specification, a **Challenge Auditor** agent hunts specifically for:
- Claims marked `PROVEN` whose cited offsets do not match the binary.
- `UNRESOLVED` gaps that were quietly swept under the rug.
- Cross-subsystem contradictions (e.g., Asset Analyst says sprites are `16x16`, Static Analyst says renderer blits `16x24`).
