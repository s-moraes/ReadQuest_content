# Database Services Overview: DB Systems, Exadata, and MySQL HeatWave

Beyond Autonomous Database, OCI offers several database deployment
options for teams that want (or need) more direct control over the
database engine and infrastructure.

---

## Base Database Service (DB Systems)

The **Base Database Service** lets you run traditional Oracle Database
(Standard Edition or Enterprise Edition) on OCI-managed VM or Bare Metal
infrastructure, with you retaining control over database configuration.

- Supports **Oracle Data Guard** for disaster recovery and **Real
  Application Clusters (RAC)** for high availability on applicable
  shapes.
- Good fit for teams migrating existing on-premises Oracle Database
  workloads without re-architecting to Autonomous Database.

## Exadata Database Service

Runs Oracle Database on **Exadata** infrastructure — Oracle's purpose
built database machine, combining compute and storage servers with
smart-scan technology that pushes query processing down into storage.

- Available as **Exadata Cloud Service** (Oracle-managed Exadata
  hardware, customer-managed database) and as the dedicated
  infrastructure layer underneath **Autonomous Database Dedicated**.
- Targets the most demanding, performance-critical Oracle Database
  workloads (large-scale OLTP and consolidation).

## MySQL HeatWave

**MySQL HeatWave** is Oracle's fully managed MySQL Database service,
enhanced with the **HeatWave** in-memory query accelerator.

- Runs standard MySQL for transactional (OLTP) workloads.
- The HeatWave engine adds an in-memory, massively parallel query
  processing layer that accelerates analytics **directly on the same
  MySQL data**, removing the need to ETL data into a separate
  analytics/data-warehouse system.
- Also offers **HeatWave Lakehouse** (query data directly in Object
  Storage) and **MySQL Autopilot** (machine-learning-driven automation
  for provisioning, scaling, and query optimization).

## NoSQL Database Service

A fully managed, schema-flexible key-value and document database for
applications needing single-digit-millisecond response times at any
scale, with on-demand or provisioned throughput capacity modes.

---

## Choosing a Database Service

| Need | Service |
|------|---------|
| Minimal-ops Oracle Database, OLTP or analytics | Autonomous Database (ATP/ADW) |
| Full control over an existing on-premises-style Oracle Database | Base Database Service (DB Systems) |
| Extreme performance / consolidation on Oracle's purpose-built hardware | Exadata Database Service |
| Managed MySQL with built-in real-time analytics | MySQL HeatWave |
| Schema-flexible NoSQL at massive scale | NoSQL Database Service |

---

## Key Takeaways

- Base Database Service gives you a managed VM/Bare Metal running Oracle
  Database with full configuration control — the migration-friendly
  option.
- Exadata Database Service runs on Oracle's dedicated database hardware,
  used standalone or underneath Autonomous Database Dedicated.
- MySQL HeatWave adds a built-in analytics accelerator to managed MySQL,
  avoiding a separate ETL pipeline to a data warehouse.
