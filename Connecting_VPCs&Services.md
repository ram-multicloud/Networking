# AWS: Connecting VPCs and Services

## Quick comparison

| Option | Connects | Best for | Overlapping CIDRs |
|---|---|---|---|
| VPC peering | Two VPCs | A few VPCs, simple and direct | Not allowed |
| Transit Gateway | Many VPCs and on-premises | Hub-and-spoke in a Region | Not for direct routing |
| Cloud WAN | Global network of VPCs and sites | Central, multi-Region management | Not for direct routing |
| PrivateLink | Consumer to one service or resource | Exposing a service privately | Allowed |
| Gateway endpoint | VPC to S3 or DynamoDB | Free private access from within a VPC | Not applicable |
| VPC Lattice | Service to service | Application-level access and auth | Allowed |

---

## 1. VPC peering

A private, one-to-one connection between two VPCs, in the same or different accounts and Regions.

**How it works**
1. One VPC sends a peering request and the other accepts it.
2. Both sides add routes pointing to the peering connection (`pcx-...`).
3. Security groups and network ACLs must allow the traffic.

**Non-transitive:** if A peers with B, and B peers with C, A **cannot** reach C through B. A needs its own peering with C.

```
A <----> B <----> C
A ---X---> C   (not possible through B)
```

**Also note**
- A peered VPC cannot use the other VPC's internet gateway, NAT gateway, VPN or gateway endpoint.
- A full mesh of *n* VPCs needs n(n-1)/2 connections. Ten VPCs need 45.
- There is no hourly charge; data transfer charges can apply.

**Example:** an application VPC talking to a shared database VPC.

---

## 2. Transit Gateway (TGW)

A Regional router acting as a hub. VPCs, VPNs, Direct Connect gateways and other transit gateways connect to it as **attachments**.

### Route tables
- **Association:** the route table used for traffic *arriving from* an attachment. Each attachment has one.
- **Propagation:** an attachment advertises its routes *into* one or more route tables.
- VPC route tables also need routes that point to the TGW.

### Segmentation
Separate route tables isolate environments.

| Route table | Associated with | Can reach |
|---|---|---|
| Prod | Prod VPCs | Prod and Shared |
| Dev | Dev VPCs | Dev and Shared |
| Shared | Shared services VPC | Prod and Dev |

Prod and Dev cannot reach each other because neither table has a route to the other.

### Appliance mode
Stateful firewalls must see both directions of a flow. By default, TGW tries to keep traffic in the source Availability Zone, so request and reply between different AZs may reach different firewalls and be dropped.

Enabling **appliance mode** on the inspection VPC attachment keeps both directions of a flow in the same AZ.

### Inter-Region peering
- Connects transit gateways in different Regions over the AWS network.
- Traffic between Regions is encrypted.
- Uses **static routes** on the peering attachment; plan non-overlapping, summarizable CIDRs.

**Cost:** per attachment-hour and per GB processed.

---

## 3. AWS Cloud WAN

A managed service for building a global network from a single **policy document**.

**Key terms**
- **Global network:** the top-level container.
- **Core network:** the AWS-managed backbone defined by your policy.
- **Core network edge:** a Regional connection point, similar to a TGW.
- **Segment:** an isolated routing domain, such as `prod` or `dev`, spanning Regions.
- **Attachment:** a VPC, VPN, Connect attachment or TGW route table joined to the network.

**What the policy defines:** which Regions are used, which segments exist, how attachments are assigned to segments (often by tags), what may be shared between segments, and where traffic is sent for inspection.

**Simplified example**
```json
{
  "version": "2021.12",
  "core-network-configuration": {
    "asn-ranges": ["64512-64555"],
    "edge-locations": [{"location": "ap-south-1"}, {"location": "us-east-1"}]
  },
  "segments": [{"name": "prod"}, {"name": "dev"}],
  "attachment-policies": [{
    "rule-number": 100,
    "conditions": [{"type": "tag-value", "operator": "equals", "key": "env", "value": "prod"}],
    "action": {"association-method": "constant", "segment": "prod"}
  }]
}
```

**TGW or Cloud WAN?** Choose TGW for one or a few Regions with direct control. Choose Cloud WAN when many Regions and accounts need consistent, automated rules.

---

## 4. AWS PrivateLink

Gives private access to a service without peering, internet gateways or public IPs.

### Interface endpoints (consumer side)
- Network interfaces with private IPs in your subnets.
- Used for many AWS services, partner services and your own services.
- Protected by security groups; many services also support endpoint policies.
- **Private DNS** lets the normal service name resolve to the private IPs.
- Reachable from on-premises over VPN or Direct Connect.
- Charged per hour per AZ and per GB.

### Endpoint services (provider side)
1. Put your application behind a **Network Load Balancer** (or a Gateway Load Balancer for appliances).
2. Create an endpoint service from it.
3. Allow specific accounts or principals.
4. Consumers create endpoints; you accept the requests.

```
Consumer VPC                     Provider VPC
[App] -> [Interface endpoint] ==> [NLB] -> [Service]
```

Connections are started by the consumer only, and CIDRs may overlap.

---

## 5. Gateway endpoints (S3 and DynamoDB)

A route table target that sends traffic to S3 or DynamoDB without a NAT gateway or internet gateway.

**Setup**
1. Create the gateway endpoint in the VPC.
2. Select route tables; AWS adds a route using the service's **prefix list**.
3. Optionally restrict access with an endpoint policy and bucket or IAM policies.

