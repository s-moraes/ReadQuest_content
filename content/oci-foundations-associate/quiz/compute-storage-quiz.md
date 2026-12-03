## Q1
A financial services customer needs full dedicated access to an entire
physical server's CPU and memory for licensing and compliance reasons,
with no hypervisor-level sharing with other tenants. Which Compute option
fits best?

### Option A
VM.Standard flexible shape

### Option B
Bare Metal instance [CORRECT]

### Option C
Container Instance

### Option D
Autoscaling instance pool

### Explanation
Bare Metal instances provide an entire dedicated physical server with no
hypervisor and no co-tenants, which is exactly what strict licensing or
compliance isolation requirements call for.

===

## Q2
Which storage service provides a shared, POSIX-compliant network file
system that can be mounted concurrently by multiple Compute instances?

### Option A
Block Volume

### Option B
Object Storage

### Option C
File Storage Service [CORRECT]

### Option D
Archive Storage

### Explanation
File Storage Service (FSS) uses the NFS protocol to provide a shared
filesystem mountable by many instances simultaneously. Block Volumes
attach to a single instance; Object Storage is accessed via HTTP/API, not
as a mounted filesystem.

===

## Q3
A company has large volumes of compliance data that must be retained for
7 years and is almost never accessed. Which Object Storage tier
minimizes cost for this use case?

### Option A
Standard

### Option B
Infrequent Access

### Option C
Archive [CORRECT]

### Option D
Block Storage — Higher Performance

### Explanation
The Archive tier offers the lowest storage cost for data rarely accessed,
at the expense of requiring a restore operation (which can take hours)
before the object becomes readable again — an acceptable trade-off for
long-term compliance retention.

===

## Q4
Which OCI service lets you run individual functions that execute only in
response to events, scaling to zero when idle, without provisioning any
servers?

### Option A
Oracle Container Engine for Kubernetes (OKE)

### Option B
Container Instances

### Option C
OCI Functions [CORRECT]

### Option D
Dedicated Virtual Host

### Explanation
OCI Functions is a serverless Functions-as-a-Service platform built on
the Fn Project — it scales to zero automatically and bills only for
actual execution time, unlike OKE or Container Instances, which still
involve running compute continuously.
