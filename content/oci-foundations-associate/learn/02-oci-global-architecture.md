# OCI Global Architecture: Regions, ADs, and Fault Domains

Oracle Cloud Infrastructure is organized as a set of independent **regions**
scattered across the globe. Understanding how OCI structures its physical
footprint — and how that structure protects you from failure — is one of
the most heavily tested areas of the Foundations exam.

---

## Regions

A **region** is a localized geographic area (e.g., `us-ashburn-1`,
`sa-saopaulo-1`, `uk-london-1`) that contains one or more data centers.
Regions are completely independent of each other: resources do not
automatically replicate across regions, and most OCI resources (compute
instances, VCNs, block volumes) are region-specific.

- You choose a **home region** when your tenancy (your OCI account) is
  created — this is where IAM resources like users and groups live.
- You can subscribe your tenancy to additional regions to deploy
  resources closer to your users or to meet data-residency requirements.
- Choosing the right region matters for **latency**, **data sovereignty
  and compliance**, and **pricing** (prices can vary slightly by region).

---

## Availability Domains (ADs)

Inside most regions, OCI organizes data centers into **Availability
Domains** — one or more isolated, independent data centers within a
region. ADs within a region are connected by a low-latency, high-bandwidth
network, but each AD has its own independent power, cooling, and internal
network, so a failure in one AD is extremely unlikely to affect another.

- Most OCI commercial regions have **three Availability Domains**.
- Some newer or smaller regions are **single-AD regions** — in those,
  OCI relies on Fault Domains (below) for fault tolerance instead.
- Spreading resources across multiple ADs protects against large-scale
  outages (e.g., losing an entire data center).

---

## Fault Domains

Within a single Availability Domain, OCI further groups hardware into
**Fault Domains** — logical groupings that do not share single points of
failure such as a physical server rack, top-of-rack network switch, or
power distribution unit.

- Every AD has **three Fault Domains**.
- Placing instances in different Fault Domains protects against
  **localized hardware failures** without the extra network latency of
  crossing Availability Domains.
- This is the recommended pattern for single-AD regions, where
  cross-AD redundancy isn't available.

```text
Region (e.g., us-ashburn-1)
└── Availability Domain 1
    ├── Fault Domain 1
    ├── Fault Domain 2
    └── Fault Domain 3
└── Availability Domain 2
    └── ...
└── Availability Domain 3
    └── ...
```

---

## Putting It Together: High Availability Design

| Goal | Strategy |
|------|----------|
| Survive a rack/power failure | Spread instances across Fault Domains |
| Survive a full data center outage | Spread instances across Availability Domains |
| Survive a regional outage / meet DR requirements | Replicate to a second region |

A well-architected OCI workload typically combines all three: multiple
instances across Fault Domains within an AD, replicated across ADs where
available, with a documented disaster-recovery plan for a second region.

---

## Key Takeaways

- **Region** → independent geography; **Availability Domain** → isolated
  data center within a region; **Fault Domain** → isolated hardware
  grouping within an AD.
- Most regions have 3 ADs and every AD has 3 Fault Domains.
- Single-AD regions rely on Fault Domains as their primary tool for fault
  tolerance.
