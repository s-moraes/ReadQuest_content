# Designing Swarm Boundaries & Interface Contracts

Even with `share` worktrees, parallel workers can still collide logically if two teams invent incompatible types or both rewrite the same central registry file. Clean **boundary design** prevents merge pain before the first worker spawns.

---

## Three Ways to Partition Work Safely

| Partition Strategy | Example Split | Best For |
| :--- | :--- | :--- |
| **By Module / Package** | `@auth`, `@billing`, `@orders` | Monorepos, microservices, multi-package upgrades |
| **By Architectural Layer** | `@schema` -> `@api` -> `@ui` | Full-stack features with clear contracts |
| **By Read vs. Write** | `@auditor` (`inherit`) + `@patcher` (`share`) | Security audits, incident triage, code reviews |

---

## Protecting Shared Bottleneck Files

Almost every repository has a few "magnet" files that multiple features want to touch:
- Barrel exports (`index.ts`), dependency manifests (`package.json`, `build.gradle`), or global registries (`catalog.json`, `subject.json`).

**Rule:** Never give two parallel `share` workers ownership of the same magnet file. Instead:
1. Assign **one single owner** (for example, `@coordinator` updates the manifest during landing), or
2. Have workers create new isolated files and report their paths on the board so the Coordinator wires them up once at the end.

---

## Contract-First Briefing

When `@api` and `@ui` run in parallel, include the **shared interface contract** (or instruct `@api` to freeze and post the types first) inside both briefs. Contract-first boundaries turn late integration surprises into fast, predictable handoffs.
