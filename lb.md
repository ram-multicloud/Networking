# Load Balancer Guide

## 1. What is a load balancer?

A **load balancer** sits between clients and a group of servers. It receives each request and forwards it to a healthy server, so no single server takes all the traffic.

Think of a bank with a token system: customers arrive at one entrance and are sent to whichever counter is free.

### Without a load balancer

```
  User 1 ──┐
  User 2 ──┼──────►  [ Server ]   ← overloaded, single point of failure
  User 3 ──┘
```

### With a load balancer

```
                                        ┌──►  [ Server A ]  ✅ healthy
  User 1 ──┐                            │
  User 2 ──┼──►  [ Load Balancer ]  ────┼──►  [ Server B ]  ✅ healthy
  User 3 ──┘                            │
                                        └─ ✖  [ Server C ]  ❌ no traffic sent
```

---

## 2. How it works

```
  Client            Load Balancer                     Server
    │                     │                              │
    │ ── 1. Request ────► │                              │
    │                     │ 2. Pick a healthy server     │
    │                     │ ── 3. Forward request ─────► │
    │                     │ ◄──── 4. Response ────────── │
    │ ◄─ 5. Response ──── │                              │
```

This shows a proxy-style load balancer. Some Layer 4 load balancers pass packets through, and DNS-based ones only tell the client which address to use.

### Key concepts

| Term | Meaning |
|---|---|
| **Listener** | The port and protocol the load balancer accepts traffic on, such as HTTPS 443 |
| **Backend pool / Target group** | The set of servers that receive traffic |
| **Health check / Probe** | A regular test to see whether a server is working |
| **SSL/TLS termination** | The load balancer decrypts HTTPS so servers don't have to |
| **Sticky session** | The same user keeps going to the same server |
| **Connection draining** | Existing requests finish before a server is removed |

---

## 3. Benefits

| Benefit | What it gives you |
|---|---|
| **High availability** | If one server fails, others keep serving |
| **Scalability** | Add or remove servers as traffic changes |
| **Performance** | Work is spread out, so responses are faster |
| **Security** | Hides backend servers; can work with a firewall (WAF) |
| **Easy maintenance** | Update servers one at a time with little or no downtime |
| **SSL offloading** | Reduces encryption work on the servers |
| **Flexible routing** | Send requests to different services by URL or hostname |

**Note:** the load balancer itself must be redundant, or it becomes the single point of failure. Cloud load balancers provide redundancy as a managed feature, depending on the tier and zone settings.

---

## 4. Load balancing algorithms

| Algorithm | How it picks a server | Good for |
|---|---|---|
| **Round robin** | Each server in turn | Similar servers, similar requests |
| **Weighted round robin** | Stronger servers get more | Mixed server sizes |
| **Least connections** | Fewest active connections | Long-running requests |
| **Least response time** | Fastest responding server | Latency-sensitive apps |
| **IP / 5-tuple hash** | Hash of connection details | Keeping a client on one server |
| **Random** | Any server at random | Large pools |

```
  Round robin:        Req1 → A    Req2 → B    Req3 → C    Req4 → A

  Weighted (A=3, B=1):  Req1 → A    Req2 → A    Req3 → A    Req4 → B

  Least connections:  A = 12    B = 4    C = 9      → next request goes to B
```

---

## 5. Types of load balancers

### 5.1 By network layer

**Layer 4 (Transport)** routes using IP address and port (TCP/UDP). It does not read the content, so it is very fast.

```
  Client ──► [ L4 LB : looks at IP + port ] ──┬──► Server A :3306
                                              └──► Server B :3306
```

**Layer 7 (Application)** reads the HTTP request: URL path, hostname, headers and cookies.

```
                                               ┌── /images/* ──►  [ Image servers ]
  Client ──► [ L7 LB : reads HTTP request ] ───┼── /api/*    ──►  [ API servers ]
                                               └── /*        ──►  [ Web servers ]
```

| | Layer 4 | Layer 7 |
|---|---|---|
| Looks at | IP, port | URL, headers, cookies |
| Protocols | TCP, UDP | HTTP, HTTPS, gRPC, WebSocket |
| Speed | Faster | Slightly slower |
| Routing | Basic | Content-based |
| Typical use | Databases, gaming, streaming | Websites, APIs, microservices |

### 5.2 By form

| Type | Description | Examples |
|---|---|---|
| **Hardware** | Physical appliance in a data centre | F5 BIG-IP, Citrix NetScaler |
| **Software** | Runs on normal servers or VMs | NGINX, HAProxy, Envoy |
| **Cloud** | Managed by the cloud provider | AWS ELB, Azure Load Balancer |
| **DNS-based** | DNS answers direct users to different endpoints | Amazon Route 53, Azure Traffic Manager |

### 5.3 By placement

