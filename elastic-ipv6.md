# AWS Elastic IP (EIP)

## 1. What is an Elastic IP?

An **Elastic IP** is a static public IPv4 address that you allocate to your AWS account and attach to an EC2 instance (VM) or a network interface.

### The problem it solves

A normal EC2 public IP is **dynamic**. It changes every time you stop and start the instance. That breaks things that depend on a fixed address, such as DNS records, firewall allow-lists, SSH config and third-party whitelists.

An Elastic IP stays the same until you release it.

| | Auto-assigned public IP | Elastic IP |
|---|---|---|
| Changes on stop/start | Yes | No |
| Stays with your account | No | Yes, until released |
| Can move to another instance | No | Yes |
| Cost | Charged as public IPv4 | Charged as public IPv4 |

## 2. Key concepts

- **Regional:** an EIP belongs to one region. It cannot be used in another region.
- **One account, many addresses:** the default limit is 5 EIPs per region, and you can request more.
- **Remapping:** you can move an EIP from a failed instance to a healthy one. This is a simple failover method.
- **Attached to a network interface:** the EIP is associated with the instance's primary private IP by default.
- **Replaces the auto-assigned IP:** once you attach an EIP, the instance's earlier auto-assigned public IP is released and does not come back.
- **IPv4 only:** Elastic IPs are for IPv4 addresses.

## 3. Pricing

Check the AWS pricing page for current rates, as they change.

Since February 2024, AWS charges for **all public IPv4 addresses**, whether they are in use or idle. That includes an Elastic IP attached to a running instance. An unattached EIP is charged too, so release addresses you no longer need.

New accounts may get a free tier allowance for public IPv4 addresses. Confirm the current terms on the AWS pricing page.

## 4. Assign an Elastic IP: AWS Console

### Step 1: Allocate the address

1. Open the **EC2 console**.
2. Choose the correct **region** at the top right.
3. In the left menu, go to **Network & Security > Elastic IPs**.
4. Click **Allocate Elastic IP address**.
5. Keep **Amazon's pool of IPv4 addresses** selected.
6. Optionally add a tag, such as `Name = web-eip`.
7. Click **Allocate**.

### Step 2: Associate it with the instance

1. Select the new Elastic IP in the list.
2. Click **Actions > Associate Elastic IP address**.
3. Resource type: **Instance**.
4. Choose your instance from the list.
5. Choose the **private IP address** to associate. The primary private IP is the usual choice.
6. Leave **Allow this Elastic IP address to be reassociated** unchecked unless you want to move an address that is already in use.
7. Click **Associate**.

### Step 3: Verify

- Open the instance details page. The **Public IPv4 address** should now be the Elastic IP.
- Connect with SSH:

```bash
ssh -i ~/.ssh/my-key.pem ec2-user@<ELASTIC_IP>
```

## 5. Assign an Elastic IP: AWS CLI

### Allocate

```bash
aws ec2 allocate-address \
  --domain vpc \
  --region ap-south-1 \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=web-eip}]'
```

The output contains an `AllocationId` (for example `eipalloc-0abc123...`) and the `PublicIp`.

### Associate

```bash
aws ec2 associate-address \
  --region ap-south-1 \
  --instance-id i-0123456789abcdef0 \
  --allocation-id eipalloc-0abc1234567890def
```

### Check

```bash
aws ec2 describe-addresses --region ap-south-1
```

### Disassociate

```bash
aws ec2 disassociate-address \
  --region ap-south-1 \
  --association-id eipassoc-0abc1234567890def
```

### Release (stops the charges)

```bash
aws ec2 release-address \
  --region ap-south-1 \
  --allocation-id eipalloc-0abc1234567890def
```

Releasing is final. You may not get the same address back later.

## 6. Assign an Elastic IP: Terraform

```hcl
resource "aws_eip" "web" {
  domain = "vpc"

  tags = {
    Name = "web-eip"
  }
}

resource "aws_eip_association" "web" {
  instance_id   = aws_instance.web.id
  allocation_id = aws_eip.web.id
}
```

The `domain = "vpc"` argument applies to current AWS provider versions. Older versions used `vpc = true`.

## 7. Assign an Elastic IP: Ansible

Using the `amazon.aws.ec2_eip` module:

```yaml
- name: Allocate and attach an Elastic IP
  amazon.aws.ec2_eip:
    device_id: i-0123456789abcdef0
    region: ap-south-1
    state: present
  register: eip

- name: Show the address
  ansible.builtin.debug:
    msg: "Elastic IP is {{ eip.public_ip }}"
```

