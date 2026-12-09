# How to Learn the Azure PowerShell (Az) Module

## 1. Set up

The easiest option is [Azure Cloud Shell](https://shell.azure.com) in PowerShell mode, where `Az` is already installed.

On your own computer, use PowerShell 7:

```powershell
Install-Module -Name Az -Repository PSGallery -Scope CurrentUser
Connect-AzAccount
Get-AzContext                       # check which subscription you are using
```

## 2. Learn the naming pattern

Commands follow `Verb-AzNoun`.

| Verb | Does | Example |
|---|---|---|
| `Get` | Read | `Get-AzVM` |
| `New` | Create | `New-AzResourceGroup` |
| `Set` / `Update` | Change | `Set-AzVirtualNetwork` |
| `Remove` | Delete | `Remove-AzResourceGroup` |
| `Start` / `Stop` | Control | `Stop-AzVM` |

## 3. Discover commands yourself

```powershell
Get-Command -Module Az.Network                 # commands in a module
Get-Command *AzVirtualNetwork*                 # search by name
Get-Help New-AzResourceGroup -Examples         # examples
Get-Help New-AzVM -Online                      # docs page (local computer)
Get-AzResourceGroup | Get-Member               # properties of an object
Update-Help                                    # refresh help files
```

## 4. Learning path

| Stage | Topic | Practice task |
|---|---|---|
| 1 | PowerShell basics | Use variables, loops and the pipeline |
| 2 | Accounts | Sign in and switch subscriptions |
| 3 | Resource groups | Create, tag, list and delete |
| 4 | Storage | Create a storage account |
| 5 | Networking | Create a VNet, subnets and NSG |
| 6 | Compute | Create, stop and start a VM |
| 7 | Access control | Assign the Reader role on a resource group |
| 8 | Automation | Write a script with parameters and error handling |

## 5. Practice exercises

### Exercise 1: PowerShell basics

```powershell
$names = "dev", "test", "prod"
foreach ($n in $names) { Write-Output "rg-$n" }

Get-AzLocation |
    Where-Object { $_.DisplayName -like "*India*" } |
    Select-Object DisplayName, Location
```

### Exercise 2: Resource group

```powershell
New-AzResourceGroup -Name "rg-learn" -Location "centralindia"
Set-AzResourceGroup -Name "rg-learn" -Tag @{ env = "practice" }
Get-AzResourceGroup -Name "rg-learn"
```

### Exercise 3: Storage account

Storage account names must be globally unique, 3-24 characters, lowercase letters and numbers only.

```powershell
$storageName = "stlearn$(Get-Random -Maximum 999999)"

New-AzStorageAccount -ResourceGroupName "rg-learn" -Name $storageName `
    -Location "centralindia" -SkuName Standard_LRS -Kind StorageV2

Get-AzStorageAccount -ResourceGroupName "rg-learn" |
    Select-Object StorageAccountName, Location
```

### Exercise 4: Networking

```powershell
$subnet = New-AzVirtualNetworkSubnetConfig -Name "snet-app" -AddressPrefix "10.0.1.0/24"

New-AzVirtualNetwork -Name "vnet-learn" -ResourceGroupName "rg-learn" `
    -Location "centralindia" -AddressPrefix "10.0.0.0/16" -Subnet $subnet
```

### Exercise 5: Error handling

```powershell
try {
    Get-AzResourceGroup -Name "does-not-exist" -ErrorAction Stop
}
catch {
    Write-Warning "Failed: $($_.Exception.Message)"
}
```

### Exercise 6: Clean up

This permanently deletes everything in `rg-learn`.

```powershell
Remove-AzResourceGroup -Name "rg-learn"
```

## 6. Good habits

- Check your subscription with `Get-AzContext` before creating or deleting.
- Use `-WhatIf` to preview supported commands that change things.
- Use variables instead of repeating names.
- Save your scripts in Git.
- Delete practice resources to avoid charges.
- Never put passwords or keys in scripts.

## 7. Resources

- [Azure PowerShell documentation](https://learn.microsoft.com/powershell/azure/)
- [Microsoft Learn training](https://learn.microsoft.com/training/)
