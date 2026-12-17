# Scaling in AWS and Azure

---

## 1. What scaling means

**Scaling** is changing the amount of compute, memory, storage or throughput to match demand.

| Term | Meaning |
|---|---|
| Scalability | The system *can* handle more load when resources are added |
| Elasticity | Resources are added **and removed** automatically as load changes |
| High availability | The system keeps working when a component fails |

```mermaid
mindmap
  root((Scaling))
    Direction
      Vertical
      Horizontal
      Diagonal
    Trigger
      Manual
      Scheduled
      Dynamic
      Predictive
    Layer
      Compute
      Containers
      Serverless
      Database
      Storage
```

---

## 2. Vertical scaling (scale up / down)

Make **one** machine bigger or smaller by changing CPU, RAM, disk or network capacity.

```mermaid
flowchart LR
    A["VM: 2 vCPU, 8 GB"] -- "Scale up" --> B["VM: 8 vCPU, 32 GB"]
    B -- "Scale down" --> A
```

| Pros | Cons |
|---|---|
| Simple, usually no code changes | Has a hard upper limit (largest size) |
| Suits stateful and legacy apps | Usually needs a restart (downtime) |
| No load balancer needed | Single point of failure |

**Examples**

- **AWS:** change `t3.medium` to `m7i.2xlarge`; change an RDS instance class
- **Azure:** resize `Standard_D2s_v5` to `Standard_D8s_v5`; move to a higher App Service plan tier

```bash
# AWS: an EBS-backed instance must be stopped to change its type
aws ec2 stop-instances --instance-ids i-0123456789abcdef0
aws ec2 wait instance-stopped --instance-ids i-0123456789abcdef0
aws ec2 modify-instance-attribute --instance-id i-0123456789abcdef0 \
    --instance-type '{"Value":"m7i.2xlarge"}'
aws ec2 start-instances --instance-ids i-0123456789abcdef0

# Azure: resizing a running VM restarts it
az vm resize --resource-group my-rg --name my-vm --size Standard_D8s_v5
```

---

## 3. Horizontal scaling (scale out / in)

Add or remove **instances** and spread traffic across them.

```mermaid
flowchart TB
    U["Users"] --> LB["Load balancer"]
    LB --> V1["Instance 1"]
    LB --> V2["Instance 2"]
    LB --> V3["Instance 3"]
    LB -. "added on scale out" .-> V4["Instance 4"]
```

| Pros | Cons |
|---|---|
| Very high ceiling | App should be stateless |
| Fault tolerant across zones | Needs load balancing |
| No downtime when adding instances | More moving parts to monitor |

**Making an app stateless**

```mermaid
flowchart LR
    LB["Load balancer"] --> A1["App 1"]
    LB --> A2["App 2"]
    A1 --> S[("Session cache: ElastiCache or Azure Managed Redis")]
    A2 --> S
    A1 --> F[("Files: S3 or Blob Storage")]
    A2 --> F
```

---

## 4. Diagonal scaling

Combine both: scale **up** to an efficient instance size, then scale **out** with copies of that size.

```mermaid
flowchart LR
    A["1 small VM"] -- "scale up" --> B["1 medium VM"]
    B -- "scale out" --> C["4 medium VMs"]
```

Use it when very small instances are inefficient (for example, a JVM app that needs a minimum amount of memory).

---

## 5. Scaling methods and policies

| Method | How it works | Best for |
|---|---|---|
| Manual | A person changes the capacity | Testing, rare changes |
| Scheduled | Changes at set times | Office hours, planned sales |
| Dynamic (reactive) | Responds to live metrics | Variable traffic |
| Predictive | Forecasts from history and scales early | Repeating daily or weekly patterns |

### Dynamic policy styles

| Style | Example | Notes |
|---|---|---|
| Target tracking | Keep average CPU at 50% | Simplest; a good default in AWS |
| Step scaling | CPU 60-80%: add 1; above 80%: add 3 | Reacts harder to bigger spikes |
| Simple scaling | CPU above 70%: add 1, then wait | Older style, uses a cooldown |
| Threshold rules | Azure: out above 70%, in below 30% | Always define both directions |

### The autoscaling loop

