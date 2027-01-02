# Azure Application Gateway + Nginx with HTTPS (self-signed certificate)

```
Client --HTTPS--> Application Gateway --HTTPS--> Nginx on VM --HTTP--> Nexus 8081/8082
```

Clients that trust your CA file get no warning. For a public site, use a domain and a certificate from a public authority.

## 1. Create subnet and public IP (Azure Cloud Shell)

Change the names. The subnet range must be free in your VNet and in the same VNet as the VM.

```bash
RG=my-resource-group
VNET=my-vnet
VM=my-nexus-vm

az network vnet subnet create -g $RG --vnet-name $VNET \
  -n appgw-subnet --address-prefixes 10.0.2.0/24

az network public-ip create -g $RG -n appgw-pip \
  --sku Standard --allocation-method Static

az network public-ip show -g $RG -n appgw-pip --query ipAddress -o tsv
```

Note the IP. It is `GW_IP` below.

## 2. Generate certificates (on the VM)

```bash
GW_IP=<gateway public IP>
mkdir -p ~/certs && cd ~/certs

# Your own certificate authority
openssl req -x509 -nodes -newkey rsa:4096 -days 1825 \
  -keyout ca.key -out ca.crt -subj "/CN=Nexus Local CA"

# Server certificate request
openssl req -nodes -newkey rsa:2048 \
  -keyout server.key -out server.csr -subj "/CN=nexus.internal"

# Sign it
printf "subjectAltName=DNS:nexus.internal,IP:%s\nbasicConstraints=CA:FALSE\nextendedKeyUsage=serverAuth\n" $GW_IP > san.ext

openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 365 -extfile san.ext -out server.crt

cat server.crt ca.crt > fullchain.crt

# PFX for Application Gateway (set a password when asked)
openssl pkcs12 -export -out nexus.pfx \
  -inkey server.key -in server.crt -certfile ca.crt
```

## 3. Configure Nginx (same terminal)

```bash
sudo apt update && sudo apt install -y nginx
sudo mkdir -p /etc/nginx/certs
sudo cp fullchain.crt server.key /etc/nginx/certs/

sudo tee /etc/nginx/conf.d/nexus.conf > /dev/null <<EOF
server {
    listen 443 ssl;
    server_name nexus.internal;

    ssl_certificate     /etc/nginx/certs/fullchain.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    client_max_body_size 0;
    proxy_request_buffering off;
    proxy_read_timeout 900s;

    proxy_set_header Host $GW_IP;
    proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;

    location /v2/ { proxy_pass http://127.0.0.1:8082; }
    location /    { proxy_pass http://127.0.0.1:8081; }
}
EOF

sudo nginx -t && sudo systemctl enable nginx && sudo systemctl restart nginx
```

## 4. Create the Application Gateway (Cloud Shell)

Copy the two files from the VM. Change the user name.

```bash
scp azureuser@20.245.129.134:certs/nexus.pfx azureuser@20.245.129.134:certs/ca.crt .
```

```bash
VM_IP=$(az vm show -d -g $RG -n $VM --query privateIps -o tsv)
read -s -p "PFX password: " PFX_PASS

az network application-gateway create -g $RG -n nexus-appgw \
  --sku Standard_v2 --capacity 1 \
  --vnet-name $VNET --subnet appgw-subnet \
  --public-ip-address appgw-pip \
  --frontend-port 443 \
  --cert-file ./nexus.pfx --cert-password "$PFX_PASS" \
  --servers $VM_IP \
  --http-settings-port 443 --http-settings-protocol Https \
  --priority 100

# Trust your CA for the backend connection
az network application-gateway root-cert create -g $RG \
  --gateway-name nexus-appgw -n nexus-ca --cert-file ./ca.crt

az network application-gateway probe create -g $RG --gateway-name nexus-appgw \
  -n nexus-probe --protocol Https --host nexus.internal \
  --path /service/rest/v1/status --interval 30 --timeout 30 --threshold 3

az network application-gateway http-settings update -g $RG \
  --gateway-name nexus-appgw -n appGatewayBackendHttpSettings \
  --root-certs nexus-ca --host-name nexus.internal \
  --probe nexus-probe --timeout 900
```

## 5. Redirect HTTP to HTTPS (Cloud Shell)

```bash
az network application-gateway frontend-port create -g $RG \
  --gateway-name nexus-appgw -n port80 --port 80

az network application-gateway http-listener create -g $RG \
  --gateway-name nexus-appgw -n httpListener \
  --frontend-ip appGatewayFrontendIP --frontend-port port80

az network application-gateway redirect-config create -g $RG \
  --gateway-name nexus-appgw -n http-to-https --type Permanent \
  --target-listener appGatewayHttpListener \
  --include-path true --include-query-string true

az network application-gateway rule create -g $RG \
  --gateway-name nexus-appgw -n redirect-rule --rule-type Basic \
  --http-listener httpListener --redirect-config http-to-https \
  --priority 200
```

## 6. Verify

```bash
az network application-gateway show-backend-health -g $RG -n nexus-appgw -o jsonc
curl --cacert ca.crt -I https://<GW_IP>/
```

Expect **Healthy** and `200`.

## 7. Docker client (Linux)

Copy `ca.crt` to the client, then:

```bash
sudo mkdir -p /etc/docker/certs.d/<GW_IP>
sudo cp ca.crt /etc/docker/certs.d/<GW_IP>/ca.crt
docker login <GW_IP>
```

This needs a Nexus Docker repository on HTTP connector 8082, published as `127.0.0.1:8082:8082`, and the Docker Bearer Token Realm turned on.

## Notes

- Keep `ca.key` and `server.key` private.
- The VM must allow port 443 from `10.0.2.0/24`.
- Application Gateway is billed while it runs. You don't need the load balancer as well; remove it if you aren't using it.
