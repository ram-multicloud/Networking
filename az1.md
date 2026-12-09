# Azure PowerShell: Resource Group, VNet, 6 Subnets, VMs and Bastion

## What you will build

| Resource | Name | Details |
|---|---|---|
| Resource group | `rg-demo` | Holds everything |
| Virtual network | `vnet-demo` | `10.0.0.0/16` |
| Public subnets | `snet-public-1..3` | `10.0.1.0/24` to `10.0.3.0/24` |
| Private subnets | `snet-private-1..3` | `10.0.11.0/24` to `10.0.13.0/24` |
| Bastion subnet | `AzureBastionSubnet` | `10.0.100.0/26` (this exact name is required) |
| NAT gateway | `natgw-demo` | Outbound internet for private subnets |
| Public VM | `vm-public` | Ubuntu, has a public IP |
| Private VM | `vm-private` | Ubuntu, no public IP |
| Bastion | `bastion-demo` | Browser-based SSH to both VMs |

This gives 7 subnets: your 6, plus the one Bastion needs.

## Architecture

```mermaid
flowchart TB
    User([You]) -->|HTTPS 443| BPIP[Bastion public IP]
    Web([Website visitor]) -->|HTTP 80| VPIP[VM public IP]

    subgraph RG[Resource group: rg-demo]
      subgraph VNET[vnet-demo 10.0.0.0/16]
        subgraph BS[AzureBastionSubnet]
          BAS[Azure Bastion]
        end
        subgraph PUB[Public subnets 1-3]
          VM1[vm-public]
        end
        subgraph PRI[Private subnets 1-3]
          VM2[vm-private]
        end
      end
      NAT[NAT gateway]
    end

    BPIP --> BAS
    VPIP --> VM1
    BAS -->|SSH 22| VM1
    BAS -->|SSH 22| VM2
    VM1 -->|HTTP 80| VM2
    VM2 -->|outbound only| NAT --> Internet([Internet])
```

Text version:

```text
                 Internet
        |            |             ^
    HTTPS 443     HTTP 80          | outbound only
        v            v             |
+------------------- vnet-demo 10.0.0.0/16 ------------------+
| [AzureBastionSubnet]  [public-1,2,3]    [private-1,2,3]    |
|     Bastion --SSH-->     vm-public --80-->  vm-private     |
|        \________________SSH_______________/     |          |
+-------------------------------------------------|----------+
                                             NAT gateway
```

**Public vs private:** Azure has no "public" subnet type. Here, a public subnet is one where VMs may receive a public IP. Private subnets have no public IPs and reach the internet only outbound, through NAT.

> **Cost:** Bastion, NAT gateway, public IPs, disks and VMs are billed. Bastion and NAT gateway are charged even when idle. Do the cleanup step when finished.

---

## Step 1: Install the module and sign in

Use PowerShell 7, or Azure Cloud Shell (where `Az` is already installed).

```powershell
Install-Module -Name Az -Repository PSGallery -Scope CurrentUser
Connect-AzAccount
Get-AzSubscription
Set-AzContext -Subscription "<your-subscription-id>"
```

## Step 2: Set variables

Run all steps in the **same PowerShell session**.

```powershell
$rg       = "rg-demo"
$location = "centralindia"
$vnetName = "vnet-demo"
$vmSize   = "Standard_B2s_v2"
```

## Step 3: Create the resource group

```powershell
New-AzResourceGroup -Name $rg -Location $location
```

## Step 4: Create the NAT gateway

```powershell
$natPip = New-AzPublicIpAddress -Name "pip-nat" -ResourceGroupName $rg `
    -Location $location -Sku Standard -AllocationMethod Static

$natGw = New-AzNatGateway -Name "natgw-demo" -ResourceGroupName $rg `
    -Location $location -Sku Standard -PublicIpAddress $natPip `
    -IdleTimeoutInMinutes 10
