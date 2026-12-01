# Evidence Management & Structured Finding Records

In autonomous reverse engineering, **unstructured prose is a liability**. If an agent writes *"I think `sub_1A40` handles enemy collision,"* a downstream agent cannot tell whether that claim was proven by disassembly, observed in RAM, or merely guessed from a nearby string.

Every autonomous RE pipeline needs a **Structured Finding Record** and strict epistemic labels.

---

## Epistemic Confidence Classifications

Every claim written to `evidence/` or `registry/` must carry one of four mutually exclusive statuses:

| Status | Meaning | Required Proof |
| :--- | :--- | :--- |
| **`PROVEN`** | Verified directly from primary bytes/execution | Exact offset + disassembly/runtime trace |
| **`INFERRED`** | Strongly implied by adjacent proven facts | Cited `PROVEN` prerequisites + logic chain |
| **`HYPOTHESIS`** | Plausible explanation, not yet tested | Explicit test plan (e.g., Unicorn or DOSBox) |
| **`UNRESOLVED`** | Ambiguous or unreachable in current run | Documented blocker (e.g., overlay missing) |

---

## Anatomy of a Finding Record

Instead of free-form notes, agents emit standardized Finding Records (JSON or Markdown) with bidirectional traceability:

```json
{
  "id": "FR-PHYS-014",
  "subsystem": "player-physics",
  "claim": "Gravity adds +2 fixed-point units per tick (capped at +16)",
  "status": "PROVEN",
  "evidence": [
    "GAME.EXE @ 1000:2B14 (add word ptr [di+06], 2; cmp ..., 16)",
    "runtime/jump_trace.csv ticks 12..20 (vy: 0, 2, 4, 6...)"
  ],
  "verified_by": "independent-verifier-01"
}
```

---

## The Append-Only Canonical Registry

When multiple agents investigate subsystems in parallel, they must **never overwrite each other's files**:
1. Workers write candidate findings to `evidence/candidates/<worker-id>/`.
2. `@verifier` independently re-derives the claim from the binary.
3. Only verified records are merged into the **append-only `registry/canonical_findings.jsonl`**.
4. Contradictions are never silently deleted—a new superseding record is appended with a `supersedes` link.
