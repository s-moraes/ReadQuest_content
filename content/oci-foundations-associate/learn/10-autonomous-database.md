# Autonomous Database: Shared, Dedicated, and Workload Types

**Oracle Autonomous Database** is Oracle's flagship PaaS database
offering: a fully managed Oracle Database that automates provisioning,
patching, tuning, scaling, and securing — using machine learning to
reduce (or eliminate) manual database administration tasks.

---

## What "Autonomous" Means

- **Self-driving** — automatic performance tuning, indexing suggestions,
  and resource management without manual DBA intervention.
- **Self-securing** — automatic security patching applied with minimal
  downtime, built-in encryption, and automated threat detection features.
- **Self-repairing** — automated backups and failure detection/recovery,
  with a published high availability SLA.

---

## Deployment Infrastructure: Shared vs. Dedicated

- **Serverless (Shared Infrastructure)** — your database runs on
  infrastructure shared with other tenants (fully isolated at the
  database level), and OCI handles all the scaling and provisioning
  automatically. This is the default, fastest way to get started and
  the option available in the Always Free tier.
- **Dedicated Infrastructure (Exadata Dedicated)** — an entire Exadata
  Cloud infrastructure dedicated exclusively to one customer, offering
  stronger isolation, more configuration control, and a path for
  organizations with strict compliance or consolidation requirements.

---

## Workload Types

Autonomous Database offers workload-specific editions, each tuned for a
different access pattern, while the engine is the same database under
the hood:

- **Autonomous Transaction Processing (ATP)** — optimized for OLTP:
  many short, concurrent read/write transactions (order processing,
  customer-facing apps).
- **Autonomous Data Warehouse (ADW)** — optimized for OLAP: analytical
  queries that scan large volumes of data (reporting, BI dashboards,
  data science).
- **Autonomous JSON Database** — a lower-cost ATP variant focused on
  JSON document workloads, ideal for modern application development.
- **APEX Application Development** — a variant focused on low-code app
  building with Oracle APEX bundled in.

---

## Scaling

Autonomous Database lets you independently scale:

- **OCPU count** — compute capacity, adjustable up or down (including
  automatically, with auto-scaling enabled, up to 3x the base OCPU count
  at no extra charge beyond the base).
- **Storage** — grows independently of compute.

Scaling operations generally require no downtime.

---

## Key Takeaways

- "Autonomous" refers to self-driving, self-securing, self-repairing
  automation — not a separate database engine.
- Shared (serverless) infrastructure is multi-tenant and the default
  starting point (including Always Free); Dedicated gives one customer
  an entire Exadata infrastructure.
- ATP is tuned for transactional workloads, ADW for analytical workloads
  — both can scale OCPU and storage independently, usually without
  downtime.