## 8. Move an EIP to another instance (failover)

Use this when an instance fails and you want a replacement to take over the same address.

Console: select the EIP, choose **Actions > Associate Elastic IP address**, pick the new instance, and tick **Allow this Elastic IP address to be reassociated**.

CLI:

```bash
aws ec2 associate-address \
  --region ap-south-1 \
  --instance-id i-0newinstance123456 \
  --allocation-id eipalloc-0abc1234567890def \
  --allow-reassociation
```

## 9. Requirements and checks

For the Elastic IP to work, make sure that:

- The instance is in a **public subnet**, meaning the subnet's route table has a route to an **Internet Gateway** (`0.0.0.0/0 -> igw-...`).
- The **security group** allows the traffic you need, for example TCP 22 for SSH or TCP 80/443 for web.
- The **network ACL** does not block the traffic.
- The OS firewall on the instance allows the traffic.

## 10. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Cannot connect after associating | Subnet has no route to an Internet Gateway, or the security group blocks the port |
| Instance not in the association list | EIP and instance are in different regions |
| `Resource.AlreadyAssociated` error | EIP is attached elsewhere. Use reassociation (`--allow-reassociation`) |
| SSH says host key changed | The address now points to a different server. Remove the old entry with `ssh-keygen -R <ip>` |
| Unexpected charge | An unattached EIP still costs money. List with `describe-addresses` and release what you don't need |
| `AddressLimitExceeded` | Regional EIP limit reached. Release unused ones or request a quota increase |

## 11. Best practices

- **Release unused EIPs.** An address you forgot about still costs money.
- **Tag your EIPs** so you know what each one is for.
- **Use DNS where possible.** For web apps, a load balancer with a DNS name is often better than pointing clients at an EIP.
- **Think about whether you need one.** Many workloads do not. A load balancer, NAT gateway or DNS name often does the job.
- **Don't rely on an EIP for security.** Use security groups to control access.
- **Consider IPv6** where your clients support it, as IPv6 addresses are not charged the same way.

## 12. What is IPv6?

**IPv6** is the newer version of the Internet Protocol. It was created because IPv4 addresses are running out.

| | IPv4 | IPv6 |
|---|---|---|
| Size | 32 bits | 128 bits |
| Total addresses | about 4.3 billion (2^32) | about 3.4 x 10^38 (2^128) |
| Written as | 4 decimal numbers: `203.0.113.25` | 8 groups of 4 hex digits: `2001:0db8:1234:1a00:0000:0000:0000:0001` |
| Separator | `.` | `:` |
| NAT needed | Usually | No |

### Writing IPv6 addresses shorter

Two rules:

1. Drop leading zeros in each group: `0db8` becomes `db8`, `0000` becomes `0`.
2. Replace **one** run of consecutive all-zero groups with `::`.

```
2001:0db8:1234:1a00:0000:0000:0000:0001
2001:db8:1234:1a00:0:0:0:1        (rule 1)
2001:db8:1234:1a00::1             (rule 2)
```

`::` can appear only once in an address, otherwise it is ambiguous.

> The examples in this file use `2001:db8::/32`, a range reserved for documentation. Your real AWS addresses will be different.

## 13. Why is IPv6 required?

- **IPv4 exhaustion.** There are not enough IPv4 addresses for every device. IPv6 has more than enough.
- **Cost.** AWS charges for every public IPv4 address, including Elastic IPs. IPv6 addresses are not charged the same way. Check the AWS pricing page for current details.
- **No NAT needed.** Every instance can have a globally unique address, so you don't need NAT tricks to share addresses. Security groups and route tables still control who can reach what.
- **Simpler networking.** There is no address overlap between VPCs or networks, which makes peering and routing easier.
- **Reach IPv6-only clients.** Some mobile networks and ISPs are IPv6-first or IPv6-only.
- **Compliance.** Some governments and large customers require IPv6 support.
- **Future-proofing.** New services and regions increasingly support IPv6.

IPv6 is not required for every workload. Many systems run fine on IPv4 only, and the usual setup is **dual-stack**, where a resource has both IPv4 and IPv6 addresses.

## 14. How the IPv6 range is calculated

### The prefix length

An IPv6 CIDR such as `2001:db8:1234:1a00::/56` has two parts:

- **Prefix (`/56`):** the number of leading bits that are fixed. This is the network part.
- **Remaining bits:** `128 - 56 = 72` bits that you can use freely.