| Feature | Gateway endpoint | Interface endpoint |
|---|---|---|
| Services | S3, DynamoDB | Many, including S3 and DynamoDB |
| Mechanism | Route table entry | Network interface |
| Cost | Free | Hourly and per GB |
| From on-premises or peered VPC | No | Yes |

**Tip:** for S3 or DynamoDB traffic from inside the VPC in the same Region, a gateway endpoint can cut NAT gateway charges.

---

## 6. Amazon VPC Lattice

Application-layer networking that lets services communicate across VPCs and accounts without managing routes between them.

**Building blocks**
- **Service network:** a logical group of services and resources.
- **Service:** an application with listeners, rules and target groups.
- **Targets:** EC2 instances, IP addresses, Lambda functions, ALBs or Kubernetes pods.
- **Associations:** link services and client VPCs to the service network.
- **Auth policies:** IAM-based rules on who may call what.
- **Resource configurations:** give access to TCP resources such as databases.

**Features:** HTTP, HTTPS, gRPC and TLS passthrough; path and header routing; weighted routing for canary releases; access logs.

**Example:** an `orders` service in one account calls `payments` in another, and only the `orders` IAM role is allowed.

---

## Step-by-step: how to create each one

These are AWS Management Console steps. Menu names can change slightly.

**Before you start:** have an IAM user or role with networking permissions, and VPCs with non-overlapping CIDRs (for example `10.0.0.0/16` and `10.1.0.0/16`). Delete lab resources afterwards to stop charges.

### A. VPC peering
1. Open **VPC > Peering connections > Create peering connection**.
2. Select the requester VPC, then the accepter account, Region and VPC.
3. In the accepter account and Region, choose **Actions > Accept request**.
4. In VPC A's route table, add `10.1.0.0/16` with the peering connection as target.
5. In VPC B's route table, add `10.0.0.0/16` the same way.
6. Allow the other VPC's CIDR in security groups.
7. Test by connecting to a private IP on an allowed port.

### B. Transit Gateway
1. Open **VPC > Transit gateways > Create transit gateway**. For segmentation, turn off default route table association and propagation.
2. Go to **Transit gateway attachments > Create**, choose **VPC**, and pick one subnet per AZ. Repeat for each VPC.
3. Go to **Transit gateway route tables** and create `prod`, `dev` and `shared`.
4. Associate each attachment with its route table.
5. Add propagations: `shared` into `prod` and `dev`; `prod` and `dev` into `shared`; and each of `prod` and `dev` into its own table if VPCs in that group must talk.
6. In each VPC route table, add routes to the other CIDRs with the TGW as target.
7. **Appliance mode:** select the inspection VPC attachment, choose **Modify**, and enable it.
8. **Inter-Region:** create a **Peering connection** attachment, accept it in the other Region, then add static routes on both sides.

### C. AWS Cloud WAN
1. Open **Network Manager** and create a **global network**.
2. Create a **core network** inside it.
3. Create a **policy version** with Regions, segments and attachment policies.
4. Review the change set and **apply** it.
5. Create **VPC attachments**, tagged to match your rules (such as `env=prod`).
6. Accept attachments if your policy requires approval.
7. In VPC route tables, point remote CIDRs to the core network.

### D. PrivateLink

**Provider**
1. Create an internal **Network Load Balancer** with a healthy target group.
2. Open **VPC > Endpoint services > Create endpoint service** and select the NLB.
3. Under **Allow principals**, add the consumer's account or role.
4. Copy the service name.

**Consumer**

5. Open **VPC > Endpoints > Create endpoint** and choose the option for endpoint services that use NLBs and GWLBs.
6. Enter the service name and verify it.
7. Select the VPC, subnets and a security group that allows the service port.
8. The provider accepts the connection request.
9. Test using the endpoint's DNS name.

### E. Gateway endpoint (S3)
1. Open **VPC > Endpoints > Create endpoint** and choose **AWS services**.
2. Search for `s3` and select the entry with type **Gateway**.
3. Select the VPC and the private subnet route tables.
4. Set the endpoint policy (full access is the default).
5. Create it and check the route table for a prefix list (`pl-...`) route.
6. Test from an instance with IAM permission: `aws s3 ls --region ap-south-1`

### F. VPC Lattice
1. Open **VPC > VPC Lattice > Target groups** and create one with your targets.
2. Under **Services**, create a service and add a listener that forwards to the target group.
3. Under **Service networks**, create a service network.
4. Associate the service with it.
5. Associate the client VPC, choosing a security group that allows client traffic.
6. Allow inbound traffic on your targets from the VPC Lattice managed prefix list.
7. If using IAM auth, add an auth policy and sign requests with SigV4.
8. Call the service's DNS name from the client VPC.

---

## Which one should I choose?

- **Two or a few VPCs need full network access:** VPC peering
- **Many VPCs plus on-premises:** Transit Gateway
- **Global, policy-driven network:** Cloud WAN
- **Share one service privately:** PrivateLink
- **Reach S3 or DynamoDB from a VPC:** Gateway endpoint
- **Microservices needing routing and IAM auth:** VPC Lattice

## Interview practice

1. Why is VPC peering non-transitive, and what would you use instead?
2. What is the difference between association and propagation in TGW?
3. When is appliance mode required?
4. How do you expose a service to a customer whose CIDR overlaps yours?
5. Why can't on-premises servers use an S3 gateway endpoint?

---
*Quotas, pricing and features change, so confirm them in the AWS documentation before designing for production.*
