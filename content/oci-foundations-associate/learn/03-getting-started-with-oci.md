# Getting Started with OCI: Console, CLI, SDKs, and Free Tier

Before diving into individual services, you need to know **how** people
and systems actually interact with Oracle Cloud Infrastructure, and what
the **Always Free** tier offers for hands-on practice.

---

## Ways to Interact with OCI

### OCI Console
A browser-based graphical interface for managing every OCI resource —
creating compute instances, configuring networks, reviewing bills, and
more. It's the natural starting point for learning the platform.

### OCI CLI (Command Line Interface)
A command-line tool built on top of the OCI SDK for Python, letting you
script and automate resource management (`oci compute instance launch ...`).
Useful for repeatable operations and integrating OCI into shell scripts.

### SDKs (Software Development Kits)
Libraries for languages such as Java, Python, Go, .NET, and TypeScript
that let developers call OCI APIs directly from application code.

### REST APIs
Every OCI operation is ultimately backed by a REST API, secured with
request signing using API keys. The Console, CLI, and SDKs are all clients
of this same API surface.

### Terraform / OCI Resource Manager
Infrastructure-as-code support through a dedicated Terraform provider,
and **OCI Resource Manager**, a managed Terraform service for storing
state and running plans/applies directly within OCI.

---

## Tenancy, Compartments, and Accounts

- A **tenancy** is the root container for all of an organization's OCI
  resources — created when you sign up, tied to a home region.
- Every resource lives inside a **compartment**, a logical grouping used
  to organize and isolate resources for access control and billing
  (covered in depth in the Identity lesson later in this path).

---

## The Always Free Tier

OCI offers a combination of **free trial credits** and an **Always Free**
tier of services that never expire, making it possible to study for this
exam hands-on without spending money:

- **Free Trial**: a limited amount of credit (commonly advertised as
  around US$300) valid for a limited time (commonly 30 days) to try paid
  services.
- **Always Free resources** — available for the life of the account,
  independent of the trial, including (subject to change by Oracle):
  - 2 AMD-based Compute VMs (micro shapes) or equivalent Arm-based
    (Ampere A1) compute, up to certain OCPU/memory limits.
  - 2 Block Volumes with a combined amount of free storage.
  - 1 Autonomous Database (Always Free) instance.
  - 10 GB Object Storage, Archive Storage, and other small allotments.
  - A flat-rate Load Balancer and outbound data transfer allowance.

> Exact quantities and shapes change over time — the exam tests that you
> know the **concept** of Always Free (permanent, no-cost resources
> distinct from the time-limited trial), not exact numeric limits.

---

## Key Takeaways

- Console, CLI, SDKs, REST APIs, and Terraform/Resource Manager are all
  different ways to reach the same underlying OCI APIs.
- A tenancy is your organization's root account; compartments organize
  resources within it.
- **Free Trial** = time-limited credit; **Always Free** = permanent,
  no-cost resource tier — know the distinction, not the exact numbers.
