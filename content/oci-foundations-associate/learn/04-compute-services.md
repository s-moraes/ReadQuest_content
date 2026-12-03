# Compute Services: VMs, Bare Metal, Autoscaling, and Containers

OCI Compute lets you provision processing power in several shapes,
depending on how much isolation, control, and flexibility a workload
needs.

---

## Virtual Machines (VMs)

A **VM instance** is an independent compute environment running on top of
a physical, shared server (the hypervisor layer handles isolation between
tenants). This is the most common and cost-effective compute option.

- **Standard shapes**: general-purpose VMs with a balance of CPU, memory,
  and network bandwidth.
- **Flexible shapes (e.g., VM.Standard.E4.Flex)**: let you independently
  choose the number of OCPUs and the amount of memory, instead of picking
  from a fixed list — you pay only for what you configure.
- VMs can run on **AMD**, **Intel**, or **Ampere (Arm-based)** processors.

## Bare Metal Instances

A **Bare Metal instance** gives you an entire physical server with no
hypervisor and no other tenants — full access to all its cores, memory,
and network bandwidth.

- Used for workloads with strict performance, compliance, or licensing
  requirements (e.g., some databases, specialized workloads needing
  direct hardware access).
- More expensive and less flexible to resize than VMs.

## Dedicated Virtual Host

A **Dedicated Virtual Host** lets you run multiple VM instances on
physical hardware dedicated to your tenancy only — combining VM
flexibility with the host-level isolation and bring-your-own-license
benefits of Bare Metal.

| Option | Isolation | Flexibility | Typical use |
|--------|-----------|-------------|-------------|
| VM | Shared hypervisor | High (flex shapes) | General-purpose workloads |
| Bare Metal | Dedicated physical server | Low | High performance, licensing, compliance |
| Dedicated Virtual Host | Dedicated host, VM-level flexibility | Medium-High | BYOL, isolation + flexibility |

---

## Autoscaling

OCI **Instance Pools** combined with an **Autoscaling configuration** let
you automatically add or remove instances based on:

- **Performance-based autoscaling** — metrics like CPU or memory
  utilization crossing a threshold.
- **Schedule-based autoscaling** — predictable time-based patterns (e.g.,
  scale up every weekday morning).

Autoscaling improves both cost efficiency (don't pay for idle capacity)
and resilience (automatically replace unhealthy instances in the pool).

---

## Container Instances and Related Services

- **Container Instances** run containers directly, without managing the
  underlying VM or a full Kubernetes cluster — ideal for simple,
  serverless-style container workloads.
- Deeper container orchestration (Kubernetes) and event-driven serverless
  functions are covered in the next lesson.

---

## Key Takeaways

- VMs balance cost and flexibility; Bare Metal gives full dedicated
  hardware; Dedicated Virtual Host sits in between.
- Flexible shapes let you size OCPUs and memory independently instead of
  choosing a fixed shape.
- Autoscaling can react to real-time metrics or follow a fixed schedule.