```

## Step 5: Create network security groups (NSGs)

An NSG is a firewall for a subnet. A lower priority number is checked first.

```powershell
# Public tier: web from internet, SSH only from Bastion
$pubHttp = New-AzNetworkSecurityRuleConfig -Name "Allow-HTTP" -Priority 100 `
    -Direction Inbound -Access Allow -Protocol Tcp `
    -SourceAddressPrefix Internet -SourcePortRange * `
    -DestinationAddressPrefix * -DestinationPortRange 80

$pubSsh = New-AzNetworkSecurityRuleConfig -Name "Allow-SSH-Bastion" -Priority 110 `
    -Direction Inbound -Access Allow -Protocol Tcp `
    -SourceAddressPrefix "10.0.100.0/26" -SourcePortRange * `
    -DestinationAddressPrefix * -DestinationPortRange 22

$nsgPublic = New-AzNetworkSecurityGroup -Name "nsg-public" -ResourceGroupName $rg `
    -Location $location -SecurityRules $pubHttp, $pubSsh

# Private tier: SSH from Bastion, web from public subnets, block other VNet traffic
$priSsh = New-AzNetworkSecurityRuleConfig -Name "Allow-SSH-Bastion" -Priority 100 `
    -Direction Inbound -Access Allow -Protocol Tcp `
    -SourceAddressPrefix "10.0.100.0/26" -SourcePortRange * `
    -DestinationAddressPrefix * -DestinationPortRange 22

$priHttp = New-AzNetworkSecurityRuleConfig -Name "Allow-HTTP-Public" -Priority 110 `
    -Direction Inbound -Access Allow -Protocol Tcp `
    -SourceAddressPrefix "10.0.1.0/24","10.0.2.0/24","10.0.3.0/24" -SourcePortRange * `
    -DestinationAddressPrefix * -DestinationPortRange 80

$priDeny = New-AzNetworkSecurityRuleConfig -Name "Deny-VNet" -Priority 4000 `
    -Direction Inbound -Access Deny -Protocol * `
    -SourceAddressPrefix VirtualNetwork -SourcePortRange * `
    -DestinationAddressPrefix * -DestinationPortRange *

$nsgPrivate = New-AzNetworkSecurityGroup -Name "nsg-private" -ResourceGroupName $rg `
    -Location $location -SecurityRules $priSsh, $priHttp, $priDeny
```

## Step 6: Create the VNet and subnets

```powershell
$subnets = @()

foreach ($i in 1..3) {
    $subnets += New-AzVirtualNetworkSubnetConfig -Name "snet-public-$i" `
        -AddressPrefix "10.0.$i.0/24" -NetworkSecurityGroup $nsgPublic `
        -DefaultOutboundAccess $false
}

foreach ($i in 1..3) {
    $subnets += New-AzVirtualNetworkSubnetConfig -Name "snet-private-$i" `
        -AddressPrefix "10.0.$(10 + $i).0/24" -NetworkSecurityGroup $nsgPrivate `
        -NatGateway $natGw -DefaultOutboundAccess $false
}

$subnets += New-AzVirtualNetworkSubnetConfig -Name "AzureBastionSubnet" `
    -AddressPrefix "10.0.100.0/26"

$vnet = New-AzVirtualNetwork -Name $vnetName -ResourceGroupName $rg `
    -Location $location -AddressPrefix "10.0.0.0/16" -Subnet $subnets

$vnet.Subnets | Select-Object Name, AddressPrefix
```

`-DefaultOutboundAccess $false` means VMs need an explicit way out: here, a public IP or the NAT gateway.

## Step 7: Create the VMs

Choose a username (not `admin` or `root`) and a strong password of at least 12 characters.

```powershell
$cred = Get-Credential -Message "Username and password for both VMs"
```

Define a reusable function:

