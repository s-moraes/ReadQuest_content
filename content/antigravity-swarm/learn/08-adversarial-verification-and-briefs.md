# Adversarial Verification & Writing Effective Briefs

A swarm's output quality is bounded by two things: **how clearly the Coordinator briefs its workers** and **how rigorously changes are verified** before landing.

---

## Writing Crisp Worker Briefs

Remember that a fresh worker sees **zero prior chat**—only its `brief` and the repository. A weak brief causes duplicate edits, missed edge cases, and silent stalls.

Every great brief answers four questions:

1. **Ownership:** Which exact files, directories, or modules does this worker own (and which must it *not* touch)?
2. **Goal & Context:** What problem are we solving, and what interfaces/contracts must be respected?
3. **What "Done" Looks Like:** Concrete acceptance criteria (tests to pass, commands to run, output format).
4. **Who to Tag Next:** Explicitly tell the worker who to `@mention` when finished (e.g., `"Tag @verifier when ready for review, then @coordinator."`).

### Example Brief Comparison

| Weak Brief | Strong Brief |
| :--- | :--- |
| *"Fix the auth bugs."* | *"Own `src/auth/jwt.ts` and `tests/auth.test.ts`. Fix expired-token refresh returning 500 instead of 401. Run `npm test -- auth` and verify 0 failures. Do not edit `src/routes/`. Tag `@verifier` with your diff summary when done."* |

---

## Adversarial Verification Pattern

Never let the same worker that wrote a feature be the sole judge of whether it works. Pair implementation workers with an independent **`@verifier`**:

```text
1. @api (share workspace) implements endpoint + unit tests
       |
       v  (@mention)
2. @verifier checks diff against brief, runs full suite, tests edge cases
       |
       +-- [Fails] --> @verifier tags @api with exact failure & line numbers
       |
       +-- [Passes] -> @verifier tags @coordinator: "Verified, safe to land"
```

### Why Adversarial Verification Works
- **Fresh Context:** `@verifier` has no attachment to shortcuts `@api` took.
- **Cross-Boundary Checks:** `@verifier` catches mismatches between `@api` and `@ui` that neither worker noticed in isolation.
- **No Unchecked Claims:** `@verifier` must run commands and inspect real diffs rather than trusting a worker's summary.