```
Number of addresses = 2 ^ (128 - prefix length)
```

### Handy hex rule

- 1 hex digit = 4 bits
- 1 group (such as `1a00`) = 4 hex digits = 16 bits

| Prefix | Fixed hex digits | Groups fixed | Addresses |
|---|---|---|---|
| `/32` | 8 | 2 | 2^96 |
| `/48` | 12 | 3 | 2^80 |
| `/56` | 14 | 3.5 | 2^72 (about 4.7 x 10^21) |
| `/64` | 16 | 4 | 2^64 (about 1.8 x 10^19) |
| `/128` | 32 | 8 | 1 (a single address) |

### What AWS gives you

| Resource | Prefix | Notes |
|---|---|---|
| VPC | **/56** (Amazon-provided) | Fixed size |
| Subnet | **/64** | Fixed size, you cannot choose another |
| One instance | **/128** | A single address from the subnet |

AWS also lets you bring your own range (BYOIP) or use IPAM, but this file covers the default Amazon-provided block.

### Worked example

VPC CIDR: `2001:db8:1234:1a00::/56`

**Step 1: How many subnets fit?**

```
Subnet prefix - VPC prefix = 64 - 56 = 8 bits
Number of /64 subnets      = 2 ^ 8 = 256
```

**Step 2: Where does the subnet number go?**

The /56 fixes the first 14 hex digits. In `2001:db8:1234:1a00`, the first 3 groups are fixed, plus `1a` of the fourth group. The last two hex digits of the fourth group (`00`) are the 8 free bits, which is the **subnet ID**. They run from `00` to `ff`.

```
2001:db8:1234:1a00::/64   subnet ID 00
2001:db8:1234:1a01::/64   subnet ID 01
2001:db8:1234:1a02::/64   subnet ID 02
...
2001:db8:1234:1aff::/64   subnet ID ff
```

**Step 3: How many addresses in one subnet?**

```
128 - 64 = 64 free bits
2 ^ 64 = 18,446,744,073,709,551,616 addresses
```

An instance in `2001:db8:1234:1a01::/64` might get `2001:db8:1234:1a01:a1b2:c3d4:e5f6:7890`. The last 64 bits are the host part.

### Quick calculation method

1. Find the free bits: `128 - prefix`.
2. Addresses = `2 ^ free bits`.
3. To split a block into smaller ones: `2 ^ (new prefix - old prefix)` blocks.

## 15. Create IPv6 in AWS: Console

IPv6 in AWS lives in the VPC, so you add it to a VPC, then to a subnet, then to routing and the instance. The console labels may differ slightly over time.

### Step 1: Add an IPv6 CIDR to the VPC

1. Open the **VPC console > Your VPCs**.
2. Select your VPC.
3. Choose **Actions > Edit CIDRs**.
4. Under IPv6 CIDRs, choose **Add new IPv6 CIDR**.
5. Select **Amazon-provided IPv6 CIDR block** and confirm. You get a /56 block.

### Step 2: Add an IPv6 CIDR to the subnet

1. Go to **Subnets** and select the subnet.
2. Choose **Actions > Edit IPv6 CIDRs > Add IPv6 CIDR**.
3. Pick the subnet ID (`00` to `ff`). This gives the subnet a /64.
4. Save.
5. Choose **Actions > Edit subnet settings** and enable **Auto-assign IPv6 address** so new instances get one automatically.

### Step 3: Add an IPv6 route

1. Go to **Route tables** and select the subnet's route table.
2. Choose **Edit routes > Add route**.
3. Destination: `::/0`
4. Target: your **Internet Gateway** (public subnet).

For a private subnet that should only make **outbound** connections, use an **Egress-only Internet Gateway** as the target instead. It blocks inbound connections started from the internet.

### Step 4: Allow IPv6 in the security group

Security group rules for IPv4 do not apply to IPv6. Add separate rules:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | `::/0` (or your own IPv6 range) |
| HTTP | 80 | `::/0` |
| HTTPS | 443 | `::/0` |
| All ICMPv6 | all | `::/0` (needed for ping and some network functions) |

Use your own IPv6 range for SSH instead of `::/0` where you can. Check network ACLs too if you have changed the defaults.

### Step 5: Give the instance an IPv6 address

**New instance:** during launch, edit **Network settings** and set **Auto-assign IPv6 IP** to **Enable**. The subnet must already have an IPv6 CIDR.

**Existing instance:**

