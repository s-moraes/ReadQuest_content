# Identity and Access Management: Users, Groups, Policies, Compartments

**Identity and Access Management (IAM)** controls who can do what to
which resources in your tenancy. This is consistently one of the
heaviest-weighted domains on the Foundations exam.

---

## Compartments

A **compartment** is a logical container used to organize, isolate, and
control access to OCI resources. Every resource belongs to exactly one
compartment.

- The **root compartment** is created automatically with your tenancy;
  all other compartments are children (directly or nested) of it.
- Compartments are primarily an **access-control and organizational**
  boundary — not a networking or physical boundary. Resources in
  different compartments can still be in the same VCN, for example.
- Common strategies: one compartment per project, per environment
  (dev/test/prod), or per business unit/department.
- Deleting a compartment requires it (and any nested compartments) to be
  empty first.

## Users and Groups

- A **user** (an `IAM user` or **Federated user** from an external
  identity provider) represents a person or system calling OCI APIs.
- A **group** is a collection of users who should share the same
  access level — you attach policies to groups, not directly to
  individual users, to keep access manageable at scale.
- The very first user created in a tenancy is granted broad
  administrative rights.

## Policies

A **policy** is a human-readable statement that grants a group a specific
level of access to resources within a compartment. The basic grammar is:

```text
Allow group <group-name> to <verb> <resource-type> in compartment <compartment-name>
```

- **Verbs** (from least to most access): `inspect`, `read`, `use`,
  `manage`.
- Example: `Allow group NetworkAdmins to manage virtual-network-family
  in compartment Networking`
- Policies are **additive only** — OCI IAM has no explicit "deny" rule;
  access is granted by the union of all applicable policies, and
  anything not explicitly allowed is implicitly denied.
- Policies attached in a parent compartment are automatically inherited
  by child compartments, unless scoped more narrowly.

## Dynamic Groups and Instance Principals

- A **Dynamic Group** groups OCI *resources* (most commonly Compute
  instances) using matching rules, instead of grouping human users.
- Combined with policies, this lets an application running **on** a
  Compute instance call other OCI APIs securely — using **Instance
  Principal** authentication — without embedding long-lived API keys in
  the instance.

## Federation and Multi-Factor Authentication

- OCI IAM supports **federation** with external identity providers
  (Microsoft Active Directory, Okta, and other SAML 2.0 / OpenID
  Connect-compatible providers) through **OCI IAM Identity Domains**.
- **Multi-Factor Authentication (MFA)** can be enforced for IAM users to
  add a second verification factor beyond the password.

---

## Key Takeaways

- Compartments organize and scope access to resources; they are an
  access-control boundary, not a network boundary.
- Policies are always additive ("allow" only) — there is no explicit
  deny; unlisted access is implicitly denied.
- Dynamic Groups + Instance Principals let workloads authenticate as
  themselves, avoiding embedded long-lived credentials.
