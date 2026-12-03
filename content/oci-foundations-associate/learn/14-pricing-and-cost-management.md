# Pricing Models, Cost Management, and Billing

Understanding how OCI charges for resources — and the tools available to
track and control spend — is a core Foundations exam topic, especially
the contrast between OCI's pricing philosophy and typical competitor
pricing.

---

## Pricing Models

- **Pay As You Go (PAYG)** — pay only for resources consumed, billed per
  second for compute and per GB for storage (with no long-term
  commitment), at published on-demand rates.
- **Annual Universal Credits (Monthly Flex)** — commit to a minimum
  annual spend in exchange for a discount versus PAYG rates; the credits
  can be flexibly applied across any OCI service.
- **Bring Your Own License (BYOL)** — apply existing on-premises Oracle
  software licenses (e.g., Oracle Database Enterprise Edition) to OCI
  resources, paying only for the underlying infrastructure instead of
  bundled license costs.

## Notably Free Elements of OCI Pricing

- **Outbound data transfer** — the first 10 TB per month, per tenancy, is
  free (unusually generous compared to many competitors, who typically
  charge from the first GB).
- **Always Free resources** — a permanent set of resources at zero cost
  (see the "Getting Started" lesson).
- **No charge for inbound data transfer** or for the OCI Console, IAM,
  and most management/governance tooling.

## Cost Estimation and Management Tools

- **Cost Estimator** — a public, pre-login tool to model the monthly
  cost of a proposed architecture before provisioning anything.
- **Cost Analysis** — a Console dashboard (post-login) to visualize
  actual historical spend, filterable by compartment, tag, or service.
- **Budgets** — set a spending threshold against a compartment (or the
  whole tenancy) and receive alerts as actual or forecasted spend
  approaches or exceeds it.
- **Usage Reports** — detailed, downloadable CSV reports of resource
  consumption, useful for chargeback/showback across teams.
- **Cost-tracking tags** — attach tags to resources specifically so they
  can be grouped and filtered in Cost Analysis and Usage Reports.

## Support Models

OCI offers tiered support plans (names and specifics can evolve, but the
underlying concept is consistently tested):

- A **free/basic tier** included with every account for infrastructure
  issues.
- **Premier Support** bundled with Oracle Cloud subscriptions, extending
  coverage to many Oracle products beyond just infrastructure.
- Enhanced paid tiers add faster response-time SLAs and more proactive
  account management for mission-critical workloads.

---

## Key Takeaways

- PAYG bills per-second/per-GB with no commitment; Annual Universal
  Credits trade a yearly spend commitment for a discount; BYOL reuses
  existing Oracle licenses.
- OCI includes 10 TB/month of free outbound data transfer — a
  frequently-tested differentiator versus other providers.
- Cost Estimator models costs before you provision; Cost Analysis and
  Budgets track and alert on actual/forecasted spend after the fact.
