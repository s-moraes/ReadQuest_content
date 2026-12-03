# Virtual Cloud Networks, Subnets, and Route Tables

Networking is the single most tested domain on the OCI Foundations exam.
Everything starts with the **Virtual Cloud Network (VCN)**.

---

## Virtual Cloud Network (VCN)

A **VCN** is a private, software-defined network you create inside a
specific OCI region, analogous to a traditional data center network. You
define its address space using **CIDR blocks** (e.g., `10.0.0.0/16`) and
can add more CIDR blocks later.

- A VCN is **regional** but its subnets can be **regional or
  AD-specific**, depending on how you configure them.
- You can **peer** VCNs together (within or across regions via **Remote
  Peering Connections**) to let resources communicate privately.

## Subnets

A VCN is divided into one or more **subnets**, each with its own CIDR
block carved out of the VCN's address space, and each associated with a
single route table, security list(s), and DHCP options set.

- **Public subnet** — resources can have public IP addresses and can
  (if routed and secured to do so) be reached from the internet.
- **Private subnet** — resources only get private IP addresses; there is
  no route to/from the internet unless traffic goes through a NAT
  Gateway (outbound only).
- Subnets can be **regional** (spanning all Availability Domains in the
  region — the modern default) or **AD-specific** (tied to one AD).

## Route Tables

A **Route Table** contains rules that determine where traffic leaving a
subnet should go, based on destination CIDR. Each subnet uses exactly one
route table, though the same route table can be shared across subnets.

- A rule pointing `0.0.0.0/0` to an **Internet Gateway** enables outbound
  (and inbound, if allowed) internet access.
- A rule pointing to a **NAT Gateway** allows private-subnet resources
  outbound-only internet access.
- Rules can also target a **Service Gateway** or **Dynamic Routing
  Gateway** for private connectivity to OCI services or on-premises
  networks (see the next lesson).

## Security Lists and Network Security Groups (NSGs)

Two complementary ways to control traffic at the packet level:

- **Security Lists** — a set of ingress/egress rules attached to a
  **subnet**; every resource in that subnet inherits the same rules.
- **Network Security Groups (NSGs)** — a set of ingress/egress rules
  attached directly to specific **VNICs (virtual network interface
  cards)**, independent of subnet boundaries, allowing fine-grained,
  resource-level policies (e.g., "only the load balancer's VNIC may reach
  the database tier's VNICs on port 1521").

> Traffic must be allowed by both the subnet's security list(s) **and**
> any NSGs attached to the relevant VNICs — they are evaluated together,
> not as alternatives.

---

## Key Takeaways

- VCN → Subnets → Route Table is the backbone of OCI networking; each
  subnet has exactly one route table but can have multiple security
  rules applied.
- Public subnets can route to the internet via an Internet Gateway;
  private subnets only get outbound access via a NAT Gateway.
- Security Lists apply per-subnet; NSGs apply per-VNIC — both are
  enforced simultaneously.
