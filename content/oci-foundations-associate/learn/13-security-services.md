# Security Services: Security Zones, Cloud Guard, and Vault

Beyond IAM, OCI provides a layer of purpose-built security services that
detect misconfigurations, enforce guardrails, and protect secrets and
encryption keys.

---

## Oracle Cloud Guard

**Cloud Guard** continuously monitors resources across your tenancy to
detect security misconfigurations and suspicious activity, using
**Detector Recipes** (rules describing what to look for) and
**Responder Recipes** (automated or manual remediation actions).

- Example detections: a publicly accessible Object Storage bucket, an
  overly permissive security list, or unusual IAM API activity.
- Responders can act automatically (e.g., disabling public access) or
  simply alert a human to review.
- Operates at the tenancy level, giving centralized visibility across
  multiple compartments and regions.

## Security Zones

**Security Zones** attach a **Security Zone Recipe** (a set of
security policies) to a compartment, and then **enforce** those policies
by blocking any action that would violate them — for example, preventing
the creation of a VCN subnet with a route to the internet, or preventing
a database from being made publicly accessible.

- The key distinction from Cloud Guard: Security Zones **prevent**
  non-compliant actions outright (preventive control), while Cloud Guard
  primarily **detects and alerts/responds** after the fact (detective
  control).

## Oracle Vault

**Vault** is a managed service for centrally storing and managing:

- **Encryption keys** (symmetric and asymmetric) used to encrypt data
  at rest across OCI services (Block Volumes, Object Storage, databases).
- **Secrets** (passwords, API keys, certificates) that applications need
  at runtime, retrieved securely via API instead of being hard-coded.

Two key protection modes are available:

- **HSM (Hardware Security Module) protection** — keys are generated and
  stored in FIPS 140-2 validated hardware, never leaving the HSM in
  plaintext.
- **Software protection** — a lower-cost option suitable for less
  sensitive workloads.

OCI also supports **Bring Your Own Key (BYOK)** scenarios, letting you
import keys generated outside OCI.

## Web Application Firewall (WAF) and Bastion

- **WAF** inspects and filters HTTP(S) traffic to protect web
  applications from common exploits (e.g., SQL injection, cross-site
  scripting), based on OWASP-aligned and custom rules.
- **Bastion** provides restricted, time-limited, auditable SSH access to
  private resources (like a VM with no public IP) without needing a
  permanently exposed jump host.

---

## Comparing the Core Security Services

| Service | Primary Role |
|---------|--------------|
| Cloud Guard | Detect misconfigurations and threats; respond automatically or alert |
| Security Zones | Prevent non-compliant actions from happening at all |
| Vault | Centralize encryption keys and secrets |
| WAF | Filter malicious HTTP(S) traffic to web apps |
| Bastion | Time-limited, audited access to private hosts |

---

## Key Takeaways

- Cloud Guard is detective (monitor + respond); Security Zones are
  preventive (block non-compliant actions up front).
- Vault centralizes both encryption keys (HSM or software-protected) and
  application secrets.
- Bastion removes the need for a permanent jump host to reach private,
  no-public-IP resources.
