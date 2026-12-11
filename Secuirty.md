# Network Security in AWS and Azure

## 1. Overview

| Feature | AWS Security Group (SG) | AWS Network ACL (NACL) | Azure Network Security Group (NSG) |
|---|---|---|---|
| Applies to | Network interface (EC2, RDS, etc.) | Subnet | Subnet and/or network interface |
| State | Stateful | Stateless | Stateful |
| Rules | Allow only | Allow and Deny | Allow and Deny |
| Evaluation | All rules combined | Lowest rule number first, first match wins | Lowest priority number first, first match wins |
| New custom one | No inbound, all outbound | Denies all | Has built-in default rules |

**Stateful:** reply traffic is allowed automatically.
**Stateless:** you must allow both the request and the reply.

Azure has no service called NACL. An NSG on a subnet fills that role.

## 2. Diagrams

### AWS traffic path

```mermaid
flowchart LR
    I((Internet)) --> IGW[Internet Gateway]
    IGW --> RT[Route table]
    subgraph VPC
        RT --> N
        subgraph Subnet["Public subnet"]
            N[NACL: subnet boundary] --> S[Security Group: instance]
            S --> E[EC2]
        end
    end
```

### Azure traffic path (inbound)

```mermaid
flowchart LR
    I((Internet)) --> P[Public IP]
    subgraph VNet
        P --> A
        subgraph Subnet
            A[Subnet NSG] --> B[NIC NSG]
            B --> V[Virtual machine]
        end
    end
```

Outbound traffic is checked in the reverse order: NIC NSG, then subnet NSG.

### Stateful and stateless

```mermaid
sequenceDiagram
    participant C as Client
    participant N as NACL (stateless)
    participant S as SG (stateful)
    participant W as Web server
    C->>N: Request to port 443
    N->>S: Inbound rule allows 443
    S->>W: Inbound rule allows 443
    W->>S: Reply
    S->>N: Allowed automatically
    N->>C: Needs outbound rule for ports 1024-65535
```

## 3. Example goal

A web server that accepts HTTP (80) and HTTPS (443) from anyone, and SSH (22) only from your IP.

Replace values in `<angle brackets>` with your own. You need an existing VPC or VNet and subnet.

## 4. Create an AWS Security Group

### Console
1. Open **VPC** > **Security groups** > **Create security group**.
2. Enter a name (`web-sg`), a description, and select your VPC.
3. Add inbound rules:

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |
| SSH | 22 | `<your-ip>/32` |

4. Keep the default outbound rule and select **Create security group**.
5. Attach it: **EC2** > select the instance > **Actions** > **Security** > **Change security groups**.

### CLI
```bash
aws ec2 create-security-group --group-name web-sg \
  --description "Web server" --vpc-id <vpc-id>

aws ec2 authorize-security-group-ingress --group-id <sg-id> \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id <sg-id> \
  --protocol tcp --port 443 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id <sg-id> \
  --protocol tcp --port 22 --cidr <your-ip>/32

# Replaces all groups on the instance
aws ec2 modify-instance-attribute --instance-id <instance-id> --groups <sg-id>
```

## 5. Create an AWS Network ACL

### Rules to add

| Direction | Rule # | Port | Source / Destination | Action |
|---|---|---|---|---|
| Inbound | 100 | 80 | 0.0.0.0/0 | Allow |
| Inbound | 110 | 443 | 0.0.0.0/0 | Allow |
| Inbound | 120 | 22 | `<your-ip>/32` | Allow |
| Inbound | 130 | 1024-65535 | 0.0.0.0/0 | Allow |
| Outbound | 100 | 80 | 0.0.0.0/0 | Allow |
| Outbound | 110 | 443 | 0.0.0.0/0 | Allow |
| Outbound | 120 | 1024-65535 | 0.0.0.0/0 | Allow |

Inbound rule 130 lets in replies to connections your server starts, such as software updates. It also opens any service listening on those ports at the NACL layer, so the Security Group must stay tight.

### Console
1. Open **VPC** > **Network ACLs** > **Create network ACL**.
2. Enter a name (`web-nacl`) and select your VPC.
3. Under **Inbound rules** > **Edit inbound rules**, add the inbound rows.
4. Under **Outbound rules** > **Edit outbound rules**, add the outbound rows.
5. Under **Subnet associations** > **Edit subnet associations**, select your subnet.

