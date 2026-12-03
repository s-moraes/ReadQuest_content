## Q1
A company wants to consume a complete, ready-to-use email and
collaboration suite over the internet, managing only user accounts and
data, with no application code to deploy. Which cloud service model are
they using?

### Option A
IaaS

### Option B
PaaS

### Option C
SaaS [CORRECT]

### Option D
Hybrid Cloud

### Explanation
SaaS delivers a complete application ready to consume; the customer
manages only configuration and data. IaaS and PaaS both require the
customer to manage more of the stack (OS/middleware or application code).

===

## Q2
Which statement about OCI regions is accurate?

### Option A
All OCI resources automatically replicate to every subscribed region.

### Option B
A tenancy's home region is where IAM resources such as users and groups
reside. [CORRECT]

### Option C
A tenancy can only ever be subscribed to a single region.

### Option D
Regions share a single, global route table by default.

### Explanation
The home region, set when the tenancy is created, is where IAM resources
live. Resources do not automatically replicate across regions, and a
tenancy can subscribe to multiple regions.

===

## Q3
How many Fault Domains does a typical Availability Domain contain?

### Option A
1

### Option B
2

### Option C
3 [CORRECT]

### Option D
6

### Explanation
Each Availability Domain contains exactly three Fault Domains, each
avoiding shared single points of failure like power or a top-of-rack
switch.

===

## Q4
A single-AD region has no second Availability Domain to spread resources
across. What should an architect rely on instead to protect against
localized hardware failure?

### Option A
Fault Domains within the single AD [CORRECT]

### Option B
A second tenancy in the same region

### Option C
Object Storage replication

### Option D
A Network Security Group

### Explanation
In single-AD regions, Fault Domains are the primary tool for isolating
workloads from shared hardware failures such as a rack or power unit,
since cross-AD redundancy isn't available.

===

## Q5
Which of these is an example of an "Always Free" OCI resource, as opposed
to a time-limited Free Trial resource?

### Option A
US$300 of trial credit valid for 30 days

### Option B
A permanently available Autonomous Database (Always Free) instance [CORRECT]

### Option C
A one-time discount on Annual Universal Credits

### Option D
A temporary promotional Bare Metal instance

### Explanation
Always Free resources, including a capped-size Autonomous Database
instance, remain available indefinitely at no cost, distinct from the
time-limited Free Trial credit.

===

## Q6
Which tool lets you estimate the monthly cost of a proposed OCI
architecture before provisioning any resources?

### Option A
Cost Analysis

### Option B
Budgets

### Option C
Cost Estimator [CORRECT]

### Option D
Usage Reports

### Explanation
The Cost Estimator is a pre-login, public tool for modeling projected
costs before anything is created. Cost Analysis and Usage Reports report
on actual historical spend; Budgets alert on spend thresholds.

===

## Q7
Which Compute option gives independent control over the number of OCPUs
and the amount of memory, instead of choosing from a fixed list of sizes?

### Option A
A fixed VM.Standard shape

### Option B
A flexible shape (e.g., VM.Standard.E4.Flex) [CORRECT]

### Option C
A Bare Metal instance only

### Option D
A Dedicated Virtual Host only

### Explanation
Flexible shapes let you independently size OCPUs and memory, paying only
for the configuration you choose, unlike fixed shapes which come in
preset combinations.

===

## Q8
A team needs to run multiple VM instances on physical hardware reserved
exclusively for their tenancy, combining host-level isolation with
VM-level flexibility. Which option fits?

### Option A
Bare Metal instance

### Option B
Dedicated Virtual Host [CORRECT]

### Option C
Container Instance

### Option D
Autoscaling Instance Pool

### Explanation
A Dedicated Virtual Host provides physical hardware dedicated to one
tenancy while still allowing multiple flexible VM instances to run on it
— a middle ground between shared-host VMs and single-tenant Bare Metal.

===

## Q9
Which autoscaling approach adjusts instance count based on real-time CPU
or memory utilization crossing a threshold?

### Option A
Schedule-based autoscaling

### Option B
Performance-based autoscaling [CORRECT]

### Option C
Manual instance pool resizing

### Option D
Fault Domain rebalancing

### Explanation
Performance-based autoscaling reacts to live metrics like CPU or memory
utilization. Schedule-based autoscaling instead follows a predictable,
time-based pattern regardless of current load.

===

## Q10
A development team needs object storage for data accessed less than once
a month, where a modest retrieval cost is acceptable but data must still
be available without a restore delay. Which Object Storage tier fits
best?

### Option A
Standard

### Option B
Infrequent Access [CORRECT]

### Option C
Archive

### Option D
Block Storage — Balanced

### Explanation
Infrequent Access offers lower storage cost than Standard for rarely
accessed data, without the restore delay required by the Archive tier.

===

## Q11
Which OCI service provides a managed Kubernetes control plane while
letting you choose between managed or fully serverless worker nodes?

### Option A
OCI Functions

### Option B
Container Instances

### Option C
Oracle Container Engine for Kubernetes (OKE) [CORRECT]

