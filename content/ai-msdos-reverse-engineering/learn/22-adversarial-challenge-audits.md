# Adversarial Challenge Audits & Contradiction Resolution

Even with an Independent Verifier checking individual Finding Records, large autonomous RE campaigns accumulate **systemic blind spots**: stale hypotheses, mismatched offsets after unpacking, or gaps in subsystem coverage.

Before consolidating the final specification, an autonomous pipeline runs an **Adversarial Challenge Audit** (`@auditor`).

---

## What the Challenge Auditor Attacks

Unlike a cooperative teammate, `@auditor` is prompted to **disprove** the team's findings:

1. **Citation Integrity:** Do the cited byte offsets in `PROVEN` records actually exist in `extracted/GAME_unpacked.exe`?
2. **Epistemic Inflation:** Was any claim marked `PROVEN` when the evidence only supports `INFERRED` or `HYPOTHESIS`?
3. **Reachability Gaps:** Are there routines in `routines.json` that are never called, or `INT 21h` file opens whose `.DAT` format is still undocumented?
4. **Cross-Record Conflicts:** Does `FR-PHYS-004` assume a 60 Hz timer while `FR-AUDIO-002` proves the PIT timer runs at 70 Hz?

---

## Handling Contradictions in Append-Only Registries

When `@auditor` catches a flaw, it **never silently edits or deletes** historical records. Instead, it appends a challenge or superseding record:

```json
{
  "id": "FR-PHYS-019",
  "supersedes": "FR-PHYS-004",
  "status": "PROVEN",
  "claim": "Main physics loop runs at 70 Hz (VGA VBlank), not 60 Hz",
  "evidence": ["GAME.EXE @ 1000:0912 (in al, dx; test al, 8)"]
}
```

### Audit Gate Criteria
The campaign cannot advance to final specification consolidation until:
- **0 unresolved contradictions** remain among `PROVEN` records.
- **100% of `PROVEN` claims** pass automated offset/hash checks.
- All unverified behaviors are explicitly downgraded to `HYPOTHESIS` or `UNRESOLVED`.
