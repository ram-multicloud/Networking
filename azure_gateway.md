# Azure Application Gateway: Path-Based Routing (Portal, Step by Step)

## 1. What is it?

Azure Application Gateway is a Layer 7 (HTTP/HTTPS) load balancer. Because it can read the URL, it can send different paths to different groups of servers.

| URL requested | Goes to | Servers |
|---|---|---|
| `http://<AppGW-IP>/nginx/` | `pool-nginx` | vm-nginx |
| `http://<AppGW-IP>/apache/` | `pool-apache` | vm-apache1, vm-apache2 |
| Anything else, such as `/` | `pool-nginx` (default) | vm-nginx |

| Component | Purpose |
|---|---|
| Frontend IP | Public address that users open |
| Listener | Waits for requests on a port and protocol |
| Routing rule | Connects the listener to backends |
| Path rule | Matches a URL path, such as `/apache/*` |
| Backend pool | Group of servers |
| Backend settings | Port, protocol and timeout used to reach servers |
| Health probe | Checks servers and stops sending traffic to unhealthy ones |

## 2. Flow diagram

```mermaid
flowchart TD
    U[User browser] -->|HTTP port 80| PIP[Public IP]
    subgraph VNET[vnet-appgw 10.0.0.0/16]
        subgraph AGSUB[snet-appgw 10.0.0.0/24]
            PIP --> L[Listener: HTTP 80]
            L --> R{Path-based rule}
        end
        subgraph BESUB[snet-backend 10.0.1.0/24]
            subgraph P1[pool-nginx]
                N1[vm-nginx]
            end
            subgraph P2[pool-apache]
                A1[vm-apache1]
                A2[vm-apache2]
            end
        end
    end
    R -->|"/nginx/*"| N1
    R -->|"default"| N1
    R -->|"/apache/*"| A1
    R -->|"/apache/*"| A2
    BESUB -.->|outbound only| NAT[NAT Gateway] -.-> NET[Internet: package downloads]
```

Text version, if your viewer does not show the diagram above:

```
                     User browser
                          |
                     HTTP :80
                          v
              [ Public IP - App Gateway ]
                          |
                  [ Listener :80 ]
                          |
                 [ Path-based rule ]
                  /               \
      /nginx/* and default      /apache/*
                |                    |
          [ pool-nginx ]       [ pool-apache ]
                |                /         \
            vm-nginx       vm-apache1   vm-apache2
```

## 3. Names used in this lab

| Item | Value |
|---|---|
| Resource group | `rg-appgw-lab` |
| Region | Central India (use the same region for everything) |
| VNet | `vnet-appgw`, `10.0.0.0/16` |
| Gateway subnet | `snet-appgw`, `10.0.0.0/24` |
| VM subnet | `snet-backend`, `10.0.1.0/24` |
| VMs | `vm-nginx`, `vm-apache1`, `vm-apache2` (Ubuntu 24.04 LTS) |
| NAT gateway | `nat-appgw-lab` |
| Application Gateway | `appgw-lab` |

> **Cost:** Application Gateway, NAT gateway, public IPs and VMs are billed while they exist. Do the cleanup step when you finish.

## 4. Portal steps

### Step 1: Create the resource group

1. Sign in to https://portal.azure.com.
2. Search **Resource groups** > **Create**.
3. Name: `rg-appgw-lab`, Region: **Central India**.
4. **Review + create** > **Create**.

### Step 2: Create the virtual network and subnets

1. Search **Virtual networks** > **Create**.
2. Resource group: `rg-appgw-lab`, Name: `vnet-appgw`, Region: Central India.
3. On **IP addresses**, set the address space to `10.0.0.0/16`.
4. Delete the `default` subnet.
5. **Add a subnet**: name `snet-appgw`, range `10.0.0.0/24`.
6. **Add a subnet**: name `snet-backend`, range `10.0.1.0/24`.
7. **Review + create** > **Create**.

The Application Gateway needs its own subnet. Do not put VMs in `snet-appgw`.

### Step 3: Create the NAT gateway

The VMs have no public IP, so they need this to download Nginx and Apache.

1. Search **NAT gateways** > **Create**.
2. Resource group: `rg-appgw-lab`, Name: `nat-appgw-lab`, Region: Central India, SKU: **Standard**.
3. **Outbound IP**: create a new public IP named `pip-nat`.
4. **Networking / Subnet**: select `vnet-appgw`, then tick only `snet-backend`.
5. **Review + create** > **Create**.

### Step 4: Create the three VMs

1. Search **Virtual machines** > **Create** > **Azure virtual machine**.
2. **Basics**:
   - Resource group: `rg-appgw-lab`
   - Name: `vm-nginx`
   - Region: Central India
   - Image: **Ubuntu Server 24.04 LTS**
   - Size: a small size such as `Standard_B1s` or `Standard_B2s`
   - Authentication: SSH public key or password
   - Public inbound ports: **None**
3. **Networking**:
   - Virtual network: `vnet-appgw`
   - Subnet: `snet-backend`
   - Public IP: **None**
   - NIC network security group: **Basic**, inbound ports **None**
4. **Review + create** > **Create**.
5. Repeat for `vm-apache1` and `vm-apache2`.

### Step 5: Install the web servers

