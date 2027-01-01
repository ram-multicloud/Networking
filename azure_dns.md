# Create and configure public DNS for qtdevopslabs.com (Azure portal)

| Item | Value |
|---|---|
| Subscription | `ce2e62f0-7f43-4675-98f5-0735bedf76c9` |
| DNS resource group | `dns` |
| DNS zone | `qtdevopslabs.com` |

## 1. Prerequisites

- You own `qtdevopslabs.com`. Creating an Azure DNS zone does **not** register the domain. If you don't own it, buy it first from a registrar or through **App Service Domains** in the portal.
- You have the **DNS Zone Contributor** or **Contributor** role on the `dns` resource group.
- Your Application Gateway or Load Balancer has a **public** frontend IP.

## 2. Create the DNS zone

Skip this step if the zone already exists.

1. Sign in to <https://portal.azure.com>.
2. Search for **DNS zones** and select **Create**.
3. Choose the subscription above and resource group `dns` (select **Create new** if it doesn't exist).
4. Enter the name `qtdevopslabs.com`.
5. Select **Review + create**, then **Create**.

## 3. Delegate the domain to Azure DNS

1. Open the `qtdevopslabs.com` zone.
2. On **Overview**, copy all four **name servers**.
3. At your domain registrar, open the name server settings for the domain.
4. Replace the existing name servers with the four Azure ones and save.

**Before switching:** if the domain already serves a website or email, first add its existing records (A, CNAME, MX, TXT) to the Azure zone, or those services can stop working. If DNSSEC is enabled at the registrar, disable it first.

## 4. Find the frontend public IP

1. Open your **Application Gateway** or **Load Balancer**.
2. Select **Frontend IP configuration** (under **Settings**).
3. Note the public IP resource name and address.
4. Open that public IP resource > **Configuration** and check the assignment is **Static**.

## 5. Point the domain to the frontend IP

1. Open the `qtdevopslabs.com` zone.
2. Go to **Recordsets** and select **Add**.
3. Choose **one** option:

**Option A: Alias record (recommended).** It follows the public IP resource if the address changes.

| Field | Value |
|---|---|
| Name | `@` |
| Type | `A` |
| Alias record set | Yes |
| Alias type | Azure resource |
| Azure resource | Your frontend public IP |
| TTL | 5 minutes |

**Option B: Standard A record**

| Field | Value |
|---|---|
| Name | `@` |
| Type | `A` |
| Alias record set | No |
| TTL | 5 minutes |
| IP address | Your frontend IP |

4. Select **Add**.

## 6. Add `www`

In **Recordsets**, select **Add** and enter:

| Field | Value |
|---|---|
| Name | `www` |
| Type | `CNAME` |
| Alias record set | No |
| TTL | 5 minutes |
| Alias | `qtdevopslabs.com` |

## 7. Configure the frontend to accept traffic

- **Application Gateway:** check **Listeners**, **Backend pools**, **Backend settings** and **Rules**. For HTTPS, add a port 443 listener with a TLS certificate.
- **Load Balancer:** check **Backend pools**, **Health probes** and **Load balancing rules**.
- **Network security group:** under **Inbound security rules**, allow ports 80 and 443. For Application Gateway v2, an NSG on its subnet must also allow TCP 65200-65535 from the `GatewayManager` service tag.

## 8. Verify

Run these on your computer:

```
nslookup -type=NS qtdevopslabs.com
nslookup qtdevopslabs.com
nslookup www.qtdevopslabs.com
```

Then browse to `http://qtdevopslabs.com`. Name server changes can take up to 48 hours to propagate, though they are often much quicker.

## Troubleshooting

| Problem | Check |
|---|---|
| Old name servers still returned | Registrar settings and propagation time |
| Name does not resolve | The `@` A record exists and delegation matches this zone's name servers |
| Alias record can't be added | Remove any existing `@` A record; check access to the public IP |
| Resolves but the site times out | NSG, listener or rule, and backend health |
| HTTPS certificate error | Certificate covers both `qtdevopslabs.com` and `www.qtdevopslabs.com` |
