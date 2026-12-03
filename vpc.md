# AWS VPC (Virtual Private Cloud) – Explained Simply

## 1. What is a VPC?

In AWS, all basic networking is handled by a service called **VPC (Virtual Private Cloud)**.

At its core, a VPC lets you **create your own private network** inside AWS. You choose the IP address range, split it into subnets, decide what can talk to the internet, and control who can talk to whom.

**Analogy:** Think of a VPC as your own private office building inside a huge shared city (AWS). You decide how many floors (subnets) it has, where the doors to the street are (gateways), and who gets a keycard (security rules).

---

## 2. Core Components

| Component | What it does | Analogy |
|---|---|---|
| **Subnet** | A smaller sub-network inside the VPC. Your resources (EC2, databases, etc.) live in subnets. | A floor or department in the building |
| **Route Table** | A set of rules that says where network traffic should go. It acts like the router. | Signboards / directions inside the building |
| **Internet Gateway (IGW)** | Connects the VPC to the internet and allows **two-way** traffic: resources can reach the internet, and the internet can reach resources (if they have a public IP and rules allow it). | The main front door to the street |
| **Egress-only Internet Gateway** | Allows **outbound-only** internet access for **IPv6** traffic. Resources can reach out, but the internet cannot start a connection to them. | A one-way exit door |
| **NAT Gateway** | Lets resources in **private subnets** reach the internet (e.g., for updates) **without** being reachable from the internet. | A receptionist who makes outside calls for you, but never lets outsiders call in directly |
| **Security Group (SG)** | A virtual firewall at the **server (instance) level**. It is **stateful**: if inbound traffic is allowed, the reply is automatically allowed. Only "allow" rules. | A guard at each room's door |
| **Network ACL (NACL)** | A firewall at the **subnet level**. It is **stateless**: inbound and outbound rules are evaluated separately. Supports both "allow" and "deny" rules. | A guard at the entrance of each floor |

### Diagram: How the components fit together

```
                         [ Internet ]
                              |
                     +--------+--------+
                     | Internet Gateway|
                     +--------+--------+
                              |
+-----------------------------|-----------------------------------+
| VPC  10.0.0.0/16            |                                   |
|                    +--------+--------+                          |
|                    |   Route Table   |  0.0.0.0/0 -> IGW        |
|                    +--------+--------+                          |
|                             |                                   |
|   +-------------------------+-------------------------+         |
|   |  Public Subnet  10.0.1.0/24                        |         |
|   |  [ Web server ]            [ NAT Gateway ]         |         |
|   +-------------------------+-------------+-----------+         |
|                             |             |                     |
|                             |    private traffic goes out       |
|                             |    through the NAT Gateway        |
|   +-------------------------+-------------v-----------+         |
|   |  Private Subnet  10.0.3.0/24                       |         |
|   |  [ App server ]            [ Database ]            |         |
|   +----------------------------------------------------+         |
+-----------------------------------------------------------------+
```

### Diagram: Security Group vs. Network ACL

Traffic passes through the subnet-level firewall (NACL) first, then the instance-level firewall (Security Group).

```
   Request from the internet
              |
              v
+--------------------------------------+
|  Network ACL (subnet level)          |   stateless
|  allow + deny rules                  |
|                                      |
|   +------------------------------+   |
|   |  Security Group (instance)   |   |   stateful
|   |  allow rules only            |   |
|   |                              |   |
|   |          [ EC2 ]             |   |
|   +------------------------------+   |
|                                      |
+--------------------------------------+
```

> **Note on the original notes:** The original text described the Internet Gateway as "dual internet access" and the Egress Gateway as "internet access to VPC (like home connections)". The corrected, standard meanings are above: an **Internet Gateway** is two-way, and an **Egress-only Internet Gateway** is outbound-only (IPv6).

### Public vs. Private subnet

- **Public subnet:** its route table has a route to the **Internet Gateway** (`0.0.0.0/0 → igw-xxxx`).
- **Private subnet:** has **no** direct route to the Internet Gateway. If it needs internet access, it goes through a **NAT Gateway** (which itself sits in a public subnet).

