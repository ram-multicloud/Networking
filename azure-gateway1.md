# Azure Application Gateway: send `/app` to backend `/`

## 1. The goal

The user opens `http://<gateway>/app/`, but the application on the backend lives at `/`.

```mermaid
flowchart LR
  U[User] -->|GET /app/login| AG[Application Gateway]
  AG -->|GET /login| B[Backend server]
```

| Method | Browser URL | What happens | Use when |
|---|---|---|---|
| **Override backend path** | Stays `/app` | Gateway removes `/app` | Simple prefix removal (recommended) |
| **URL rewrite** | Stays `/app` | Gateway rewrites by regex | You need more control (v2 SKU) |
| **Redirect** | Changes | Browser gets a 301/302 | You want users sent to another URL |

For your goal you need **override** or **rewrite**. A true *redirect* does not forward `/app` to the backend.

## 2. Method 1: Override backend path

Expected result with path rules `/app` and `/app/*`, and override path `/`:

| Request | Backend receives |
|---|---|
| `/app` | `/` |
| `/app/` | `/` |
| `/app/login` | `/login` |
| `/app/css/site.css` | `/css/site.css` |

### Portal

1. Open the Application Gateway, then **Backend settings**.
2. Add a setting, for example `http-app` (HTTP, port 80).
3. Set **Override backend path** to `/` and save.
4. Open **Rules**, then your **path-based** rule.
5. Add a path target: paths `/app,/app/*`, your backend pool, and `http-app`.

### Azure CLI

```bash
RG=rg-appgw-demo
GW=appgw-demo

az network application-gateway http-settings create \
  -g $RG --gateway-name $GW -n http-app \
  --port 80 --protocol Http --path /

# Needs an existing path map
az network application-gateway url-path-map rule create \
  -g $RG --gateway-name $GW --path-map-name path-map \
  -n app-rule --paths /app "/app/*" \
  --address-pool pool-app --http-settings http-app
```

### Terraform (inside `azurerm_application_gateway`)

```hcl
backend_http_settings {
  name                  = "http-app"
  port                  = 80
  protocol              = "Http"
  cookie_based_affinity = "Disabled"
  path                  = "/"          # override backend path
  request_timeout       = 30
}

# inside url_path_map
path_rule {
  name                       = "app-rule"
  paths                      = ["/app", "/app/*"]
  backend_address_pool_name  = "pool-app"
  backend_http_settings_name = "http-app"
}
```

## 3. Method 2: URL rewrite

| Setting | Value |
|---|---|
| Condition variable | `var_uri_path` |
| Pattern | `^/app(/|$)(.*)` |
| New URL path | `/{var_uri_path_2}` |
| Re-evaluate path map | Off |

Use a backend setting **without** an override path here.

```bash
az network application-gateway rewrite-rule set create \
  -g $RG --gateway-name $GW -n rw-app

az network application-gateway rewrite-rule create \
  -g $RG --gateway-name $GW --rule-set-name rw-app \
  -n strip-app --sequence 100 \
  --modified-path "/{var_uri_path_2}" --enable-reroute false

az network application-gateway rewrite-rule condition create \
  -g $RG --gateway-name $GW --rule-set-name rw-app --rule-name strip-app \
  --variable var_uri_path --pattern '^/app(/|$)(.*)' --ignore-case true
```

Then attach `rw-app` to the `/app` path rule (Portal: **Rewrites**, then select the path rule).

## 4. Optional: a real redirect

Example: send users from `/old-app` to `/app/`.

```bash
az network application-gateway redirect-config create \
  -g $RG --gateway-name $GW -n to-app \
  --type Permanent --target-url "http://www.example.com/app/"

az network application-gateway url-path-map rule create \
  -g $RG --gateway-name $GW --path-map-name path-map \
  -n old-app-rule --paths /old-app "/old-app/*" \
  --redirect-config to-app
```

Do not redirect `/app` to `/`: the browser would leave `/app` and hit the default backend.

## 5. Common problem: page loads without CSS or images

The backend does not know it is published under `/app`. If its HTML asks for `/css/site.css`, that request does not match `/app/*` and goes to the default backend.

Fixes, best first:

1. Set the application's **base path** to `/app` (then you may not need to strip it).
2. Use **relative** links (`css/site.css`) and open the URL with a trailing slash: `/app/`.
3. Add path rules for the asset folders, such as `/css/*`, to the same pool.

## 6. Test

```bash
curl -i http://<gateway-ip>/app/
curl -i http://<gateway-ip>/app/login
```

Check the backend access log to see which path arrived:

```bash
sudo tail -f /var/log/nginx/access.log      # or /var/log/apache2/access.log
```

| Problem | Check |
|---|---|
| 404 | Override path is `/`, and the rule uses the right backend setting |
| 502 | Backend health and health probe (probe the backend path `/`, not `/app`) |
| Wrong server answers | Both `/app` and `/app/*` are in the path rule |

## Reference

[Microsoft Learn: backend settings, Override backend path](https://learn.microsoft.com/azure/application-gateway/configuration-http-settings)