```mermaid
flowchart LR
    M["Collect metrics"] --> E{"Rule breached?"}
    E -- "No" --> M
    E -- "Above target" --> O["Scale out"]
    E -- "Below target" --> I["Scale in"]
    O --> W["Warm-up or cooldown"]
    I --> W
    W --> M
```

### Timeline of a traffic spike

```mermaid
sequenceDiagram
    participant U as Users
    participant A as App fleet
    participant M as Monitoring
    participant S as Autoscaler
    U->>A: Traffic spike
    A->>M: CPU and request metrics
    M->>S: Threshold breached
    S->>A: Launch new instances
    Note over A: Boot, configure, pass health checks
    A->>U: Extra capacity serves traffic
```

The gap between the spike and the new capacity is why **headroom**, **predictive scaling** and **pre-warmed instances** matter.

---

## 6. AWS compute scaling

### 6.1 EC2 Auto Scaling

| Component | Purpose |
|---|---|
| Launch template | What to launch (AMI, type, security groups, user data) |
| Auto Scaling group (ASG) | Minimum, desired and maximum count, subnets |
| Scaling policy | When to change the desired count |
| Health checks | Replace unhealthy instances |
| Lifecycle hooks | Run actions before launch or termination completes |
| Warm pool | Pre-initialised instances for faster scale out |

```mermaid
flowchart TB
    R["Route 53"] --> ALB["Application Load Balancer"]
    CW["CloudWatch metrics and alarms"] --> P["Scaling policy"]
    P --> ASG
    LT["Launch template"] --> ASG
    subgraph ASG["Auto Scaling group: min 2, max 10"]
        E1["EC2 in AZ-a"]
        E2["EC2 in AZ-b"]
        E3["EC2 in AZ-c"]
    end
    ALB --> E1
    ALB --> E2
    ALB --> E3
```

```bash
# Target tracking: keep average CPU near 50%
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-asg \
  --policy-name cpu50 \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ASGAverageCPUUtilization"},
    "TargetValue": 50.0
  }'

# Scheduled: raise capacity on weekday mornings (cron is UTC unless a time zone is set)
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name web-asg \
  --scheduled-action-name weekday-morning \
  --recurrence "0 9 * * MON-FRI" \
  --time-zone "Asia/Kolkata" \
  --min-size 4 --max-size 10 --desired-capacity 6
```

### 6.2 Other AWS scaling services

| Service | What it scales |
|---|---|
| Application Auto Scaling | ECS tasks, DynamoDB, Aurora replicas, Lambda provisioned concurrency and more |
| AWS Auto Scaling (scaling plans) | Coordinates scaling across several resources |
| Elastic Beanstalk | Manages an ASG for your application |

---

## 7. Azure compute scaling

### 7.1 Virtual Machine Scale Sets (VMSS)

| Feature | Detail |
|---|---|
| Orchestration | Flexible (recommended for new work) or Uniform |
| Autoscale | Managed through Azure Monitor |
| Triggers | Metric rules, schedules, predictive (CPU based, scale out only) |
| Zones | Instances can spread across availability zones |
| Scale-in policy | Controls which VMs are removed first |

```mermaid
flowchart TB
    FD["Azure Front Door"] --> AG["Application Gateway"]
    AM["Azure Monitor metrics"] --> AS["Autoscale settings"]
    AS --> VMSS
    subgraph VMSS["VM Scale Set: min 2, max 10"]
        V1["VM in zone 1"]
        V2["VM in zone 2"]
        V3["VM in zone 3"]
    end
    AG --> V1
    AG --> V2
    AG --> V3
```

```bash
az monitor autoscale create -g my-rg --resource my-vmss \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --name web-autoscale --min-count 2 --max-count 10 --count 2

az monitor autoscale rule create -g my-rg --autoscale-name web-autoscale \
  --condition "Percentage CPU > 70 avg 5m" --scale out 2

az monitor autoscale rule create -g my-rg --autoscale-name web-autoscale \
  --condition "Percentage CPU < 30 avg 10m" --scale in 1
```

### 7.2 App Service

| Action | Meaning |
|---|---|
| Scale up | Move the plan to a bigger pricing tier |
| Scale out (manual) | Set the instance count |
| Autoscale rules | Metric or schedule rules (Standard tier and above) |
| Automatic scaling | Platform scales on HTTP traffic (supported Premium tiers) |

