# Networking Made Simple

**Networking = devices talking to each other.**
To do that, they need an address, a path, and a few helpers.

---

## 1. Home Internet

Your **router** connects your devices to the internet.

```
Internet → Modem → Router → Laptop / Phone / Desktop
```

---

## 2. IP Address = Device's Address

Every device gets a number, like a house address.

```
192.168.1.105
```

Devices can talk only if they are on the same network (or routed correctly).

---

## 3. Packets and Routers

- Your data is cut into small pieces called **packets**.
- Each packet has: **who sent it**, **who gets it**, and **the data**.
- A **router** reads the destination and sends the packet to the next stop, like a post office sorting letters.

```
Laptop → Router → ISP → Internet → Server
```

---

## 4. DNS and DHCP

| Name | Simple meaning | Example |
|------|----------------|---------|
| **DNS** | Phonebook: name → IP | `google.com` → `142.250.195.78` |
| **DHCP** | Gives a new device an IP automatically | Phone joins WiFi → gets `192.168.1.105` |

```
You type google.com → DNS finds the IP → browser connects
```

---

## 5. Public vs Private

| | Public | Private |
|---|--------|---------|
| Reachable from internet? | Yes | No |
| Example | Website server | Your laptop at home |

Private IP ranges:

- `10.x.x.x` → companies
- `172.16.x.x – 172.31.x.x` → Docker, VMs
- `192.168.x.x` → home

---

## 6. NAT = Shared Public Address

Private devices have no public IP, so the router lends them its own.

```
Laptop (192.168.1.5)
   ↓
Router changes it to public IP (203.0.113.10)
   ↓
Internet (google.com)
   ↓
Reply comes back to router
   ↓
Router gives it to the laptop
```

**In the cloud:** a private server uses a **NAT Gateway** to go out to the internet (for updates) while staying hidden from outside.

---

## Opening a Website: All Steps

```mermaid
flowchart TD
    A[Join WiFi] --> B[DHCP gives IP]
    B --> C[Type google.com]
    C --> D[DNS finds IP]
    D --> E[Data sent as packets]
    E --> F[Router sends to internet, NAT changes IP]
    F --> G[Server replies]
    G --> H[Router sends reply to your laptop]
    H --> I[Page opens]
```

---

## Cheat Sheet

| Word | Meaning |
|------|---------|
| Router | Sends packets to the right place |
| IP | Device address |
| Packet | Small piece of data |
| DNS | Name → IP |
| DHCP | Auto-gives IP |
| NAT | Private IP → public IP |
| VPC | Your private network in the cloud |