```powershell
function New-DemoVM {
    param($Name, $SubnetName, $PublicIpId)

    $subnet = Get-AzVirtualNetworkSubnetConfig -VirtualNetwork $vnet -Name $SubnetName

    $nicArgs = @{
        Name              = "nic-$Name"
        ResourceGroupName = $rg
        Location          = $location
        SubnetId          = $subnet.Id
    }
    if ($PublicIpId) { $nicArgs.PublicIpAddressId = $PublicIpId }
    $nic = New-AzNetworkInterface @nicArgs

    $vm = New-AzVMConfig -VMName $Name -VMSize $vmSize
    $vm = Set-AzVMOperatingSystem -VM $vm -Linux -ComputerName $Name -Credential $cred
    $vm = Set-AzVMSourceImage -VM $vm -PublisherName "Canonical" `
        -Offer "ubuntu-24_04-lts" -Skus "server" -Version "latest"
    $vm = Add-AzVMNetworkInterface -VM $vm -Id $nic.Id
    $vm = Set-AzVMBootDiagnostic -VM $vm -Disable

    New-AzVM -ResourceGroupName $rg -Location $location -VM $vm
}
```

Create both VMs:

```powershell
$vmPip = New-AzPublicIpAddress -Name "pip-vm-public" -ResourceGroupName $rg `
    -Location $location -Sku Standard -AllocationMethod Static

New-DemoVM -Name "vm-public"  -SubnetName "snet-public-1" -PublicIpId $vmPip.Id
New-DemoVM -Name "vm-private" -SubnetName "snet-private-1"
```

## Step 8: Create Azure Bastion

This can take about 10 minutes or more.

```powershell
$bastionPip = New-AzPublicIpAddress -Name "pip-bastion" -ResourceGroupName $rg `
    -Location $location -Sku Standard -AllocationMethod Static

New-AzBastion -Name "bastion-demo" -ResourceGroupName $rg `
    -PublicIpAddressRgName $rg -PublicIpAddressName "pip-bastion" `
    -VirtualNetworkRgName $rg -VirtualNetworkName $vnetName `
    -Sku "Basic"
```

## Step 9: Connect through Bastion

```text
You --> Azure portal (HTTPS) --> Bastion --> VM private IP (SSH)
```

1. Open the [Azure portal](https://portal.azure.com).
2. Go to **Virtual machines** and select `vm-private`.
3. Select **Connect**, then **Connect via Bastion**.
4. Enter the username and password from Step 7.
5. Select **Connect**. A terminal opens in your browser.

## Step 10: Test

Install a web server on both VMs:

```powershell
foreach ($name in "vm-public", "vm-private") {
    Invoke-AzVMRunCommand -ResourceGroupName $rg -VMName $name `
        -CommandId "RunShellScript" `
        -ScriptString "sudo apt-get update && sudo apt-get install -y nginx"
}
```

Get the addresses:

```powershell
(Get-AzPublicIpAddress -ResourceGroupName $rg -Name "pip-vm-public").IpAddress
(Get-AzNetworkInterface -ResourceGroupName $rg -Name "nic-vm-private").IpConfigurations[0].PrivateIpAddress
```

| Test | How | Expected |
|---|---|---|
| Public website | Open `http://<public-ip>` | nginx page |
| Public to private | On `vm-public`: `curl http://<private-ip>` | HTML returned |
| Private outbound | On `vm-private`: `curl https://ifconfig.me` | NAT gateway public IP |

## Step 11: Clean up

**This permanently deletes everything in the resource group.**

```powershell
Remove-AzResourceGroup -Name $rg
```

## Troubleshooting

| Problem | What to check |
|---|---|
| VM size not available | `Get-AzComputeResourceSku -Location $location`, then change `$vmSize` |
| Quota error | Request more vCPU quota or use another region |
| Bastion deployment fails | Subnet is named `AzureBastionSubnet` and is `/26` or larger |
| nginx install fails | NAT gateway or public IP is attached |
| Variables are empty | Cloud Shell timed out; set the variables again |