```mermaid
flowchart LR
    subgraph UP["Scale up: change tier"]
        S1["S1"] --> P1["P1v3"]
    end
    subgraph OUT["Scale out: add instances"]
        I1["Instance 1"] ~~~ I2["Instance 2"] ~~~ I3["Instance 3"]
    end
```

---

## 8. Container scaling (EKS and AKS)

Containers scale at **two levels**: pods (the application) and nodes (the machines).

| Scaler | What it changes | EKS | AKS |
|---|---|---|---|
| HPA | Number of pods | Yes | Yes |
| VPA | CPU and memory requests per pod | Yes | Yes |
| KEDA | Pods based on events such as queue length | Install it | Managed add-on |
| Cluster Autoscaler | Number of nodes in node groups or pools | Yes | Yes |
| Node provisioning | Picks suitable node sizes on demand | Karpenter, EKS Auto Mode | Node auto-provisioning |

```mermaid
flowchart TB
    T["Load rises"] --> H["HPA or KEDA adds pods"]
    H --> Q{"Room on existing nodes?"}
    Q -- "Yes" --> R["Pods run"]
    Q -- "No" --> P["Pods stay Pending"]
    P --> C["Cluster Autoscaler or Karpenter adds nodes"]
    C --> R
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

Do not let HPA and VPA both act on the same CPU or memory metric.

**Other container options:** Amazon ECS Service Auto Scaling (with Fargate or EC2) and Azure Container Apps (KEDA-based, can scale to zero).

---

## 9. Serverless scaling

The platform adds execution environments as requests or events arrive.

```mermaid
flowchart LR
    R["Requests or events"] --> P["Serverless platform"]
    P --> F1["Instance 1"]
    P --> F2["Instance 2"]
    P --> F3["Instance N"]
    P -. "idle" .-> Z["Scale to zero"]
```

| Topic | AWS Lambda | Azure Functions |
|---|---|---|
| Unit of scale | Execution environment (one request at a time by default) | Instance (can handle several executions) |
| Reducing cold starts | Provisioned concurrency, SnapStart | Always-ready instances (Flex Consumption), pre-warmed (Premium) |
| Limiting scale | Reserved concurrency | Maximum instance count |
| Plans | Pay per use, with optional provisioned capacity | Flex Consumption, Premium, Dedicated, Consumption (legacy) |

Protect downstream systems: a fast-scaling function can exhaust database connections. Use a concurrency limit, a queue, or a proxy such as **RDS Proxy**.

---

## 10. Database scaling

### 10.1 Techniques

```mermaid
flowchart TB
    APP["Application"] --> C[("Cache")]
    APP -- "writes" --> PR[("Primary")]
    APP -- "reads" --> RR1[("Read replica 1")]
    APP -- "reads" --> RR2[("Read replica 2")]
    PR -. "replication" .-> RR1
    PR -. "replication" .-> RR2
```

| Technique | Helps with | Trade-off |
|---|---|---|
| Vertical | Reads and writes | Size limit, possible brief outage |
| Read replicas | Reads | Replica lag |
| Caching | Repeated reads | Cache invalidation |
| Partitioning or sharding | Writes and data size | Complex queries, key design |
| Serverless capacity | Variable load | Cost needs watching |

### 10.2 Sharding

```mermaid
flowchart TB
    A["Application"] --> R["Router: hash of customer_id"]
    R --> S1[("Shard 1")]
    R --> S2[("Shard 2")]
    R --> S3[("Shard 3")]
```

A good shard key spreads load evenly. A poor key creates a **hot partition**.

### 10.3 Service mapping

| Need | AWS | Azure |
|---|---|---|
| Relational, vertical | RDS instance class | Azure SQL vCores or DTUs |
| Read scaling | RDS and Aurora replicas | Read replicas, read scale-out |
| Serverless relational | Aurora Serverless v2 | Azure SQL Database serverless |
| Very large relational | Aurora | Azure SQL Hyperscale |
| Shared capacity | Not a direct equivalent | Elastic pools |
| NoSQL | DynamoDB on-demand or auto scaling | Cosmos DB autoscale or serverless |
| Cache | ElastiCache | Azure Managed Redis |

Note: **RDS Multi-AZ with a single standby is for availability**, not read scaling.

---

## 11. Storage, network and messaging

| Layer | AWS | Azure |
|---|---|---|
| Object storage | S3 scales automatically | Blob Storage scales within account limits |
| Block storage | EBS Elastic Volumes (grow size, change performance) | Managed Disks (grow size, change tier) |
| File storage | EFS grows and shrinks automatically | Azure Files (quota or provisioned capacity) |
| Load balancing | ALB, NLB | Application Gateway, Load Balancer |
| CDN and global entry | CloudFront, Global Accelerator | Front Door |
| Queues and streams | SQS, Kinesis | Service Bus, Event Hubs |

### Queue-based load levelling

```mermaid
flowchart LR
    P["Producers"] --> Q["Queue: SQS or Service Bus"]
    Q --> W1["Worker 1"]
    Q --> W2["Worker 2"]
    Q --> WN["Worker N"]
    Q -. "queue depth" .-> AS["Autoscaler"]
    AS -. "adds or removes workers" .-> WN
