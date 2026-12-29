# Azure: Service Principal, 2 VMs and Application Gateway (Path-Based Routing) with Terraform

## 1. What we build

```
                 Internet
                    |
        Public IP : Application Gateway (port 80)
                    |
        +-----------+-----------+
        | /apache/*             | /nginx/*
   vm-apache (apache2)     vm-nginx (nginx)
        |                       |
        +---- NAT Gateway ------+   (outbound only, to install packages)
```

| Resource | Purpose |
|---|---|
| Resource group | Holds all resources |
| VNet `10.0.0.0/16` | Private network |
| `snet-appgw` `10.0.1.0/24` | Only for the Application Gateway |
| `snet-vm` `10.0.2.0/24` | For the two VMs |
| NAT Gateway | Gives the private VMs internet access for `apt install` |
| 2 Linux VMs | Ubuntu 24.04, no public IP |
| Application Gateway Standard_v2 | Routes traffic by URL path |

## 2. Prerequisites

- An Azure subscription
- Azure CLI and Terraform 1.5 or later
- **Owner** or **User Access Administrator** rights on the subscription (needed to assign a role)

## 3. Service principal with Contributor role

### 3.1 What is it?

A **service principal** is an identity for an application or tool, such as Terraform or a CI/CD pipeline. It lets the tool sign in to Azure without your personal account.

The **Contributor** role can create, change and delete resources. It **cannot** grant access to other users or identities.

### 3.2 Log in and select the subscription

```bash
az login
az account list --output table
az account set --subscription "<SUBSCRIPTION_ID>"
```

### 3.3 Create the service principal

```bash
SUBSCRIPTION_ID=$(az account show --query id -o tsv)

az ad sp create-for-rbac \
  --name "sp-terraform-demo" \
  --role "Contributor" \
  --scopes "/subscriptions/$SUBSCRIPTION_ID"
```

Output:

```json
{
  "appId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "displayName": "sp-terraform-demo",
  "password": "xxxxxxxxxxxxxxxxxxxxxxxx",
  "tenant": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

The password is shown only once. Keep it safe and never commit it to Git.

### 3.4 Give Terraform the credentials

| Azure output | Environment variable |
|---|---|
| `appId` | `ARM_CLIENT_ID` |
| `password` | `ARM_CLIENT_SECRET` |
| `tenant` | `ARM_TENANT_ID` |
| Subscription ID | `ARM_SUBSCRIPTION_ID` |

Linux / macOS / Git Bash:

```bash
export ARM_CLIENT_ID="<appId>"
export ARM_CLIENT_SECRET="<password>"
export ARM_TENANT_ID="<tenant>"
export ARM_SUBSCRIPTION_ID="<SUBSCRIPTION_ID>"
```

PowerShell:

```powershell
$env:ARM_CLIENT_ID="<appId>"
$env:ARM_CLIENT_SECRET="<password>"
$env:ARM_TENANT_ID="<tenant>"
$env:ARM_SUBSCRIPTION_ID="<SUBSCRIPTION_ID>"
```

### 3.5 Verify

```bash
az role assignment list --assignee "<appId>" --all --output table
```

Optional login test (this switches your CLI session to the service principal):

```bash
az login --service-principal -u "<appId>" -p "<password>" --tenant "<tenant>"
az account show
az logout
```

## 4. Terraform code

Folder layout:

```
azure-appgw/
  providers.tf
  variables.tf
  main.tf
  vms.tf
  appgw.tf
  outputs.tf
```

Create an SSH key first:

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/azure_demo
```

### providers.tf

```hcl
terraform {
  required_version = ">= 1.5"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

# Credentials come from the ARM_* environment variables
provider "azurerm" {
  features {}
}
```

### variables.tf

```hcl
variable "location" {
  type    = string
  default = "centralindia"
}

variable "resource_group_name" {
  type    = string
  default = "rg-appgw-demo"
}

variable "vm_size" {
  type    = string
  default = "Standard_B2s_v2"
}

variable "admin_username" {
  type    = string
  default = "azureuser"
}

variable "ssh_public_key_path" {
  type    = string
  default = "~/.ssh/azure_demo.pub"
}
```

### main.tf (network)

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}

resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-demo"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_subnet" "appgw" {
  name                 = "snet-appgw"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_subnet" "vm" {
  name                 = "snet-vm"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.2.0/24"]
}

# Outbound internet for the private VMs
resource "azurerm_public_ip" "nat" {
  name                = "pip-nat"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_nat_gateway" "nat" {
  name                = "nat-demo"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  sku_name            = "Standard"
}

resource "azurerm_nat_gateway_public_ip_association" "nat" {
  nat_gateway_id       = azurerm_nat_gateway.nat.id
  public_ip_address_id = azurerm_public_ip.nat.id
}

resource "azurerm_subnet_nat_gateway_association" "vm" {
  subnet_id      = azurerm_subnet.vm.id
  nat_gateway_id = azurerm_nat_gateway.nat.id
}
```

### vms.tf (apache2 and nginx)

Each server has a folder that matches its URL path (`/apache/` and `/nginx/`).

```hcl
locals {
  servers = {
    apache = { package = "apache2", ip = "10.0.2.10" }
    nginx  = { package = "nginx", ip = "10.0.2.11" }
  }
}

resource "azurerm_network_interface" "nic" {
  for_each            = local.servers
  name                = "nic-${each.key}"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.vm.id
    private_ip_address_allocation = "Static"
    private_ip_address            = each.value.ip
  }
}

