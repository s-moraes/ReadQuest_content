# Model Selection & Cost Tiering Across the Swarm

Every member of an Antigravity Swarm is pinned to a model when spawned. Choosing the right model mix—and knowing how to switch mid-flight—balances reasoning depth, speed, and quota usage.

---

## Discovering Available Models (`action: "models"`)

The `swarm` tool's `models` action lets the Coordinator inspect which models are available to pin:

- **`action: "models"`:** Returns the recommended set of models.
- **`action: "models", all: true`:** Lists every model that `add` and `model` accept.
- **Default behavior:** If `model` is omitted on `add`, the worker runs on the **Coordinator's own model**.

---

## Matching Model Tiers to Swarm Roles

| Swarm Role | Recommended Tier | Why |
| :--- | :--- | :--- |
| **Coordinator** | High-reasoning model | Needs strong planning, decomposition, and conflict resolution |
| **Adversarial Verifier** | High-reasoning model | Must spot subtle edge cases, regressions, and spec gaps |
| **Complex Feature Author** | Coordinator's model (default) | Needs solid architecture and multi-file coding accuracy |
| **Sharded Mechanical Worker** | Faster / lighter model (when asked) | Ideal for repetitive lint fixes, doc updates, or boilerplate |

Unless the user explicitly asks for a different model, leaving `model` unset so workers inherit your active model is the safest default.

---

## Adapting to Quota or Capacity Limits

If a worker (or the Coordinator itself) hits a rate limit or quota cap mid-task:

1. Ensure the target worker is in `waiting` (or target the Coordinator by name/omitting `name`).
2. Call `swarm` with `action: "model"`, passing the new `model` and explaining the reason.
3. The agent preserves its full conversation history and resumes any unfinished work on the new model.