```

The queue absorbs spikes, so workers can scale at a safe rate. Scale on **backlog per worker** or message age rather than CPU.

---

## 12. Reference architectures

### AWS

```mermaid
flowchart TB
    U["Users"] --> CF["CloudFront"]
    CF --> S3["S3: static files"]
    CF --> ALB["ALB"]
    ALB --> ASG["EC2 Auto Scaling group across AZs"]
    ASG --> EC[("ElastiCache")]
    ASG --> AU[("Aurora writer")]
    ASG --> AR[("Aurora replicas, auto scaled")]
    ASG --> SQS["SQS queue"]
    SQS --> L["Lambda workers"]
```

### Azure

```mermaid
flowchart TB
    U["Users"] --> FD["Front Door"]
    FD --> BL["Blob Storage: static files"]
    FD --> AG["Application Gateway"]
    AG --> VM["VM Scale Set across zones"]
    VM --> RD[("Azure Managed Redis")]
    VM --> SQL[("Azure SQL primary")]
    VM --> RS[("Read replica")]
    VM --> SB["Service Bus queue"]
    SB --> FN["Azure Functions workers"]
```

---

## 13. Comparison and decision guide

### Vertical vs horizontal

| Factor | Vertical | Horizontal |
|---|---|---|
| Change | Bigger machine | More machines |
| Downtime | Often | Usually none |
| Limit | Largest size | Quotas and architecture |
| Availability | No improvement | Improves |
| App changes | Few | May need to be stateless |

### AWS and Azure equivalents

| Concept | AWS | Azure |
|---|---|---|
| VM autoscaling | EC2 Auto Scaling group | Virtual Machine Scale Sets |
| Instance definition | Launch template | Scale set VM profile |
| Metrics | CloudWatch | Azure Monitor |
| Web app platform | Elastic Beanstalk | App Service |
| Kubernetes | EKS | AKS |
| Functions | Lambda | Functions |

### Which should I use?

```mermaid
flowchart TB
    A{"Is the workload event driven and short lived?"}
    A -- "Yes" --> S["Serverless: Lambda or Functions"]
    A -- "No" --> B{"Containerised?"}
    B -- "Yes" --> C["ECS, EKS, AKS or Container Apps"]
    B -- "No" --> D{"Can it run as multiple copies?"}
    D -- "Yes" --> E["Horizontal: ASG, VMSS or App Service"]
    D -- "No" --> F["Vertical now, plan to remove state"]
```

---

## 14. Best practices and common mistakes

**Do**

- Run at least 2 instances across 2 or more zones for production
- Scale out quickly and scale in slowly
- Choose a metric that reflects load (CPU, requests per target, queue backlog)
- Use health checks and graceful shutdown (connection draining)
- Pre-build images so new instances start faster
- Set sensible maximums and budget alerts
- Load test to confirm the policies work
- Check service quotas before a big event

**Avoid**

- Scale-out rules with no matching scale-in rule
- Thresholds too close together, which causes **flapping**
- Storing sessions or uploads on local disk
- Scaling the web tier while the database is the bottleneck
- Relying on reactive scaling alone for sharp, predictable spikes

### Quick interview summary

| Question | Short answer |
|---|---|
| Scale up vs scale out? | Bigger machine vs more machines |
| Scalability vs elasticity? | Ability to grow vs automatic grow and shrink |
| Why stateless? | Any instance can serve any request |
| Target tracking? | Holds a metric near a chosen value |
| Cooldown? | Wait period that stops over-reacting |
