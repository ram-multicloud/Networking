# AWS ELB and Auto Scaling: Concepts and Hands-on Lab

## Network Layers (OSI Model)

The OSI model splits network communication into 7 layers. Load balancer types are named after the layer they work at.

| Layer | Name | What it does | Examples | Data unit | AWS examples |
|---|---|---|---|---|---|
| 7 | Application | Services used by applications | HTTP, HTTPS, DNS, SSH | Data | ALB, WAF |
| 6 | Presentation | Format, encryption, compression | TLS/SSL, JPEG | Data | ACM certificates (TLS) |
| 5 | Session | Opens, manages and closes sessions | RPC, NetBIOS | Data | |
| 4 | Transport | End-to-end delivery using ports | TCP, UDP | Segment / datagram | NLB, security groups |
| 3 | Network | IP addressing and routing | IP, ICMP | Packet | VPC, route tables, GWLB |
| 2 | Data Link | Delivery within a local network | Ethernet, MAC, ARP | Frame | Network interface (MAC address) |
| 1 | Physical | Signals over cable or radio | Fibre, copper, Wi-Fi | Bits | AWS data centre hardware |

The AWS column is a study aid. Several services touch more than one layer, and TLS is often placed between layers 4 and 7.

```mermaid
flowchart TD
    L7[7 Application] --> L6[6 Presentation]
    L6 --> L5[5 Session]
    L5 --> L4[4 Transport]
    L4 --> L3[3 Network]
    L3 --> L2[2 Data Link]
    L2 --> L1[1 Physical]
```

### How data travels

The sender adds a header at each layer (encapsulation). The receiver removes them in reverse order.

```mermaid
flowchart LR
    D[HTTP data] --> S[+ TCP header: port 80]
    S --> P[+ IP header: IP address]
    P --> F[+ Ethernet header: MAC address]
    F --> B[Bits on the wire]
```

### OSI and TCP/IP models

| TCP/IP layer | OSI layers |
|---|---|
| Application | 5, 6, 7 |
| Transport | 4 |
| Internet | 3 |
| Network access | 1, 2 |

### Layers and load balancers

```mermaid
flowchart LR
    A[Layer 7: URL, host, headers] --> ALB[Application LB]
    T[Layer 4: IP and port] --> NLB[Network LB]
    N[Layer 3: IP packets] --> GW[Gateway LB]
```

---

## Part A: Concepts

### A1. Elastic Load Balancing (ELB)

ELB spreads incoming traffic across multiple targets in one or more Availability Zones (AZs) and sends requests only to healthy ones.

| Type | Layer | Protocols | Use it for |
|---|---|---|---|
| Application (ALB) | 7 | HTTP, HTTPS, gRPC | Websites and APIs |
| Network (NLB) | 4 | TCP, UDP, TLS, QUIC | High throughput, static IPs |
| Gateway (GWLB) | 3 | IP traffic | Firewall appliances |
| Classic (CLB) | 4 and 7 | HTTP, HTTPS, TCP, SSL | Legacy only |

```mermaid
flowchart TD
    Q{What traffic?} -->|HTTP / HTTPS| ALB[Application LB]
    Q -->|TCP / UDP| NLB[Network LB]
    Q -->|Through firewall appliances| GWLB[Gateway LB]
```

**ALB building blocks**

```mermaid
flowchart LR
    C[Client] --> L[Listener :80]
    L --> R[Rule]
    R --> TG[Target group + health check]
    TG --> I1[EC2]
    TG --> I2[EC2]
```

### A2. Scaling

| Type | Meaning | Example |
|---|---|---|
| Vertical | Make one server bigger or smaller | t3.micro to t3.large |
| Horizontal | Add or remove servers | 2 instances to 4 |

Auto Scaling does horizontal scaling.

```mermaid
flowchart LR
    subgraph Vertical
        A[Small server] --> B[Bigger server]
    end
    subgraph Horizontal
        C[1 server] --> D[3 servers]
    end
```

### A3. Auto Scaling Group (ASG)

- **Minimum:** never fewer than this
- **Desired:** how many should run now
- **Maximum:** never more than this

| Scaling policy | How it works |
|---|---|
| Manual | You change the desired count |
| Target tracking | Keeps a metric near a target, such as 50% CPU |
| Step | Adds more instances the further an alarm is breached |
| Simple | One action per alarm, then a cooldown |
| Scheduled | Scales at set times |
| Predictive | Forecasts load from past patterns |

---

## Part B: Hands-on lab

### Target architecture

```mermaid
flowchart TD
    U[Users] -->|HTTP 80| ALB[Application Load Balancer]
    subgraph VPC
        ALB
        subgraph ASG[Auto Scaling Group: min 2, max 4]
            E1[Apache EC2 - AZ a]
            E2[Apache EC2 - AZ b]
        end
    end
    ALB --> E1
    ALB --> E2
    CW[CloudWatch: average CPU] -->|scale out / in| ASG
```

### Workflow

```mermaid
flowchart LR
    S1[1 Security groups] --> S2[2 Launch EC2]
    S2 --> S3[3 Apache + HTML]
    S3 --> S4[4 Create AMI]
    S4 --> S5[5 Launch template]
    S5 --> S6[6 Target group + ALB]
    S6 --> S7[7 Auto Scaling group]
    S7 --> S8[8 Test]
```

> **Cost:** ALB, EC2, public IPv4 addresses and EBS snapshots can be charged. Do the cleanup step when you finish.

### Step 1: Create security groups

EC2 console > **Security Groups** > **Create security group** (default VPC).

| Name | Inbound rule | Source |
|---|---|---|
| `alb-sg` | HTTP 80 | 0.0.0.0/0 |
| `web-sg` | HTTP 80 | `alb-sg` |
| `web-sg` | HTTP 80 (temporary, for testing) | My IP |
| `web-sg` | SSH 22 | My IP |

