# Use Case 1: Full-Stack Feature Delivery (API + UI + E2E)

## Problem Scenario
You need to ship a complete feature—such as **Webhook Subscriptions**—spanning database migrations, REST/GraphQL endpoints, a React/mobile settings UI, and end-to-end tests across three directories (`backend/`, `frontend/`, `e2e/`).

---

## Why Common Solutions Fail
- **Single Agent:** Reading backend models, frontend state stores, and E2E fixtures in one context window causes context rot and slow serial execution.
- **Blind Parallel Subagents (`invoke_subagent`):** If `@api` and `@ui` cannot talk directly, any last-minute field rename in the API forces the Coordinator to act as a manual relay, creating contract drift.
- **Deterministic Workflows (`run_workflow`):** Feature work requires dynamic back-and-forth when edge cases surface during implementation, not a rigid static script.

---

## Why `/swarm` Is Applicable
- **Isolated Parallel Writes:** `@api` and `@ui` work simultaneously in `share` workspaces without file or build-cache collisions.
- **Direct Peer Handoffs:** `@api` posts the finalized response schema directly to `@ui` on the Shared Board.
- **Unbiased Integration Gate:** `@verifier` tests the combined contract and catches type mismatches neither author noticed alone.

---

## How to Apply `/swarm`
1. **Spawn the Team:**
   - `@api` (`workspace: "share"`): Owns `backend/`. Implements migration, endpoint, and unit tests. Tags `@ui` with the finalized payload types.
   - `@ui` (`workspace: "share"`): Owns `frontend/`. Builds components against the contract and updates when `@api` posts types.
   - `@verifier` (`workspace: "inherit"`): Owns `e2e/`. Runs integration checks once both tag it.
2. **Coordinate on the Board:** Let `@api -> @ui -> @verifier` flow directly without Coordinator micromanagement.
3. **Land & Teardown:** Merge `@api` then `@ui` into the main working copy, run the full E2E suite once, and `kill` all workers.