### Option D
Base Database Service

### Explanation
OKE manages the Kubernetes control plane (API server, etcd, scheduler)
and lets you choose managed nodes (VMs you still patch) or virtual nodes
(fully serverless, Oracle-managed).

===

## Q12
A VCN's subnet has a route table rule sending `0.0.0.0/0` traffic to an
Internet Gateway. What does this configuration primarily enable?

### Option A
Outbound-only internet access for a private subnet

### Option B
Two-way public internet connectivity for resources with public IPs in
that subnet [CORRECT]

### Option C
Private connectivity to Object Storage only

### Option D
Connectivity to an on-premises data center

### Explanation
An Internet Gateway provides two-way internet connectivity; combined
with a default route and a public IP on the resource, it enables both
inbound and outbound internet access. Outbound-only access for private
subnets is the role of a NAT Gateway instead.

===

## Q13
Which gateway allows a private subnet to reach Object Storage and OCIR
without using the public internet and without a NAT Gateway?

### Option A
Internet Gateway

### Option B
Service Gateway [CORRECT]

### Option C
Local Peering Gateway

### Option D
Dynamic Routing Gateway

### Explanation
A Service Gateway provides a private path from a VCN to select OCI
public services like Object Storage and the Container Registry, keeping
traffic entirely on Oracle's network backbone.

===

## Q14
Two VCNs in the same region need to communicate privately, with no need
to reach on-premises networks. What is the simplest connectivity option?

### Option A
Local Peering Gateway [CORRECT]

### Option B
FastConnect

### Option C
IPSec VPN Connect

### Option D
NAT Gateway

### Explanation
A Local Peering Gateway is the simplest way to connect two VCNs in the
same region privately, without the added complexity of a Dynamic Routing
Gateway, which is needed for cross-region peering or on-premises
connectivity.

===

## Q15
Which networking construct lets you apply ingress/egress rules directly
to a specific VNIC, independent of which subnet it's in?

### Option A
Security List

### Option B
Route Table

### Option C
Network Security Group (NSG) [CORRECT]

### Option D
DHCP Options Set

### Explanation
NSGs attach rules directly to VNICs, enabling fine-grained, resource-level
policies that apply regardless of subnet boundaries, while Security
Lists apply uniformly to everything in a subnet.

===

## Q16
Which load balancing option would you choose for an application that
requires SSL termination and URL-path-based routing rules?

### Option A
Network Load Balancer

### Option B
OCI Load Balancer (Layer 7) [CORRECT]

### Option C
Service Gateway

### Option D
Local Peering Gateway

### Explanation
The Layer 7 OCI Load Balancer supports SSL/TLS termination and
content-based (URL path) routing rules. The Network Load Balancer
operates at Layer 3/4 and does not perform SSL termination or
content-based routing.

===

## Q17
A company needs disaster-recovery-grade DNS routing that automatically
fails traffic over to a backup endpoint in another region. Which
capability provides this?

### Option A
A Network Security Group rule

### Option B
DNS Traffic Management Steering Policy [CORRECT]

### Option C
A Route Table default route

### Option D
A Dynamic Group matching rule

### Explanation
Traffic Management Steering Policies add DNS-level routing logic such as
failover and geolocation-based routing, operating above individual Load
Balancer instances and across regions.

===

## Q18
Which Autonomous Database workload type is best suited for
high-concurrency, short transactional operations like order processing?

### Option A
Autonomous Data Warehouse (ADW)

### Option B
Autonomous Transaction Processing (ATP) [CORRECT]

### Option C
Autonomous JSON Database only

### Option D
MySQL HeatWave

### Explanation
ATP is tuned for OLTP workloads: many short, concurrent read/write
transactions, as opposed to ADW, which is tuned for analytical/OLAP
queries.

===

## Q19
A customer is migrating an existing on-premises Oracle Database and
wants full control over database configuration on OCI-managed VM or Bare
Metal infrastructure, without adopting Autonomous Database's automation
model. Which service fits?

### Option A
Base Database Service (DB Systems) [CORRECT]

### Option B
NoSQL Database Service

### Option C
Autonomous JSON Database

### Option D
MySQL HeatWave

### Explanation
Base Database Service runs traditional Oracle Database on managed
infrastructure while giving the customer control over database
configuration — a good fit for lift-and-shift migrations that don't
require Autonomous Database's self-driving automation.

===

## Q20
What distinguishes Autonomous Database's Dedicated Infrastructure option
from its Serverless (Shared Infrastructure) option?

### Option A
Dedicated Infrastructure uses an entire Exadata Cloud infrastructure
reserved for one customer; Serverless runs on multi-tenant shared
infrastructure. [CORRECT]

### Option B
Dedicated Infrastructure is only available in the Always Free tier.

### Option C
Serverless requires manual OCPU provisioning; Dedicated scales
automatically.

### Option D
There is no functional difference between the two options.

