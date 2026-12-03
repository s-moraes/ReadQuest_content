# Always Free Tier: What's Really Free

"Free cloud tier" is a phrase that usually comes with an asterisk. OCI's
**Always Free** tier is unusual in that the resources genuinely don't
expire — but it's worth understanding exactly why Oracle offers it and
where the boundaries sit.

---

## Why It Exists

Oracle Cloud launched years after AWS and Azure, entering a market where
developers already had default platforms of choice. A time-limited free
trial (common across every provider) does little to change long-term
habits — once the trial ends, the natural path is to keep using whatever
you already started with. Oracle's bet with Always Free was different:
remove the expiration entirely, so a student, hobbyist, or startup
founder can run small production-grade workloads indefinitely at zero
cost, with the hope that familiarity converts into larger paid usage
later as needs grow.

## What You Actually Get

The specific shapes and quotas have shifted since launch, but the
categories have stayed consistent:

- Always-on compute (originally AMD micro VMs, later expanded to include
  Arm-based Ampere A1 compute with a meaningful free OCPU/memory
  allowance — enough to comfortably run a small Kubernetes cluster).
- A always-free Autonomous Database instance (full ATP/ADW features at a
  capped OCPU/storage size).
- Small but real allotments of Block Volume, Object Storage, and Archive
  Storage.
- A flat-rate Load Balancer and a monthly outbound data transfer
  allowance layered on top of OCI's broader 10 TB/month free egress.

## The Boundary to Watch

Always Free resources are capped in *size*, not in *time*. This is the
opposite failure mode from most "free tier" offers:

- A typical competitor free tier: generous size, hard expiration date.
- OCI Always Free: modest size, no expiration.

This distinction matters in real projects and on the exam alike: a
question describing a workload that's been "running happily for two
years at no cost" is describing Always Free behavior, not a trial.

---

## Practical Tip

Because Always Free quotas are tenant-wide (not per-resource), it's easy
to accidentally exceed them while experimenting — e.g., by creating a
second Autonomous Database instance. OCI will simply start billing for
the overage at standard rates rather than blocking the action, so it's
worth checking the Cost Analysis dashboard periodically even on an
Always Free tenancy.