### Step 2: Launch the base EC2 instance

- **Name:** `web-base`
- **AMI:** Ubuntu Server LTS (24.04 or newer)
- **Instance type:** `t3.micro`
- **Key pair:** create or select one
- **Network:** default VPC, auto-assign public IP enabled
- **Security group:** `web-sg`

Connect:

```bash
chmod 400 mykey.pem
ssh -i mykey.pem ubuntu@<PUBLIC_IP>
```

If you use EC2 Instance Connect in the browser instead, the SSH rule must also allow the EC2 Instance Connect IP range for your Region.

### Step 3: Install Apache2 and deploy the HTML template

```bash
sudo apt update
sudo apt install -y apache2
sudo systemctl enable --now apache2
sudo systemctl status apache2
```

Create the template:

```bash
sudo tee /var/www/html/index.template.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My AWS Web App</title>
  <style>
    body { font-family: Arial, sans-serif; background: #232f3e; color: #fff; text-align: center; padding: 60px 16px; }
    .card { background: #fff; color: #232f3e; max-width: 480px; margin: auto; padding: 30px; border-radius: 10px; }
    h1 { color: #ff9900; }
  </style>
</head>
<body>
  <div class="card">
    <h1>Hello from AWS!</h1>
    <p>Served by Apache2 behind a load balancer</p>
    <p><b>Instance ID:</b> __INSTANCE_ID__</p>
    <p><b>Availability Zone:</b> __AZ__</p>
  </div>
</body>
</html>
EOF

sudo cp /var/www/html/index.template.html /var/www/html/index.html
```

Open `http://<PUBLIC_IP>` in a browser. The placeholders are filled in by user data in Step 5.

### Step 4: Create the AMI

An AMI is a saved image of the server, used to launch identical copies.

1. EC2 > **Instances** > select `web-base`
2. **Actions** > **Image and templates** > **Create image**
3. **Image name:** `apache-web-ami-v1`
4. **Create image**, then wait until **AMIs** shows **Available**

```mermaid
flowchart LR
    B[web-base EC2] -->|Create image| AMI[apache-web-ami-v1]
    AMI --> N1[New EC2]
    AMI --> N2[New EC2]
```

### Step 5: Create a launch template

EC2 > **Launch Templates** > **Create launch template**

- **Name:** `web-lt`
- **AMI:** My AMIs > `apache-web-ami-v1`
- **Instance type:** `t3.micro`
- **Key pair:** your key
- **Security group:** `web-sg`
- **Advanced details > User data:**

```bash
#!/bin/bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/availability-zone)

sed -e "s/__INSTANCE_ID__/$ID/" -e "s/__AZ__/$AZ/" \
  /var/www/html/index.template.html > /var/www/html/index.html

systemctl restart apache2
```

### Step 6: Create the target group and ALB

**Target group** (EC2 > Target Groups > Create)

- **Target type:** Instances
- **Name:** `web-tg`
- **Protocol / port:** HTTP 80
- **Health check path:** `/`
- Do not register any instances; the ASG will do it.

**Load balancer** (EC2 > Load Balancers > Create > Application Load Balancer)

- **Name:** `web-alb`
- **Scheme:** Internet-facing
- **Mappings:** default VPC, at least 2 AZs
- **Security group:** `alb-sg`
- **Listener:** HTTP 80 > forward to `web-tg`

### Step 7: Create the Auto Scaling group

EC2 > **Auto Scaling Groups** > **Create**

1. **Name:** `web-asg`, launch template `web-lt`
2. **Network:** default VPC, the same AZs as the ALB
3. **Load balancing:** attach to existing target group `web-tg`
4. **Health checks:** turn on **Elastic Load Balancing health checks**, grace period 300 seconds
5. **Size:** desired 2, minimum 2, maximum 4
6. **Scaling policy:** Target tracking, average CPU utilization, target 50
7. **Create**

### Step 8: Test

**Load balancing**

1. Target group > **Targets**: wait for both to show **healthy**.
2. Copy the ALB **DNS name** and open `http://<ALB-DNS-NAME>`.
3. Refresh several times. The instance ID should change.

```mermaid
sequenceDiagram
    participant U as Browser
    participant A as ALB
    participant E1 as EC2-1
    participant E2 as EC2-2
    U->>A: Request 1
    A->>E1: Forward
    E1-->>U: Page with ID 1
    U->>A: Request 2
    A->>E2: Forward
    E2-->>U: Page with ID 2
```

**Self-healing:** terminate one instance. The ASG launches a replacement.

**Scale out:** SSH into **each** running instance in the group and run:

```bash
sudo apt update && sudo apt install -y stress
stress --cpu 2 --timeout 600
```

Watch the ASG **Activity** tab. New instances appear after a few minutes. After the load stops, scale-in takes longer, often 15 minutes or more.

```mermaid
flowchart LR
    H[CPU above 50%] --> O[Scale out: add instances]
    L[CPU well below 50%] --> I[Scale in: remove instances]
```

### Step 9: Cleanup

Delete in this order:

1. Auto Scaling group
2. Load balancer
3. Target group
4. `web-base` instance
5. Launch template
6. AMI (deregister), then its EBS snapshot
7. Security groups

## Troubleshooting

| Problem | Check |
|---|---|
| Targets unhealthy | `web-sg` allows port 80 from `alb-sg`; Apache is running |
| 503 error | No registered targets in `web-tg` |
| Page shows `__INSTANCE_ID__` through the ALB | User data missing; see `/var/log/cloud-init-output.log` |
| Browser times out | Use `http://`, and check `alb-sg` |
