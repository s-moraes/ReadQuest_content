## Q1
In OCI IAM, policies follow which access model?

### Option A
Additive-only "allow" statements; anything not explicitly allowed is
implicitly denied. [CORRECT]

### Option B
Explicit "allow" and "deny" statements, evaluated by priority order.

### Option C
Everything is allowed by default unless explicitly denied.

### Option D
Access is determined solely by network location, not by policy
statements.

### Explanation
OCI IAM policies are purely additive — there is no explicit "deny" rule.
Access is the union of everything granted by applicable policies, and
anything not explicitly granted is implicitly denied.

===

## Q2
What is the main difference between Oracle Cloud Guard and Security
Zones?

### Option A
Cloud Guard detects and responds to issues after they occur; Security
Zones proactively prevent non-compliant actions from happening at all. [CORRECT]

### Option B
Security Zones only work with Object Storage; Cloud Guard only works with
Compute.

### Option C
Cloud Guard and Security Zones are two names for the same service.

### Option D
Security Zones require IAM to be disabled.

### Explanation
Cloud Guard is a detective control — it monitors and can respond to
issues after they occur. Security Zones are a preventive control — they
block actions that would violate an attached Security Zone Recipe before
they ever happen.

===

## Q3
Which OCI service is responsible for centrally managing encryption keys
and application secrets, with optional HSM-backed protection?

### Option A
Bastion

### Option B
Vault [CORRECT]

### Option C
Web Application Firewall (WAF)

### Option D
Dynamic Group

### Explanation
Vault centrally stores and manages encryption keys and secrets, with an
option for Hardware Security Module (HSM) protection for the highest
level of key security.

===

## Q4
A Compute instance needs to call other OCI APIs (e.g., to read from
Object Storage) without storing long-lived API keys on disk. Which
combination of IAM features enables this?

### Option A
A regular IAM user with a password

### Option B
A Dynamic Group matching the instance, combined with Instance Principal
authentication [CORRECT]

### Option C
Federation with an external identity provider only

### Option D
A Security Zone Recipe

### Explanation
A Dynamic Group groups the Compute instance as a resource (via matching
rules), and a policy grants that dynamic group access. The instance then
authenticates as itself using Instance Principal authentication, with no
embedded long-lived credentials required.