### Diagram: Traffic flow in public vs. private subnets

```
PUBLIC SUBNET (two-way)
  Internet <------------> Internet Gateway <------------> [ EC2 with public IP ]
                          route: 0.0.0.0/0 -> IGW

PRIVATE SUBNET (outbound only, via NAT)
  [ EC2, private IP ] ---> NAT Gateway ---> Internet Gateway ---> Internet
                           (in public subnet)
  Internet --X--> [ EC2, private IP ]     (inbound connections are not possible)
```

---

## 3. What AWS Creates Automatically with a New VPC

When you create a VPC, AWS also creates:

1. **A main (default) route table**
   - It is associated with all subnets that do not have a route table explicitly assigned.
   - It contains a **local route**, which enables all communication between resources **inside** the VPC.
2. **A default Security Group**
3. **A default Network ACL**

### Default VPC

AWS also creates **one default VPC in every Region** of your account (not "every network"). It comes ready to use, with a subnet in each Availability Zone and an Internet Gateway attached, so you can launch servers immediately.

---

## 4. Hands-on: Create a VPC with 4 Subnets

A common layout is **2 public + 2 private subnets** spread across **2 Availability Zones** for high availability.

### Example plan

| Resource | CIDR | AZ | Type |
|---|---|---|---|
| VPC | `10.0.0.0/16` | – | – |
| Subnet 1 | `10.0.1.0/24` | AZ-a | Public |
| Subnet 2 | `10.0.2.0/24` | AZ-b | Public |
| Subnet 3 | `10.0.3.0/24` | AZ-a | Private |
| Subnet 4 | `10.0.4.0/24` | AZ-b | Private |

### Diagram: Target layout (2 public + 2 private subnets)

```
                              [ Internet ]
                                   |
                           [ Internet Gateway ]
                                   |
+----------------------------------+--------------------------------------+
| VPC  10.0.0.0/16                                                        |
|                                                                         |
|   Availability Zone A                    Availability Zone B            |
|  +---------------------------+         +---------------------------+    |
|  | Public Subnet 1           |         | Public Subnet 2           |    |
|  | 10.0.1.0/24               |         | 10.0.2.0/24               |    |
|  | route: 0.0.0.0/0 -> IGW   |         | route: 0.0.0.0/0 -> IGW   |    |
|  +---------------------------+         +---------------------------+    |
|                                                                         |
|  +---------------------------+         +---------------------------+    |
|  | Private Subnet 3          |         | Private Subnet 4          |    |
|  | 10.0.3.0/24               |         | 10.0.4.0/24               |    |
|  | route: local only         |         | route: local only         |    |
|  | (or 0.0.0.0/0 -> NAT)     |         | (or 0.0.0.0/0 -> NAT)     |    |
|  +---------------------------+         +---------------------------+    |
+-------------------------------------------------------------------------+
```

### Steps

1. **Create the VPC**
   - Go to VPC → *Your VPCs* → *Create VPC*.
   - Name: `my-vpc`, IPv4 CIDR: `10.0.0.0/16`.
2. **Create 4 subnets**
   - Go to *Subnets* → *Create subnet*, select `my-vpc`.
   - Create the four subnets from the table above, choosing the right AZ for each.
3. **Create and attach an Internet Gateway**
   - *Internet Gateways* → *Create* → name it `my-igw`.
   - *Actions* → *Attach to VPC* → choose `my-vpc`.
4. **Create a public route table**
   - *Route Tables* → *Create* → name `public-rt`, VPC `my-vpc`.
   - Add route: Destination `0.0.0.0/0` → Target: `my-igw`.
   - *Subnet associations* → associate **Subnet 1 and Subnet 2**.
5. **Keep the private subnets on a private route table**
   - Subnets 3 and 4 use the main route table (local route only), or create `private-rt` and associate them.
6. **(Optional) NAT Gateway for private subnets**
   - Create a NAT Gateway inside a **public subnet** with an Elastic IP.
   - In `private-rt`, add route: `0.0.0.0/0` → NAT Gateway.
