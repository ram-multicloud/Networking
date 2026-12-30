# AWS Networking: Flow Logs, VPC Lattice, Gateway Endpoints, Cloud WAN, CloudFront

## Quick comparison

| Service | What it does | Scope |
|---|---|---|
| VPC Flow Logs | Records metadata about IP traffic | VPC, subnet or network interface |
| VPC Lattice | Connects services to services | Across VPCs and accounts in a Region |
| Gateway endpoint | Private path to S3 or DynamoDB | One VPC, same Region |
| Cloud WAN | Builds and manages a global network | Multiple Regions and on-premises sites |
| CloudFront | Delivers content from edge locations | Global |

---

## 1. VPC Flow Logs

Flow logs record **who talked to whom**, on which port, and whether it was accepted or rejected. They do not capture packet contents.

```mermaid
flowchart LR
  subgraph VPC
    EC2[EC2 instance] --- ENI[Network interface]
  end
  ENI -. traffic metadata .-> FL[VPC Flow Logs]
  FL --> CW[CloudWatch Logs]
  FL --> S3[Amazon S3]
  FL --> FH[Data Firehose]
  S3 --> AT[Athena queries]
```

**Sample record** (default format):

```
2 123456789012 eni-0abc123 10.0.1.5 10.0.2.9 49152 22 6 10 840 1735500000 1735500060 REJECT OK
```

Fields: version, account, interface, source IP, destination IP, source port, destination port, protocol (6 = TCP), packets, bytes, start, end, action, log status.

**Use for:** troubleshooting security groups and network ACLs, security audits, traffic analysis.

```bash
aws ec2 create-flow-logs \
  --resource-type VPC --resource-ids vpc-xxxx \
  --traffic-type ALL \
  --log-destination-type s3 \
  --log-destination arn:aws:s3:::my-flowlog-bucket
```

---

## 2. Amazon VPC Lattice

Lattice lets services call each other across VPCs and accounts **without VPC peering or Transit Gateway**. It works even when VPC IP ranges overlap.

```mermaid
flowchart LR
  subgraph A[VPC A - consumer]
    C[Order app]
  end
  subgraph SN[Lattice service network]
    S1[Payment service]
    S2[Inventory service]
  end
  subgraph B[VPC B]
    T1[EC2 or EKS targets]
  end
  subgraph D[VPC C]
    T2[Lambda target]
  end
  C --> S1
  C --> S2
  S1 --> T1
  S2 --> T2
```

| Term | Meaning |
|---|---|
| Service network | Logical group of services that clients can reach |
| Service | An application with listeners and rules |
| Target group | EC2, IP addresses, Lambda, ALB or Kubernetes pods |
| Auth policy | IAM-based control of who may call |
| Resource gateway | Gives access to TCP resources such as databases |

**Use for:** microservices, multi-account applications, path-based or weighted routing between services.

---

## 3. Gateway endpoint (S3 and DynamoDB)

A gateway endpoint lets private instances reach S3 or DynamoDB **without an internet gateway or NAT gateway**. It adds a route to your route table and has no additional charge.

```mermaid
flowchart LR
  subgraph VPC
    subgraph PS[Private subnet]
      EC2[EC2 instance]
    end
    RT[Route table: prefix list to vpce]
    GE[Gateway endpoint]
  end
  EC2 --> RT --> GE
  GE --> S3[Amazon S3]
  GE --> DDB[DynamoDB]
```

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxx \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.ap-south-1.s3 \
  --route-table-ids rtb-xxxx
```

For DynamoDB, use `com.amazonaws.ap-south-1.dynamodb`.

| | Gateway endpoint | Interface endpoint (PrivateLink) |
|---|---|---|
| Services | S3, DynamoDB | Many, including S3 and DynamoDB |
| How it works | Route table entry | Network interface with a private IP |
| Cost | No additional charge | Hourly and data charges |
| From on-premises | No | Yes, over VPN or Direct Connect |

---

## 4. AWS Cloud WAN

Cloud WAN builds a **global network from one policy document**. You define segments (for example prod and dev), and AWS creates the connections between Regions.

```mermaid
flowchart TB
  P[Core network policy] --> CN
  subgraph CN[Cloud WAN core network]
    E1[Edge: Mumbai] <--> E2[Edge: N. Virginia]
    E2 <--> E3[Edge: Frankfurt]
    E1 <--> E3
  end
  V1[VPC prod] --- E1
  V2[VPC dev] --- E2
  O[Office via VPN or SD-WAN] --- E3
```

| Term | Meaning |
|---|---|
| Global network | Top-level container |
| Core network | The AWS-managed network |
| Core network edge | Regional connection point |
| Segment | Isolated routing domain |
| Attachment | VPC, VPN, Connect or Transit Gateway route table |

**Cloud WAN vs Transit Gateway:** Transit Gateway is a Regional hub that you peer and route yourself. Cloud WAN manages many Regions centrally.

---

## 5. Amazon CloudFront

CloudFront is a **content delivery network (CDN)**. Users get content from a nearby edge location, which lowers latency and load on your origin.

```mermaid
sequenceDiagram
  participant U as User
  participant E as CloudFront edge
  participant O as Origin (S3 or ALB)
  U->>E: GET /image.png
  alt Cached (hit)
    E-->>U: Return from cache
  else Not cached (miss)
    E->>O: Fetch object
    O-->>E: Object
    E-->>U: Return and cache
  end
```

| Feature | Purpose |
|---|---|
| Origin | S3, ALB, EC2, VPC origin or any HTTP server |
| Cache behavior | Rules by path, such as `/images/*` |
| TTL | How long objects stay cached |
| Origin Access Control | Keeps the S3 bucket private |
| AWS WAF and Shield | Protection against attacks |
| CloudFront Functions / Lambda@Edge | Run code at the edge |

Clear cached files:

```bash
aws cloudfront create-invalidation --distribution-id EXXXXXXXX --paths "/*"
```

---

## How they fit together

```mermaid
flowchart LR
  U[Users] --> CF[CloudFront] --> ALB[Load balancer] --> APP[App in VPC]
  APP --> LAT[VPC Lattice] --> SVC[Other services]
  APP --> GE[Gateway endpoint] --> DATA[S3 / DynamoDB]
  APP -. logged by .-> FL[Flow Logs]
  APP --- WAN[Cloud WAN] --- DC[Other Regions and offices]
```