For each VM: open the VM > **Operations** > **Run command** > **RunShellScript**, paste the script, then select **Run**.

**On vm-nginx:**

```bash
sudo apt-get update -y
sudo apt-get install -y nginx
sudo mkdir -p /var/www/html/nginx
echo "<h1>NGINX server: $(hostname)</h1>" | sudo tee /var/www/html/nginx/index.html
echo "<h1>Default page from $(hostname)</h1>" | sudo tee /var/www/html/index.html
sudo systemctl enable --now nginx
curl -s http://localhost/nginx/
```

**On vm-apache1 and vm-apache2 (same script):**

```bash
sudo apt-get update -y
sudo apt-get install -y apache2
sudo mkdir -p /var/www/html/apache
echo "<h1>APACHE server: $(hostname)</h1>" | sudo tee /var/www/html/apache/index.html
sudo systemctl enable --now apache2
curl -s http://localhost/apache/
```

The `/nginx` and `/apache` folders are required. The gateway forwards the path unchanged, so `/apache/` on the gateway asks the server for `/apache/`.

### Step 6: Create the Application Gateway

Search **Application gateways** > **Create**.

**Basics tab**

| Setting | Value |
|---|---|
| Resource group | `rg-appgw-lab` |
| Name | `appgw-lab` |
| Region | Central India |
| Tier | Standard V2 |
| Enable autoscaling | No |
| Instance count | 1 (lab only; use 2 or more in production) |
| IP address type | IPv4 |
| Virtual network | `vnet-appgw` |
| Subnet | `snet-appgw` |

**Frontends tab**

1. Frontend IP address type: **Public**.
2. Public IP address: **Add new**, name `pip-appgw`.

**Backends tab**

1. **Add a backend pool**: name `pool-nginx`, target type **Virtual machine**, target: the network interface of `vm-nginx`. Select **Add**.
2. **Add a backend pool**: name `pool-apache`, target type **Virtual machine**, targets: the network interfaces of `vm-apache1` and `vm-apache2`. Select **Add**.

**Configuration tab**

Select **Add a routing rule**.

| Setting | Value |
|---|---|
| Rule name | `rule-path` |
| Priority | `100` |

*Listener tab*

| Setting | Value |
|---|---|
| Listener name | `listener-http` |
| Frontend IP | Public |
| Protocol | HTTP |
| Port | 80 |
| Listener type | Basic |

*Backend targets tab*

1. Target type: **Backend pool**.
2. Backend target: `pool-nginx`. This is the default for unmatched paths.
3. Backend settings: **Add new**: name `http-settings`, protocol HTTP, port 80, cookie-based affinity **Disable**. Select **Add**.

*Path-based routing (same tab)*

Select **Add multiple targets to create a path-based rule** and add these two:

| Path | Target name | Backend settings | Backend target |
|---|---|---|---|
| `/nginx/*` | `path-nginx` | `http-settings` | `pool-nginx` |
| `/apache/*` | `path-apache` | `http-settings` | `pool-apache` |

Select **Add** to save the routing rule, then **Next: Tags** > **Next: Review + create** > **Create**. Deployment takes several minutes.

## 5. Test

### Check backend health

Open `appgw-lab` > **Monitoring** > **Backend health**. All three servers should show **Healthy**.

### Test in the browser

Copy the public IP from the `appgw-lab` **Overview** page.

| URL | Expected result |
|---|---|
| `http://<IP>/` | Default page from vm-nginx |
| `http://<IP>/nginx/` | NGINX server: vm-nginx |
| `http://<IP>/apache/` | APACHE server: vm-apache1 or vm-apache2 |

Include the trailing `/`. The rule `/apache/*` does not match `/apache`, so that request goes to the default pool.

To see load balancing, run this from your computer or Cloud Shell:

```bash
for i in 1 2 3 4 5 6; do curl -s http://<IP>/apache/; done
```

Both Apache server names should appear.

## 6. Troubleshooting

| Problem | What to check |
|---|---|
| `apt-get` hangs or fails | NAT gateway is associated with `snet-backend` |
| **502 Bad Gateway** | Backend health; web service is running (`systemctl status nginx` or `apache2`) |
| **404 Not Found** | The `nginx` or `apache` folder and its `index.html` exist |
| Backend shows Unhealthy | NSG allows port 80 from `10.0.0.0/24` |
| Page does not open | If you added an NSG to `snet-appgw`, allow the rules below |

An NSG on `snet-appgw` is optional for this lab. If you add one, allow these inbound:

| Source | Destination ports |
|---|---|
| Internet (or your IP) | 80 |
| Service tag `GatewayManager` | 65200-65535 |
| Service tag `AzureLoadBalancer` | Any |

## 7. Cleanup

**Resource groups** > `rg-appgw-lab` > **Delete resource group**. Type the name to confirm. This removes everything in the lab.

## References

- [Path-based routing tutorial (portal)](https://learn.microsoft.com/en-us/azure/application-gateway/create-url-route-portal)
- [Application Gateway infrastructure configuration](https://learn.microsoft.com/azure/application-gateway/configuration-infrastructure)
- [Private subnets by default](https://techcommunity.microsoft.com/t5/azure-networking-blog/private-subnets-by-default-in-azure-virtual-networks-what/ba-p/4513778)
