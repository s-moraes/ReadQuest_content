# Migrating a Three-Tier App to OCI

A classic "lift-and-shift-then-improve" scenario: a company runs a
three-tier web application (load balancer → app servers → database) in
an on-premises data center and wants to move it to OCI with minimal
downtime.

---

## Starting Architecture (On-Premises)

- A hardware load balancer distributing traffic across app servers.
- A pool of application VMs running a Java web app.
- A single on-premises Oracle Database instance with nightly backups to
  tape.

## Target OCI Architecture

1. **Networking first**: create a VCN with a public subnet (for the load
   balancer) and a private subnet (for app servers and the database),
   connected via an Internet Gateway and a NAT Gateway respectively.
2. **Compute**: replace the app server pool with a Compute **Instance
   Pool** spread across multiple **Fault Domains**, fronted by an **OCI
   Load Balancer** in the public subnet.
3. **Database**: migrate the on-premises Oracle Database to
   **Autonomous Transaction Processing (ATP)**, using Oracle's **Zero
   Downtime Migration (ZDM)** tooling to replicate data with minimal
   cutover time. ATP replaces the nightly tape backup process with
   automated, continuous backups.
4. **Storage**: application file assets move to **Object Storage**, with
   a **Pre-Authenticated Request** used to let the app upload user
   content without embedding long-lived credentials.
5. **Security**: a Dynamic Group matches the app server instances, and
   an IAM policy grants that dynamic group `use` access to the Object
   Storage bucket and Vault secrets — the application authenticates as
   itself via **Instance Principal**, with no API keys stored on disk.
6. **Hybrid connectivity during cutover**: a **Dynamic Routing Gateway**
   with an **IPSec VPN** connects the new VCN back to the on-premises
   network temporarily, so staff can validate the new environment before
   fully cutting DNS over.
7. **Observability**: Monitoring and Notifications are configured so the
   operations team receives an alarm if load balancer backend health
   checks start failing after cutover.

---

## Why This Matters for the Exam

This single scenario touches almost every domain of the Foundations
exam at once: regions/ADs/fault domains, compute and autoscaling,
storage tiers, VCN/subnets/gateways, load balancing, Autonomous
Database, and IAM. Real exam questions are frequently framed exactly
this way — a short scenario followed by "which service should you use?"
