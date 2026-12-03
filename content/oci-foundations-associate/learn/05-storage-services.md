# Storage Services: Block, Object, and File Storage

Choosing the right storage type is a core Foundations skill: the exam
loves scenario questions like "a team needs a shared POSIX filesystem
across multiple VMs" and expects you to map that straight to the correct
OCI service.

---

## Block Storage

**Block Volumes** are network-attached storage devices you attach to a
single Compute instance (like a virtual hard disk). They exist
independently of the instance's lifecycle, so you can detach, reattach,
resize, back up, and clone them without losing data.

- Attached over the network using iSCSI or the OCI-paravirtualized
  attachment type.
- **Boot Volumes** are a special case of block storage that hold the
  instance's operating system.
- Supports **volume backups**, **volume groups** (consistent backups
  across multiple volumes), and **cloning**.
- Performance tiers range from "Lower Cost" to "Balanced" to "Higher
  Performance," letting you trade IOPS/throughput for price.

## Object Storage

**Object Storage** stores unstructured data (files, backups, logs,
images, video) as objects inside **buckets**, accessed over HTTP(S) via
REST API — not attached to any single VM, and accessible from anywhere.

- Virtually unlimited capacity; durable and regionally replicated.
- **Storage tiers**:
  - **Standard** — frequently accessed data, millisecond access.
  - **Infrequent Access** — lower storage cost, minimum storage duration,
    retrieval cost; for data accessed less than once a month.
  - **Archive** — lowest cost, but requires a **restore** operation
    (can take hours) before the object can be read again; for long-term
    retention/compliance data rarely (if ever) accessed.
- **Lifecycle policies** can automatically transition objects between
  tiers or delete them after a set time.
- **Pre-Authenticated Requests (PARs)** let you grant temporary,
  credential-free access to a specific bucket or object.

## File Storage

**File Storage Service (FSS)** provides a fully managed, scalable network
file system using the **NFS** protocol, mountable concurrently from
multiple Compute instances (and on-premises hosts over FastConnect/VPN).

- Ideal for workloads that need a **shared, POSIX-compliant file
  system** — e.g., shared home directories, content management systems,
  or application configuration shared across a cluster.
- Scales automatically; you don't pre-provision a fixed size.

---

## Choosing the Right Storage

| Need | Service |
|------|---------|
| OS disk / attached disk for one VM | Block Volume |
| Store and serve large volumes of unstructured files via API/HTTP | Object Storage |
| Shared filesystem mounted by many VMs simultaneously | File Storage (NFS) |
| Cheapest possible long-term archival, rare access | Object Storage — Archive tier |

---

## Key Takeaways

- Block Volumes attach to a single instance like a virtual disk; Object
  Storage is API/HTTP-accessed and not tied to any instance; File Storage
  is a shared NFS filesystem mountable by many instances at once.
- Object Storage has three tiers — Standard, Infrequent Access, and
  Archive — trading cost against retrieval latency.
- Lifecycle policies automate tier transitions and expirations.
