# What Is Cloud Computing?

Cloud computing is the on-demand delivery of compute power, storage,
databases, and other IT resources over the internet, with pay-as-you-go
pricing. Instead of buying and maintaining physical data centers and
servers, you consume these resources as a service from a cloud provider
like Oracle Cloud Infrastructure (OCI).

The OCI Foundations Associate exam expects you to recognize the three
classic **service models** and the main **deployment models** — and to be
able to tell them apart from a short scenario description.

---

## Cloud Service Models

### IaaS — Infrastructure as a Service
You rent the raw building blocks: virtual machines, storage, and
networking. You manage the operating system, middleware, and application;
the provider manages the physical hardware, hypervisor, and facilities.

- Example: an OCI Compute instance running your own Linux image.

### PaaS — Platform as a Service
You get a managed runtime or platform to deploy your application code,
without managing the underlying servers or OS patching.

- Example: Oracle Autonomous Database, OCI Functions, Oracle Integration.

### SaaS — Software as a Service
You consume a complete, ready-to-use application over the internet. You
manage only your data and configuration.

- Example: Oracle Fusion Cloud applications (ERP, HCM, CX).

| Model | You manage | Provider manages |
|-------|-----------|-------------------|
| IaaS  | OS, middleware, apps, data | Hardware, virtualization, network |
| PaaS  | Apps, data | OS, middleware, runtime, hardware |
| SaaS  | Configuration, data | Everything else |

---

## Cloud Deployment Models

- **Public Cloud** — resources are owned and operated by the cloud
  provider and shared across multiple customers (tenants), accessed over
  the public internet. OCI regions are public cloud by default.
- **Private Cloud** — infrastructure dedicated to a single organization,
  often on-premises or in a dedicated facility. Oracle offers this through
  **Dedicated Region** and **Oracle Alloy**.
- **Hybrid Cloud** — a combination of on-premises (or private cloud) and
  public cloud, with workloads and data able to move between the two.
  **Oracle Database@Azure** and **OCI FastConnect** are examples of
  technologies that enable hybrid architectures.
- **Multicloud** — using services from more than one public cloud
  provider at once, often to avoid lock-in or to combine best-of-breed
  services.

---

## Why Organizations Move to the Cloud

- **Elasticity** — scale resources up or down automatically based on
  demand, instead of over-provisioning for peak load.
- **Agility** — provision infrastructure in minutes instead of weeks.
- **CapEx to OpEx shift** — replace large upfront capital expenditure on
  hardware with predictable, usage-based operating expenditure.
- **Global reach** — deploy close to your users by using a provider's
  worldwide regions, without building your own data centers.
- **Reduced undifferentiated heavy lifting** — the provider handles
  power, cooling, physical security, and hardware failures.

---

## Key Takeaways

- IaaS, PaaS, and SaaS differ in **how much of the stack you manage**
  versus how much the provider manages.
- Public, private, hybrid, and multicloud are **deployment models**, not
  service models — don't confuse the two axes.
- Cloud computing trades capital expenditure for operating expenditure
  and adds elasticity that physical data centers cannot match on demand.
