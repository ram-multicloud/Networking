# Quick Lab: Play with SSH (22) and HTTP (80) on AWS SG, NACL, and Azure NSG

## The Idea

```
You ──► [Subnet filter] ──► [VM filter] ──► VM (sshd :22, nginx :80)

AWS  : NACL (subnet, stateless)  +  Security Group (VM, stateful)
Azure: NSG on subnet             +  NSG on NIC     (both stateful)
```

| | AWS SG | AWS NACL | Azure NSG |
|---|---|---|---|
| Level | VM | Subnet | Subnet and/or VM |
| Stateful | Yes | **No** | Yes |
| Deny rules | No | Yes | Yes |
| Order | All rules | Lowest number first | Lowest priority first |

Setup once:

```bash
MYIP=$(curl -s https://checkip.amazonaws.com)/32
```

Assumes you already have one VM running nginx in a subnet (AWS: `$SG_ID`, `$NACL_ID`; Azure: `$RG`, `$VM`, `$NSG`).
Get the VM's public IP into `$IP`.

---

## AWS

### 1. Open HTTP and SSH (Security Group)

```bash
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr $MYIP
```

Test:

```bash
curl -m 5 http://$IP          # works
ssh -i key.pem ec2-user@$IP   # works
```

### 2. Close SSH (delete SG rule)

```bash
aws ec2 revoke-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr $MYIP
ssh -o ConnectTimeout=5 -i key.pem ec2-user@$IP   # times out
curl -m 5 http://$IP                              # still works
```

### 3. Block HTTP at the subnet with a NACL deny

NACL rules run lowest number first, so a deny at 90 beats the allow at 100.

```bash
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --ingress --rule-number 90 \
  --protocol tcp --port-range From=80,To=80 --cidr-block 0.0.0.0/0 --rule-action deny

curl -m 5 http://$IP     # times out, even though the SG allows 80
```

Remove the deny:

```bash
aws ec2 delete-network-acl-entry --network-acl-id $NACL_ID --ingress --rule-number 90
curl -m 5 http://$IP     # works again
```

### 4. See "stateless" in action

NACLs need a rule for return traffic on ephemeral ports. Delete it and watch replies die:

```bash
# Outbound rule that lets replies leave (example rule number 100)
aws ec2 delete-network-acl-entry --network-acl-id $NACL_ID --egress --rule-number 100
curl -m 5 http://$IP     # hangs: request arrives, reply is dropped

# Restore
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID --egress --rule-number 100 \
  --protocol tcp --port-range From=1024,To=65535 --cidr-block 0.0.0.0/0 --rule-action allow
```

---

## Azure

### 1. Open HTTP and SSH (NSG)

```bash
az network nsg rule create -g $RG --nsg-name $NSG -n allow-http --priority 100 \
  --access Allow --protocol Tcp --direction Inbound --destination-port-ranges 80

az network nsg rule create -g $RG --nsg-name $NSG -n allow-ssh --priority 110 \
  --access Allow --protocol Tcp --direction Inbound \
  --source-address-prefixes $MYIP --destination-port-ranges 22
```

Test:

```bash
curl -m 5 http://$IP
ssh azureuser@$IP
```

### 2. Block SSH with a higher-priority deny

Lower number wins, so a deny at 90 beats the allow at 110.

```bash
az network nsg rule create -g $RG --nsg-name $NSG -n deny-ssh --priority 90 \
  --access Deny --protocol Tcp --direction Inbound --destination-port-ranges 22

ssh -o ConnectTimeout=5 azureuser@$IP   # times out
curl -m 5 http://$IP                    # still works
```

Undo:

```bash
az network nsg rule delete -g $RG --nsg-name $NSG -n deny-ssh
```

### 3. Check which rule decided (no traffic needed)

```bash
az network watcher test-ip-flow -g $RG --vm $VM --direction Inbound --protocol TCP \
  --local 10.1.1.4:22 --remote $(curl -s https://checkip.amazonaws.com):50000
```

The output shows `Allow` or `Deny` and the rule name.

### 4. Two levels (subnet and VM)

If an NSG is attached to both the subnet and the NIC, **both must allow** the packet.
Delete the allow rule from just one NSG and the connection breaks.

```bash
az network nic list-effective-nsg -g $RG -n <nic-name>   # merged view
```

---

## Cheat Sheet

| I want to... | AWS | Azure |
|---|---|---|
| Allow port | SG `authorize-security-group-ingress` | NSG rule `--access Allow` |
| Block port | Remove SG rule, or NACL deny | NSG rule `--access Deny` |
| Beat another rule | Lower **rule number** (NACL) | Lower **priority** number |
| Allow only my IP | `--cidr $MYIP` | `--source-address-prefixes $MYIP` |
| Replies automatic? | SG yes, NACL **no** | Yes |
| Debug | Reachability Analyzer, Flow Logs | IP flow verify, effective rules |

## Tips

- Timeout means a filter dropped it. "Connection refused" means traffic got through and nothing is listening.
- Never leave SSH open to `0.0.0.0/0`.
- Try the same moves with other ports: `nc -zv $IP 8080`.