1. Select the instance.
2. Choose **Actions > Networking > Manage IP addresses**.
3. Expand the network interface, then under **IPv6 addresses** choose **Assign new IP address**.
4. Choose **Auto-assign** and save.

The instance type must support IPv6. Most current instance types do.

## 16. Create IPv6 in AWS: CLI

Replace the IDs and the CIDR with your own values.

```bash
# 1. Add an Amazon-provided IPv6 block to the VPC
aws ec2 associate-vpc-cidr-block \
  --vpc-id vpc-0123456789abcdef0 \
  --amazon-provided-ipv6-cidr-block

# 2. Find the VPC's IPv6 CIDR
aws ec2 describe-vpcs --vpc-ids vpc-0123456789abcdef0 \
  --query 'Vpcs[0].Ipv6CidrBlockAssociationSet'

# 3. Add a /64 to the subnet (taken from the VPC's /56)
aws ec2 associate-subnet-cidr-block \
  --subnet-id subnet-0123456789abcdef0 \
  --ipv6-cidr-block 2001:db8:1234:1a00::/64

# 4. Auto-assign IPv6 on new instances in the subnet
aws ec2 modify-subnet-attribute \
  --subnet-id subnet-0123456789abcdef0 \
  --assign-ipv6-address-on-creation

# 5. Route all IPv6 traffic to the Internet Gateway
aws ec2 create-route \
  --route-table-id rtb-0123456789abcdef0 \
  --destination-ipv6-cidr-block ::/0 \
  --gateway-id igw-0123456789abcdef0

# 6. Allow SSH over IPv6 in the security group
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --ip-permissions 'IpProtocol=tcp,FromPort=22,ToPort=22,Ipv6Ranges=[{CidrIpv6=::/0}]'

# 7. Assign an IPv6 address to an existing instance's network interface
aws ec2 assign-ipv6-addresses \
  --network-interface-id eni-0123456789abcdef0 \
  --ipv6-address-count 1
```

For an outbound-only private subnet:

```bash
aws ec2 create-egress-only-internet-gateway --vpc-id vpc-0123456789abcdef0
aws ec2 create-route \
  --route-table-id rtb-0fedcba9876543210 \
  --destination-ipv6-cidr-block ::/0 \
  --egress-only-internet-gateway-id eigw-0123456789abcdef0
```

## 17. Verify IPv6

On the instance:

```bash
ip -6 addr show          # shows the IPv6 address
curl -6 https://ifconfig.co   # shows the public IPv6 the world sees
ping6 ipv6.google.com
```

From your own machine (your network must support IPv6):

```bash
ssh -i ~/.ssh/my-key.pem ec2-user@2001:db8:1234:1a01:a1b2:c3d4:e5f6:7890
```

### Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| No IPv6 address on the instance | Subnet has no IPv6 CIDR, or auto-assign was off. Assign one manually |
| Cannot connect from outside | Missing `::/0` route, missing IPv6 security group rule, or your own network has no IPv6 |
| Outbound works, inbound does not | Subnet uses an Egress-only gateway, which blocks inbound by design |
| IPv6 address exists but OS does not show it | Older AMI may need DHCPv6 enabled. Most current AMIs handle it automatically |
| Ping fails | Security group or NACL does not allow ICMPv6 |

## 18. IPv6 versus Elastic IP

| | Elastic IP (IPv4) | IPv6 in AWS |
|---|---|---|
| Allocated separately | Yes | No. It comes from the subnet's /64 |
| Public by default | You attach it | Globally unique, reachable only if routes and security rules allow |
| Stays on stop/start | Yes | The address stays with the network interface |
| Move to another instance | Yes (reassociate) | Unassign from one interface and assign to another |
| Charged as public IPv4 | Yes | See the AWS pricing page |

There is no "Elastic IPv6" feature to allocate. Because IPv6 addresses are plentiful and stable on the network interface, you usually don't need one.

## 19. Quick summary

> An Elastic IP is a static public IPv4 address that belongs to your AWS account. Unlike the normal public IP, it does not change when the instance restarts, and you can remap it to another instance in the same region. To use one: allocate it in the EC2 console (Network & Security > Elastic IPs), then associate it with an instance. Release it when it is no longer needed to avoid charges.
>
> IPv6 is the 128-bit successor to IPv4. In AWS, a VPC gets a /56 block, each subnet gets a /64 (256 subnets per VPC), and the number of addresses in a block is 2^(128 - prefix). To use it, add an IPv6 CIDR to the VPC and subnet, add a `::/0` route, allow IPv6 in the security group, and assign an address to the instance.
