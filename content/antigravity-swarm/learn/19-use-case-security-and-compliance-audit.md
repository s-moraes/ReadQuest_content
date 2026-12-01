# Use Case 4: Cross-Repo Security & Compliance Remediation

## Problem Scenario
Before a release freeze, you must audit **all REST controllers and background workers** for missing tenant-isolation checks (IDOR) and patch every vulnerable endpoint with regression tests.

---

## Why Common Solutions Fail
- **Static Linters / SAST Alone:** Flag syntactic patterns but miss business-logic authorization gaps (such as trusting a `tenantId` from a request body instead of the JWT claim).
- **Single-Agent Audit + Patch:** Reviewing 40+ endpoints in one session causes fatigue—late files get skimmed, and the same agent that wrote a quick patch rarely tries hard enough to bypass it.

---

## Why `/swarm` Is Applicable
- **Separation of Duties:** Auditors map real exploit paths, patchers fix them in isolated `share` worktrees, and an adversarial `@verifier` actively tries to construct bypass payloads.
- **Scoped Sharding:** Splitting endpoints by domain (`@sec-orders`, `@sec-users`, `@sec-admin`) keeps every worker's context sharp and thorough.
- **Audit Trail:** The Shared Board preserves a transparent log of every finding, patch, and verification check.

---

## How to Apply `/swarm`
1. **Audit & Remediate (`share`):** Shard domain controllers across `@sec-1..@sec-3` with strict file ownership and a requirement to add an unauthorized-tenant test case for every fix.
2. **Adversarial Review (`@verifier`):** Instruct `@verifier` to challenge each patch—checking if alternate routes, batch endpoints, or GraphQL resolvers still expose cross-tenant data.
3. **Land & Clean Up:** Merge verified `share` worktrees, run the full security test suite, and `kill` all workers.