7. **Configure Security Groups / NACLs**
   - Allow only the traffic you need (e.g., SSH 22 or HTTP 80 / HTTPS 443 for public servers).
8. **Test**
   - Launch an EC2 instance in a public subnet (with a public IP) and confirm it reaches the internet.
   - Launch one in a private subnet and confirm it is not directly reachable from the internet.

---

## 5. Key Principle: Overlapping IP Ranges

> **Two networks cannot be connected if they have overlapping (common) IP addresses.**

If both networks contain the same IP address, a router cannot tell which network a packet should go to. This matters when you connect VPCs using **VPC Peering**, **Transit Gateway**, or **VPN**.

### Example 1: Overlap, cannot connect

- Network A: `192.168.0.0/24` → `192.168.0.0` to `192.168.0.255`
- Network B: `192.168.0.0/16` → `192.168.0.0` to `192.168.255.255`

Network A's whole range sits **inside** Network B's range. Every address in A also exists in B, so they **overlap** and **cannot be connected**.

```
192.168.0.0                                                192.168.255.255
|==========================  Network B  /16  =========================|
|=== Network A /24 ===|
192.168.0.0      192.168.0.255
 ^ A sits entirely inside B -> OVERLAP -> cannot connect
```

### Example 2: No overlap, can connect

- Network A: `10.100.100.0/24` → `10.100.100.0` to `10.100.100.255`
- Network B: `10.100.101.0/24` → `10.100.101.0` to `10.100.101.255`

The ranges are different and do not share any address, so **yes, they can communicate** (once you set up peering or another connection and add the proper routes).

```
10.100.100.0          10.100.100.255   10.100.101.0          10.100.101.255
|==== Network A /24 ====|              |==== Network B /24 ====|
 ^ no shared addresses -> NO OVERLAP -> can connect (e.g., VPC Peering)
```

### Quick CIDR refresher

- `/24` → 256 addresses (e.g., `10.0.1.0` – `10.0.1.255`)
- `/16` → 65,536 addresses (e.g., `10.0.0.0` – `10.0.255.255`)
- A smaller number after the slash = a **bigger** network.
- Tip: plan non-overlapping CIDR ranges **from the start** so you can connect VPCs later.

> Note: AWS reserves 5 IP addresses in every subnet, so a `/24` gives 251 usable addresses.

---

## 6. Exercise

Explore the website: <https://datacenters.microsoft.com/globe/explore/>

This is Microsoft's map of its global datacenters (for Azure). The goal is to understand how cloud providers organize infrastructure into **geographic regions**, each made of multiple datacenters. AWS follows the same idea:

- **Region:** a geographic area (e.g., Mumbai `ap-south-1`, Hyderabad `ap-south-2`).
- **Availability Zone (AZ):** one or more separate datacenters inside a region.
- A **VPC lives in one Region** and its **subnets each live in one AZ**. That is why we spread subnets across AZs for resilience.

```
AWS Cloud
 +-- Region (e.g., ap-south-1, Mumbai)
      +-- VPC  10.0.0.0/16              (spans all AZs in the Region)
           +-- Availability Zone A
           |     +-- Subnet 10.0.1.0/24   (public)
           |     +-- Subnet 10.0.3.0/24   (private)
           +-- Availability Zone B
                 +-- Subnet 10.0.2.0/24   (public)
                 +-- Subnet 10.0.4.0/24   (private)
```

Things to observe while exploring: how many regions exist, how close they are to your location, and why a company would deploy in multiple regions.

---

## 7. Summary Cheat Sheet

- **VPC** = your private network in AWS.
- **Subnet** = a slice of the VPC; public or private depending on its route table.
- **Route Table** = traffic directions.
- **Internet Gateway** = two-way internet door.
- **NAT Gateway** = lets private subnets go out, nothing comes in.
- **Security Group** = stateful firewall on the instance.
- **NACL** = stateless firewall on the subnet.
- **Default VPC** = one per Region, ready to use.
- **Never overlap CIDR ranges** of networks you want to connect.
