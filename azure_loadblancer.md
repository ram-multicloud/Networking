# Azure Load Balancer: Configuration Using the Azure Portal

## 1. Overview

Azure Load Balancer distributes TCP and UDP traffic across backend resources at **Layer 4**. It routes by IP address, port and protocol, and does not read URLs, headers or cookies.

```
                 Internet clients
                        |
              [ Frontend: Public IP ]
                        |
              [ Azure Load Balancer ] <--- Health probe
                        |  Load balancing rule (80 -> 80)
              [     Backend pool    ]
                 /              \
             vm1 (zone 1)    vm2 (zone 2)
```

**Types:** *Public* (internet traffic) and *Internal* (private traffic inside a virtual network).

**SKUs:** *Standard* for production, *Gateway* for network appliances. *Basic* was retired on 30 September 2025.

## 2. Core Components

| Component | What it does |
|---|---|
| **Frontend IP configuration** | The public or private IP that clients connect to |
| **Backend pool** | The VMs, scale set instances or IP addresses that receive traffic |
| **Health probe** | Checks each backend (TCP, HTTP or HTTPS). Unhealthy instances get no new connections |
| **Load balancing rule** | Maps a frontend IP and port to a backend pool and port |
| **Inbound NAT rule** | Forwards a frontend port to a specific instance |
| **Outbound rule** | Controls outbound source NAT for backends (public Standard SKU) |

## 3. Portal Steps

You need an Azure subscription with permission to create resources. Sign in at https://portal.azure.com.

### Step 1: Create a resource group

1. Search **Resource groups** > **Create**.
2. Name: `rg-lb-demo`. Region: one with availability zones, such as *Central India*.
3. **Review + create** > **Create**.

Use this resource group and region for every step below.

### Step 2: Create a virtual network

1. Search **Virtual networks** > **Create**.
2. Name: `vnet-demo`.
3. On **IP addresses**, set the address space to `10.0.0.0/16`.
4. Add a subnet named `snet-backend` with range `10.0.1.0/24`. Delete the `default` subnet if it overlaps.
5. **Review + create** > **Create**.

### Step 3: Create a network security group

1. Search **Network security groups** > **Create**. Name: `nsg-backend`.
2. Open it, then **Settings > Inbound security rules > Add**:
   - Source: **Service Tag** > **Internet**
   - Source port ranges: `*`
   - Destination: **Any**
   - Destination port ranges: `80`
   - Protocol: **TCP**
   - Action: **Allow**
   - Priority: `100`
   - Name: `Allow-HTTP`
3. **Settings > Subnets > Associate**: select `vnet-demo` and `snet-backend`.

### Step 4: Create a NAT gateway

This gives the VMs outbound internet access, needed to install the web server.

1. Search **NAT gateways** > **Create**. Name: `natgw-demo`, SKU: **Standard**.
2. On **Outbound IP**, create a new public IP named `pip-nat`.
3. On the **Subnet** (or **Networking**) tab, select `vnet-demo` and `snet-backend`.
4. **Review + create** > **Create**.

### Step 5: Create two virtual machines

1. Search **Virtual machines** > **Create** > **Virtual machine**.
2. On **Basics**:
   - Name: `vm1`
   - Availability options: **Availability zone**, zone **1**
   - Image: **Ubuntu Server LTS**
   - Size: any small size available to you
   - Authentication: SSH public key, username `azureuser`
   - Public inbound ports: **None**
3. On **Networking**:
   - Virtual network: `vnet-demo`, subnet: `snet-backend`
   - Public IP: **None**
   - NIC network security group: **None** (the subnet NSG applies)
   - Load balancing options: **None**
4. **Review + create** > **Create**. Download the key if prompted.
5. Repeat for `vm2` in zone **2**.

### Step 6: Install a web server

On each VM, open **Operations > Run command > RunShellScript**, paste this and select **Run**:

```bash
sudo apt-get update && sudo apt-get install -y nginx
hostname | sudo tee /var/www/html/index.html
```

### Step 7: Create the load balancer

1. Search **Load balancers** > **Create** (choose **Standard Load Balancer** if asked).
2. **Basics** tab:
   - Name: `lb-demo`
   - SKU: **Standard**
   - Type: **Public**
   - Tier: **Regional**
3. **Frontend IP configuration** tab > **Add a frontend IP configuration**:
   - Name: `fe-public`
   - Public IP address: **Create new**, name `pip-lb`, zone-redundant
4. **Backend pools** tab > **Add a backend pool**:
   - Name: `be-pool`
   - Virtual network: `vnet-demo`
   - Backend pool configuration: **NIC**
   - **Add** the IP configurations of `vm1` and `vm2`, then **Save**
5. **Inbound rules** tab > **Add a load balancing rule**:

   | Setting | Value |
   |---|---|
   | Name | `rule-http` |
   | Frontend IP address | `fe-public` |
   | Backend pool | `be-pool` |
   | Protocol | TCP |
   | Port | `80` |
   | Backend port | `80` |
   | Health probe | **Create new**: `probe-http`, HTTP, port `80`, path `/`, interval 5 seconds |
   | Session persistence | None |
   | Idle timeout | 15 minutes |
   | TCP reset | Enabled |
   | Floating IP | Disabled |
   | Outbound SNAT | Recommended option (disabled on this rule) |

6. Skip **Outbound rules**, because the NAT gateway handles outbound traffic.
7. **Review + create** > **Create**.

## 4. Test

1. Open `lb-demo` > **Frontend IP configuration** and copy the public IP.
2. Browse to `http://<public-ip>`. You should see `vm1` or `vm2`.
3. Refresh or open new private windows. The split is hash-based, so it will not alternate strictly and the browser may stay on one VM.
4. **Failover test:** on the VM currently answering, use **Run command** to run `sudo systemctl stop nginx`. Wait about 30 seconds and refresh. The other VM should answer.
5. Run `sudo systemctl start nginx` to restore it.

## 5. Optional Settings

All are on the load balancer's **Settings** menu.

- **Session persistence:** *Load balancing rules* > `rule-http` > choose **Client IP** to keep a client on the same VM.
- **Inbound NAT rule:** *Inbound NAT rules* > **Add** to forward a frontend port such as `50001` to port `22` on `vm1`. The NSG must also allow port 22 from your IP address.
- **Internal load balancer:** create a second load balancer with type **Internal**. For the frontend, pick `vnet-demo`, `snet-backend` and a static IP such as `10.0.1.100`. Test from a VM that is not in its backend pool.

## 6. Troubleshooting

| Symptom | What to check |
|---|---|
| Page does not load | NSG rule for port 80, the load balancing rule, backend pool members |
| Backends unhealthy | Nginx is running and `/` returns `200` |
| Probes blocked | No NSG rule overrides the default allow for the `AzureLoadBalancer` service tag |
| Install command fails | NAT gateway is associated with `snet-backend` |

Check **Monitoring > Metrics** > *Health Probe Status* to see backend health.

## 7. Clean Up

These resources cost money while they exist. Open **Resource groups** > `rg-lb-demo` > **Delete resource group**, type the name and confirm.
