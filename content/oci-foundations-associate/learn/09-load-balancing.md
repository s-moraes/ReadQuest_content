# Load Balancing and Traffic Management

Once you have multiple compute instances serving the same application,
you need a way to distribute traffic across them, hide unhealthy
instances, and often terminate TLS in one place. OCI offers two distinct
load balancing services.

---

## OCI Load Balancer (Layer 7)

The full-featured **Load Balancer** service operates primarily at Layer 7
(HTTP/HTTPS) and also supports Layer 4 (TCP):

- **Flexible shapes** let you specify a minimum and maximum bandwidth
  (e.g., 10 Mbps–100 Mbps) and OCI scales within that range automatically.
- Supports **SSL/TLS termination** (offloading encryption from backend
  servers), **URL-based routing rules**, **session persistence** (cookie
  or IP-based), and **health checks** to automatically route around
  unhealthy backends.
- Can be **public** (with a public IP, internet-facing) or **private**
  (internal IP only, reachable only from within the VCN or connected
  networks).
- Backends are organized into a **Backend Set**, with a configurable
  load-balancing policy (e.g., round robin, least connections, IP hash).

## Network Load Balancer (NLB)

The **Network Load Balancer** operates at Layer 3/4, designed for
extremely high throughput and low latency with minimal added overhead:

- Preserves the client's source IP address to backend servers by default.
- Does not perform SSL termination or Layer-7 content-based routing — it
  simply forwards packets based on IP/port.
- A good fit for non-HTTP protocols, or when backends must see the real
  client IP, or when you need the lowest possible latency.

| | Load Balancer (L7) | Network Load Balancer (L3/4) |
|---|---|---|
| Layer | 7 (and 4) | 3/4 |
| SSL termination | Yes | No |
| URL-based routing | Yes | No |
| Preserves client IP | No (by default) | Yes |
| Typical use | Web apps, APIs | High-throughput, low-latency, non-HTTP |

---

## Health Checks

Both load balancer types continuously probe backend servers (via TCP
connection attempts or HTTP requests) and automatically stop sending
traffic to any backend that fails its health check, routing around
outages without manual intervention.

---

## DNS and Traffic Management

- **OCI DNS** provides managed, authoritative DNS zones.
- **Traffic Management Steering Policies** add DNS-level logic on top of
  that — such as load balancing across regions, failover to a backup
  endpoint, or geolocation-based routing — operating one layer above
  individual Load Balancer instances.

---

## Key Takeaways

- Use the Layer 7 Load Balancer for HTTP(S) apps needing SSL termination
  or content-based routing; use the Network Load Balancer for raw
  throughput, non-HTTP traffic, or when the real client IP must be
  preserved.
- Health checks automatically remove unhealthy backends from rotation.
- DNS Traffic Management steering policies add routing logic (failover,
  geolocation) above the load balancer layer, often across regions.