```
  Internet ──► [ Public LB ] ──► [ Web tier ] ──► [ Internal LB ] ──► [ App tier ] ──► [ Database ]
```

- **Public (internet-facing):** takes traffic from the internet.
- **Internal (private):** balances traffic inside your private network.

---

## 6. AWS load balancers (Elastic Load Balancing)

| Type | Layer | Protocols | Use it for |
|---|---|---|---|
| **Application Load Balancer (ALB)** | 7 | HTTP, HTTPS, gRPC | Web apps, microservices, containers |
| **Network Load Balancer (NLB)** | 4 | TCP, UDP, TLS | Very high traffic, low latency, static IPs |
| **Gateway Load Balancer (GWLB)** | 3 (gateway) | All IP traffic (GENEVE to appliances) | Third-party firewalls, intrusion detection |
| **Classic Load Balancer (CLB)** | 4 and 7 | TCP, SSL, HTTP, HTTPS | Legacy; avoid for new projects |

### ALB

```
                                 ┌── /users  ──►  Target group 1 (EC2)
  Internet ──► [ ALB + AWS WAF ] ┼── /orders ──►  Target group 2 (ECS/EKS)
                                 └── /report ──►  Target group 3 (Lambda)
```

### NLB

```
                                 ┌──►  EC2 (Availability Zone 1)
  Clients ──TCP/UDP──► [ NLB ] ──┤
                                 └──►  EC2 (Availability Zone 2)
```

### GWLB

```
  Traffic ──► [ GWLB endpoint ] ──► [ GWLB ] ──► [ Firewall appliances ]
                      │                                    │
                      ◄────── inspected traffic returns ───┘
                      │
                      └──► Application
```

**Related:** Amazon Route 53 (DNS routing across Regions) and AWS Global Accelerator (global entry point over the AWS network).

---

## 7. Azure load balancers

| Service | Layer | Scope | Use it for |
|---|---|---|---|
| **Azure Load Balancer** | 4 | Regional (global tier available) | TCP/UDP traffic to VMs and scale sets |
| **Application Gateway** | 7 | Regional | Web apps with URL routing and WAF |
| **Azure Front Door** | 7 | Global | Worldwide web apps, CDN caching, WAF, failover |
| **Traffic Manager** | DNS | Global | DNS-based routing and failover between Regions |

### Azure Load Balancer

```
                                                ┌──►  VM 1
  Internet ──TCP/UDP──► [ Azure Load Balancer ] ┼──►  VM 2
                                                └──►  VM 3
```

It can be **public** or **internal**. Use the Standard SKU for new work (the Basic SKU has been retired). There is also a Gateway SKU for chaining network appliances.

### Application Gateway

```
                                          ┌── /video/* ──►  Video pool
  Internet ──► [ App Gateway + WAF ] ─────┤
                                          └── /*       ──►  Web pool
```

### Azure Front Door

```
  User in India  ──► [ Nearby edge location ] ──┐                        ┌──► App in Central India
                                                ├──► [ Front Door ] ─────┤
  User in Europe ──► [ Nearby edge location ] ──┘     (global service)   └──► App in West Europe
```

### Traffic Manager

```
  Client ── 1. DNS query ──►  [ Traffic Manager ]
  Client ◄─ 2. Best endpoint ──┘
  Client ── 3. Connects directly ──►  [ App in chosen Region ]
```

Routing methods: priority, weighted, performance, geographic, multivalue and subnet.

---

## 8. AWS vs Azure

| Need | AWS | Azure |
|---|---|---|
| Layer 7 web routing | ALB | Application Gateway |
| Layer 4 TCP/UDP | NLB | Azure Load Balancer |
| Network appliances | GWLB | Gateway Load Balancer |
| DNS-based global routing | Route 53 | Traffic Manager |
| Global edge entry point | CloudFront / Global Accelerator | Front Door |

These are closest equivalents, not exact matches.

---

## 9. Which one should I choose?

```
  Is the traffic HTTP/HTTPS?
   │
   ├── YES ── Users or backends in several Regions?
   │            ├── YES ──►  Azure: Front Door          AWS: CloudFront or Route 53 + ALB
   │            └── NO  ──►  Azure: Application Gateway  AWS: ALB
   │
   └── NO ─── Is it TCP/UDP to your own app?
                ├── YES ──►  Azure: Load Balancer        AWS: NLB
                └── NO, I need to inspect all traffic
                         ──►  Azure: Gateway Load Balancer  AWS: GWLB
```

---

## 10. Quick summary

- A load balancer spreads traffic across healthy servers.
- It improves availability, scalability and performance.
- **Layer 4** routes by IP and port; **Layer 7** routes by request content.
- **AWS:** ALB, NLB, GWLB (CLB is legacy).
- **Azure:** Load Balancer, Application Gateway, Front Door, Traffic Manager.
