## Q1
A private subnet needs to let its Compute instances download OS patches
from the internet, but those instances must never be reachable from the
internet. Which gateway should be attached?

### Option A
Internet Gateway

### Option B
NAT Gateway [CORRECT]

### Option C
Service Gateway

### Option D
Dynamic Routing Gateway

### Explanation
A NAT Gateway allows outbound-only internet access for private-subnet
resources, without exposing them to inbound connections — exactly the
one-way access pattern described.

===

## Q2
What is the key difference between a Security List and a Network
Security Group (NSG)?

### Option A
Security Lists apply per-VNIC; NSGs apply per-subnet.

### Option B
Security Lists apply per-subnet; NSGs apply per-VNIC, independent of
subnet boundaries. [CORRECT]

### Option C
NSGs can only be used in private subnets.

### Option D
Security Lists and NSGs cannot be used together on the same resource.

### Explanation
Security Lists are attached to a subnet and apply to everything inside
it; NSGs attach directly to VNICs, letting you scope rules to specific
resources regardless of subnet. Both are enforced together, not as
alternatives.

===

## Q3
A company needs a dedicated, private, high-bandwidth physical connection
between its on-premises data center and its OCI VCN, avoiding the public
internet entirely. Which option should they choose?

### Option A
Local Peering Gateway

### Option B
IPSec VPN Connect over the internet

### Option C
FastConnect via a Dynamic Routing Gateway [CORRECT]

### Option D
Service Gateway

### Explanation
FastConnect provides a private, dedicated physical network connection
between on-premises infrastructure and OCI, attached through a Dynamic
Routing Gateway — offering higher bandwidth and more consistent latency
than an internet-based IPSec VPN.

===

## Q4
Which OCI load balancing option preserves the original client source IP
address to backend servers by default and operates at Layer 3/4 for
maximum throughput?

### Option A
OCI Load Balancer (Layer 7)

### Option B
Network Load Balancer [CORRECT]

### Option C
DNS Traffic Management Steering Policy

### Option D
Service Gateway

### Explanation
The Network Load Balancer operates at Layer 3/4, preserves the client's
source IP by default, and does not perform SSL termination or
content-based routing — unlike the Layer 7 Load Balancer, which
terminates SSL and typically does not preserve the original client IP
without extra configuration.
