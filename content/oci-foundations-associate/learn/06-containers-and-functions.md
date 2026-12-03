# Containers and Functions: OKE and OCI Functions

Beyond raw VMs and Bare Metal, OCI offers managed platforms for teams
that build with containers or want a fully serverless execution model.

---

## Oracle Container Engine for Kubernetes (OKE)

**OKE** is a managed Kubernetes service: Oracle operates the Kubernetes
**control plane** (API server, etcd, scheduler) for you, while you manage
**worker nodes** that run your containerized workloads.

- **Basic Clusters** — free control plane, suitable for dev/test and
  smaller production workloads.
- **Enhanced Clusters** — paid tier with additional features such as
  workload identity, cluster add-ons management, and a longer support
  window for Kubernetes versions.
- Worker nodes can run as:
  - **Managed nodes** — regular Compute VM or Bare Metal instances you
    still patch and manage.
  - **Virtual nodes** — serverless, Oracle-managed compute where you
    don't manage the underlying node at all.
- Integrates with **Container Registry (OCIR)** for storing and pulling
  container images.

## OCI Registry (OCIR)

A private Docker-compatible **container image registry**, integrated
with IAM for access control, used to store images consumed by OKE,
Container Instances, or any Docker-compatible runtime.

## OCI Functions

**OCI Functions** is a fully serverless **Functions-as-a-Service (FaaS)**
platform, built on the open-source **Fn Project**. You deploy individual
functions (packaged as container images) that run only in response to
events, and you are billed only for the compute time actually consumed.

- No infrastructure to provision or manage — scaling to zero and back up
  is automatic.
- Commonly triggered by **Events Service** rules (e.g., a new Object
  Storage upload), **API Gateway** calls, or direct invocation.
- Good fit for short-lived, event-driven tasks: image thumbnailing,
  data validation, lightweight APIs, automation glue code.

---

## Choosing Between Them

| Need | Service |
|------|---------|
| Full control over a Kubernetes cluster for microservices | OKE |
| Run a single container without managing a VM or cluster | Container Instances |
| Event-driven, short-lived code with zero idle cost | OCI Functions |
| Store and version container images privately | OCIR |

---

## Key Takeaways

- OKE manages the Kubernetes control plane; you choose managed or
  virtual (serverless) worker nodes.
- OCI Functions is serverless FaaS built on the Fn Project — pay only
  when a function actually executes.
- OCIR is the private registry used across OKE, Functions, and Container
  Instances.
