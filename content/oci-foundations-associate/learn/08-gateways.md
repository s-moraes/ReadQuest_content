# Gateways: Internet, NAT, Service, and Dynamic Routing

A VCN is isolated by default. **Gateways** are the components you attach
to a VCN and reference from route tables to control exactly how — and
whether — traffic flows in and out.

---

## Internet Gateway (IGW)

Provides a path for traffic between a VCN and the public internet.

- Required for any subnet that needs resources with public IP addresses
  to be reachable from (or reach out to) the internet directly.
- You must both attach the IGW to the VCN **and** add a route table rule
  pointing `0.0.0.0/0` (or a narrower range) to it.

## NAT Gateway

Allows resources in a **private subnet** (no public IPs) to initiate
**outbound-only** connections to the internet — for example, to download
OS patches — without being reachable from the outside.

- One-way by design: inbound connections from the internet cannot be
  initiated through a NAT Gateway.

## Service Gateway

Provides a private path from a VCN to certain OCI public services (most
notably **Object Storage** and the OCI **Container Registry**) **without
traversing the public internet** and without needing public IP addresses
or a NAT Gateway.

- Traffic stays entirely on the Oracle network backbone.
- Commonly paired with private subnets that still need to reach Object
  Storage (e.g., for backups or application assets).

## Dynamic Routing Gateway (DRG)

A virtual router that provides a path for private network traffic between
a VCN and destinations **outside** that VCN's region-local scope:

- **On-premises networks**, via:
  - **IPSec VPN Connect** — encrypted tunnels over the public internet.
  - **FastConnect** — a private, dedicated physical network connection
    between your data center and OCI, for higher bandwidth and more
    consistent latency than a VPN.
- **Other VCNs**, including across regions, via **Remote Peering
  Connections (RPCs)** attached to each VCN's DRG.

## Local Peering Gateway (LPG)

Enables private connectivity between **two VCNs in the same region**
without a DRG — simpler to set up than DRG-based peering when both VCNs
are regional and don't need to reach on-premises networks.

---

## Picking the Right Gateway

| Requirement | Gateway |
|--------------|---------|
| Public subnet ⇄ internet | Internet Gateway |
| Private subnet → internet (outbound only) | NAT Gateway |
| Private subnet → Object Storage/OCIR, no internet | Service Gateway |
| VCN ⇄ on-premises data center | Dynamic Routing Gateway (VPN or FastConnect) |
| VCN ⇄ VCN, same region | Local Peering Gateway |
| VCN ⇄ VCN, cross-region | DRG + Remote Peering Connection |

---

## Key Takeaways

- Internet Gateway = two-way public internet; NAT Gateway = outbound-only
  for private subnets.
- Service Gateway reaches select OCI public services privately, without
  touching the internet or needing a NAT Gateway.
- DRG is the hub for on-premises (VPN/FastConnect) and cross-region VCN
  connectivity; LPG is the simpler option for same-region VCN peering.