resource "azurerm_linux_virtual_machine" "vm" {
  for_each              = local.servers
  name                  = "vm-${each.key}"
  location              = azurerm_resource_group.rg.location
  resource_group_name   = azurerm_resource_group.rg.name
  size                  = var.vm_size
  admin_username        = var.admin_username
  network_interface_ids = [azurerm_network_interface.nic[each.key].id]

  admin_ssh_key {
    username   = var.admin_username
    public_key = file(pathexpand(var.ssh_public_key_path))
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "ubuntu-24_04-lts"
    sku       = "server"
    version   = "latest"
  }

  custom_data = base64encode(<<-EOF
    #!/bin/bash
    apt-get update -y
    apt-get install -y ${each.value.package}
    mkdir -p /var/www/html/${each.key}
    echo "<h1>Hello from ${each.value.package} server</h1>" > /var/www/html/${each.key}/index.html
    echo "<h1>Default page: ${each.value.package}</h1>" > /var/www/html/index.html
    systemctl enable --now ${each.value.package}
  EOF
  )

  # NAT must be ready before the VM boots and installs packages
  depends_on = [
    azurerm_subnet_nat_gateway_association.vm,
    azurerm_nat_gateway_public_ip_association.nat
  ]
}
```

### appgw.tf (path-based routing)

```hcl
resource "azurerm_public_ip" "appgw" {
  name                = "pip-appgw"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_application_gateway" "appgw" {
  name                = "appgw-demo"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  sku {
    name     = "Standard_v2"
    tier     = "Standard_v2"
    capacity = 1
  }

  ssl_policy {
    policy_type = "Predefined"
    policy_name = "AppGwSslPolicy20220101"
  }

  gateway_ip_configuration {
    name      = "gateway-ip"
    subnet_id = azurerm_subnet.appgw.id
  }

  frontend_port {
    name = "port-80"
    port = 80
  }

  frontend_ip_configuration {
    name                 = "public-frontend"
    public_ip_address_id = azurerm_public_ip.appgw.id
  }

  # One pool, one HTTP setting and one probe per server
  dynamic "backend_address_pool" {
    for_each = local.servers
    content {
      name         = "pool-${backend_address_pool.key}"
      ip_addresses = [backend_address_pool.value.ip]
    }
  }

  dynamic "probe" {
    for_each = local.servers
    content {
      name                = "probe-${probe.key}"
      protocol            = "Http"
      host                = "127.0.0.1"
      path                = "/${probe.key}/"
      interval            = 30
      timeout             = 30
      unhealthy_threshold = 3
    }
  }

  dynamic "backend_http_settings" {
    for_each = local.servers
    content {
      name                  = "http-${backend_http_settings.key}"
      cookie_based_affinity = "Disabled"
      port                  = 80
      protocol              = "Http"
      request_timeout       = 30
      probe_name            = "probe-${backend_http_settings.key}"
    }
  }

  http_listener {
    name                           = "listener-http"
    frontend_ip_configuration_name = "public-frontend"
    frontend_port_name             = "port-80"
    protocol                       = "Http"
  }

  url_path_map {
    name                               = "path-map"
    default_backend_address_pool_name  = "pool-apache"
    default_backend_http_settings_name = "http-apache"

    path_rule {
      name                       = "apache-rule"
      paths                      = ["/apache", "/apache/*"]
      backend_address_pool_name  = "pool-apache"
      backend_http_settings_name = "http-apache"
    }

    path_rule {
      name                       = "nginx-rule"
      paths                      = ["/nginx", "/nginx/*"]
      backend_address_pool_name  = "pool-nginx"
      backend_http_settings_name = "http-nginx"
    }
  }

  request_routing_rule {
    name               = "rule-path"
    rule_type          = "PathBasedRouting"
    http_listener_name = "listener-http"
    url_path_map_name  = "path-map"
    priority           = 100
  }
}
```

### outputs.tf

```hcl
output "apache_url" {
  value = "http://${azurerm_public_ip.appgw.ip_address}/apache/"
}

output "nginx_url" {
  value = "http://${azurerm_public_ip.appgw.ip_address}/nginx/"
}
```

## 5. Deploy

```bash
cd azure-appgw
terraform init
terraform fmt
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

The Application Gateway can take several minutes to create.

## 6. Test

Wait a few minutes after `apply` so the VMs finish installing packages.

```bash
curl "$(terraform output -raw apache_url)"
curl "$(terraform output -raw nginx_url)"
```

| URL | Expected result |
|---|---|
| `http://<IP>/apache/` | Hello from apache2 server |
| `http://<IP>/nginx/` | Hello from nginx server |
| `http://<IP>/` | Default page: apache2 |

Check backend health:

```bash
az network application-gateway show-backend-health \
  -g rg-appgw-demo -n appgw-demo -o table
```

## 7. Troubleshooting

| Problem | What to check |
|---|---|
| `502 Bad Gateway` | Web server is not installed or not running |
| `404 Not Found` | The `/apache/` or `/nginx/` folder is missing on the VM |
| `AuthorizationFailed` | Check the `ARM_*` variables and the role assignment |
| `SkuNotAvailable` | Change `vm_size` or `location` |

Check inside a VM without SSH:

```bash
az vm run-command invoke -g rg-appgw-demo -n vm-apache \
  --command-id RunShellScript \
  --scripts "cloud-init status; systemctl status apache2 --no-pager"
```

## 8. Clean up

The Application Gateway, NAT Gateway and VMs cost money while they exist.

```bash
terraform destroy
az ad sp delete --id "<appId>"
```

## 9. Before using in production

- Use HTTPS with a certificate on the gateway
- Use the `WAF_v2` SKU with a WAF policy
- Scope the service principal to only what it needs
- Store Terraform state in an Azure Storage backend
- Use managed identity or workload identity federation instead of client secrets where possible