### Explanation
Dedicated Infrastructure reserves an entire Exadata Cloud infrastructure
for a single customer for stronger isolation, while Serverless runs on
infrastructure shared across tenants (isolated at the database level)
and is the option used for Always Free.

===

## Q21
Every OCI resource must belong to exactly one of which construct, used
primarily for organizing and controlling access rather than networking?

### Option A
Availability Domain

### Option B
Compartment [CORRECT]

### Option C
Virtual Cloud Network

### Option D
Fault Domain

### Explanation
Compartments are a logical, access-control and organizational boundary.
Every resource belongs to exactly one compartment, which is distinct
from networking boundaries like a VCN.

===

## Q22
In OCI IAM, which statement about policies is correct?

### Option A
Policies can explicitly deny access to override a conflicting allow.

### Option B
Policies are purely additive; anything not explicitly granted is
implicitly denied. [CORRECT]

### Option C
Policies can only be attached directly to individual users, not groups.

### Option D
A policy attached to a child compartment overrides a parent compartment's
policy by default.

### Explanation
OCI IAM has no explicit deny — access is the union of all applicable
"allow" policies, and anything not granted is implicitly denied. Best
practice is to attach policies to groups, and parent-compartment policies
are inherited by children.

===

## Q23
Which feature lets a Compute instance call OCI APIs securely as itself,
without embedding long-lived API keys?

### Option A
Federation with an external identity provider

### Option B
A Security Zone Recipe

### Option C
Instance Principal authentication via a Dynamic Group [CORRECT]

### Option D
Multi-Factor Authentication

### Explanation
A Dynamic Group matches Compute instances as resources; combined with a
policy, the instance can authenticate as itself using Instance Principal
authentication, avoiding embedded long-lived credentials.

===

## Q24
Which service prevents non-compliant actions (such as creating a
publicly routable subnet) from happening at all within a protected
compartment?

### Option A
Cloud Guard

### Option B
Security Zones [CORRECT]

### Option C
Vault

### Option D
Bastion

### Explanation
Security Zones enforce a Security Zone Recipe by blocking actions that
would violate it — a preventive control. Cloud Guard is detective,
monitoring and responding after issues occur.

===

## Q25
Which OCI service centrally manages encryption keys and application
secrets, optionally using Hardware Security Module (HSM) protection?

### Option A
Web Application Firewall (WAF)

### Option B
Bastion

### Option C
Vault [CORRECT]

### Option D
Dynamic Routing Gateway

### Explanation
Vault centralizes encryption keys and secrets, with an HSM-backed
protection mode available for the highest level of key security, as well
as a lower-cost software protection mode.

===

## Q26
Which service provides restricted, time-limited, and auditable SSH
access to a private Compute instance with no public IP, without
requiring a permanently exposed jump host?

### Option A
Bastion [CORRECT]

### Option B
Web Application Firewall (WAF)

### Option C
Cloud Guard

### Option D
Local Peering Gateway

### Explanation
Bastion provides time-limited, audited SSH sessions to private resources,
eliminating the need for a permanently running jump host exposed to
reach those resources.

===

## Q27
Which pricing model lets a customer apply existing on-premises Oracle
software licenses to OCI infrastructure, paying only for the underlying
compute and storage?

### Option A
Pay As You Go (PAYG)

### Option B
Annual Universal Credits

### Option C
Bring Your Own License (BYOL) [CORRECT]

### Option D
Always Free

### Explanation
BYOL lets customers reuse existing Oracle software licenses on OCI
infrastructure, paying only for infrastructure costs instead of bundled
license fees.

===

## Q28
How much outbound data transfer does OCI provide free of charge per
month, per tenancy, before standard egress charges apply?

### Option A
1 GB

### Option B
100 GB

### Option C
10 TB [CORRECT]

### Option D
Unlimited, with no cap

### Explanation
OCI includes 10 TB per month of free outbound data transfer per tenancy
— a notable differentiator versus providers that charge from the first
GB of egress.

===

## Q29
A scenario describes a company needing to commit to a minimum annual
spend across OCI services in exchange for a discount versus standard
on-demand rates, while keeping flexibility to apply the credit to any
service. Which pricing model is being described?

### Option A
Pay As You Go (PAYG)

### Option B
Annual Universal Credits (Monthly Flex) [CORRECT]

### Option C
Bring Your Own License (BYOL)

### Option D
Always Free

### Explanation
Annual Universal Credits require a committed annual spend in exchange
for discounted rates, with the credit flexibly applicable across any OCI
service — distinct from PAYG's no-commitment, per-second/per-GB billing.

===

## Q30
Which tool would a FinOps team use to set an alert when actual or
forecasted spend in a compartment approaches a defined threshold?

### Option A
Cost Estimator

### Option B
Budgets [CORRECT]

### Option C
Usage Reports

### Option D
Cost-tracking tags

### Explanation
Budgets let you set a spending threshold against a compartment or the
whole tenancy and receive alerts as actual or forecasted spend approaches
or exceeds it. Cost Estimator is a pre-provisioning tool, and Usage
Reports/tags support analysis rather than real-time alerting.