Associate the subnet last, so traffic is not blocked while rules are missing.

### CLI
```bash
aws ec2 create-network-acl --vpc-id <vpc-id>
ACL=<nacl-id>

# add <direction> <rule-number> <from-port> <to-port> <cidr>
add() {
  aws ec2 create-network-acl-entry --network-acl-id $ACL $1 \
    --rule-number $2 --protocol tcp --port-range From=$3,To=$4 \
    --cidr-block $5 --rule-action allow
}

add --ingress 100 80   80    0.0.0.0/0
add --ingress 110 443  443   0.0.0.0/0
add --ingress 120 22   22    <your-ip>/32
add --ingress 130 1024 65535 0.0.0.0/0
add --egress  100 80   80    0.0.0.0/0
add --egress  110 443  443   0.0.0.0/0
add --egress  120 1024 65535 0.0.0.0/0

# Find the subnet's current association ID
aws ec2 describe-network-acls \
  --filters Name=association.subnet-id,Values=<subnet-id> \
  --query "NetworkAcls[0].Associations[?SubnetId=='<subnet-id>'].NetworkAclAssociationId" \
  --output text

aws ec2 replace-network-acl-association \
  --association-id <association-id> --network-acl-id $ACL
```

## 6. Create an Azure NSG

### Portal
1. Search for **Network security groups** > **Create**.
2. Choose the subscription, resource group, name (`web-nsg`) and the same region as your VNet.
3. Select **Review + create** > **Create**.
4. Open the NSG > **Inbound security rules** > **Add**:

| Priority | Name | Port | Source | Action |
|---|---|---|---|---|
| 100 | Allow-HTTP | 80 | Any | Allow |
| 110 | Allow-HTTPS | 443 | Any | Allow |
| 120 | Allow-SSH | 22 | `<your-ip>/32` | Allow |

5. Attach it under **Subnets** > **Associate**, or **Network interfaces** > **Associate**.

### CLI
```bash
az network nsg create --resource-group <rg> --name web-nsg

az network nsg rule create -g <rg> --nsg-name web-nsg -n Allow-HTTP \
  --priority 100 --direction Inbound --access Allow --protocol Tcp \
  --destination-port-ranges 80 --source-address-prefixes Internet

az network nsg rule create -g <rg> --nsg-name web-nsg -n Allow-HTTPS \
  --priority 110 --direction Inbound --access Allow --protocol Tcp \
  --destination-port-ranges 443 --source-address-prefixes Internet

az network nsg rule create -g <rg> --nsg-name web-nsg -n Allow-SSH \
  --priority 120 --direction Inbound --access Allow --protocol Tcp \
  --destination-port-ranges 22 --source-address-prefixes <your-ip>/32

az network vnet subnet update -g <rg> --vnet-name <vnet> \
  --name <subnet> --network-security-group web-nsg
```

### Default rules

| Priority | Inbound | Outbound |
|---|---|---|
| 65000 | Allow from VirtualNetwork | Allow to VirtualNetwork |
| 65001 | Allow from AzureLoadBalancer | Allow to Internet |
| 65500 | Deny all | Deny all |

## 7. Test and troubleshoot

```bash
curl -I http://<public-ip>
ssh <user>@<public-ip>
```

A web server must be installed and running for the `curl` test to succeed.

If a connection fails, check:
- The server has a public IP and a route to the internet.
- **AWS:** both the SG and the NACL allow the traffic, including reply ports on the NACL.
- **Azure:** both the subnet NSG and the NIC NSG allow the traffic.
- The operating system firewall is not blocking the port.

## 8. Best practices

- Never open SSH (22) or RDP (3389) to the whole internet.
- Use SGs or NSGs as the main control, and NACLs as an extra subnet guard.
- Leave gaps between rule numbers (100, 110, 120) for later changes.
- Reference other SGs (AWS) or Application Security Groups (Azure) instead of IP addresses between app tiers.
- Enable VPC Flow Logs (AWS) or virtual network flow logs (Azure).
