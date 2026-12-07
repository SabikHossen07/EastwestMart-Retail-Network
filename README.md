<div align="center">

# EastwestMart Retail Branch Network

**Design and implementation of a three-branch retail network using Cisco Packet Tracer**

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=flat-square&logo=cisco&logoColor=white)
![IPv4](https://img.shields.io/badge/IPv4-Subnetting-167D8D?style=flat-square)
![Routing](https://img.shields.io/badge/Routing-Static-243B53?style=flat-square)
![Wireless](https://img.shields.io/badge/Wi--Fi-WPA2--PSK-2E7D32?style=flat-square)
![Academic](https://img.shields.io/badge/CSE350-Fall%202026-7554A3?style=flat-square)

*Connecting retail branches through efficient IP addressing, centralized services, and wired and wireless communication.*

**3 Branches · 22 Devices · 6 IPv4 Subnets · 1 Central Server**

[Packet Tracer Project](simulation/EastwestMart-Retail-Network.pkt) · [Project Report](docs/Project-Report.pdf) · [Presentation](docs/Final-Presentation.pptx)

</div>

## Network topology

![Final EastwestMart Packet Tracer topology with IP labels](docs/screenshots/01-network-topology.png)

*Actual network screenshot supplied by the project team. Each branch has its own switched LAN, and the three routers are directly interconnected in a triangular full mesh.*

## Project overview

EastwestMart is a simulated small retail business with three branches. The project connects independent local networks so that managers, cashiers and wireless staff can communicate and access shared internal services. A central server in Branch 1 supplies DHCP, DNS, a company web portal and internal email. Each branch also has its own network printer and wireless access point.

Developed for **CSE350 — Data Communications**, Section 03, Fall 2026, Department of Computer Science and Engineering, East West University.

## Key features

- Three independent IPv4 LANs connected using static routing.
- Triangular router topology with three point-to-point Ethernet links.
- Efficient `/24` LAN and `/30` inter-router subnet allocation.
- Centralized DHCP for Branch 1 and static addressing for Branches 2 and 3.
- DNS resolution and an internal HTTP company website accessible across branches.
- Internal email using SMTP and POP3.
- WPA2-PSK/AES wireless staff access and local printer connectivity.
- Connectivity verification using Cisco IOS CLI, ping, traceroute, web browser and email clients.

## Architecture

![Initial logical network design](docs/screenshots/02-logical-design.png)

| Component | Quantity | Function |
|---|---:|---|
| Cisco 2911 routers | 3 | Inter-branch routing |
| Cisco 2960-24TT switches | 3 | Layer 2 LAN connectivity |
| PCs | 6 | Manager and cashier workstations |
| Laptops | 3 | Wireless staff access |
| Access points | 3 | Wireless-to-wired bridging |
| Printers | 3 | Local network printer endpoints |
| Server-PT | 1 | Central network services |
| **Total** | **22** | |

### IP addressing and subnetting

| Branch LAN | Network | Subnet mask | Default gateway |
|---|---|---|---|
| Branch 1 | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` |
| Branch 2 | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` |
| Branch 3 | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` |

Each LAN allows 254 usable host addresses. Each `/30` WAN subnet has two usable host addresses and uses mask `255.255.255.252`.

| Router link | Subnet | Interface endpoints |
|---|---|---|
| R1–R2 | `10.0.12.0/30` | R1 `.1`, R2 `.2` |
| R1–R3 | `10.0.13.0/30` | R1 `.1`, R3 `.2` |
| R2–R3 | `10.0.23.0/30` | R2 `.1`, R3 `.2` |

### Router interfaces

| Router | G0/0 — LAN | G0/1 — WAN | G0/2 — WAN |
|---|---|---|---|
| R1 | `192.168.10.1/24` | `10.0.12.1/30` | `10.0.13.1/30` |
| R2 | `192.168.20.1/24` | `10.0.12.2/30` | `10.0.23.1/30` |
| R3 | `192.168.30.1/24` | `10.0.23.2/30` | `10.0.13.2/30` |

### End-device addresses

| Device | Branch 1 | Branch 2 | Branch 3 |
|---|---|---|---|
| Manager PC | `192.168.10.11` | `192.168.20.11` | `192.168.30.11` |
| Cashier PC | `192.168.10.100` | `192.168.20.12` | `192.168.30.12` |
| Staff laptop | `192.168.10.101` | `192.168.20.101` | `192.168.30.101` |
| Printer | `192.168.10.50` | `192.168.20.50` | `192.168.30.50` |
| Central server | `192.168.10.10` | — | — |

All listed endpoints use `/24`. Branch 1 cashier and laptop addresses are recorded DHCP leases and may change; the other listed endpoint addresses follow the documented static plan. Branch 2 and 3 cashier assignment modes are based on the documented design. Central DNS: `192.168.10.10`.

## Routing configuration

Two static routes per router connect the remote branch LANs. For example, on R1:

```text
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.12.2
ip route 192.168.30.0 255.255.255.0 10.0.13.2
end
```

| Router | Destination network | Next hop |
|---|---|---|
| R1 | `192.168.20.0/24` | `10.0.12.2` |
| R1 | `192.168.30.0/24` | `10.0.13.2` |
| R2 | `192.168.10.0/24` | `10.0.12.1` |
| R2 | `192.168.30.0/24` | `10.0.23.2` |
| R3 | `192.168.10.0/24` | `10.0.13.1` |
| R3 | `192.168.20.0/24` | `10.0.23.1` |

Reconstruction commands from the report: [R1](configs/R1.txt) · [R2](configs/R2.txt) · [R3](configs/R3.txt). These are documented CLI examples, not exported running configurations. The included `.pkt` already contains the submitted project; use the commands as a reference if rebuilding it.

## Central server and services

**Server IP:** `192.168.10.10/24` · **Gateway:** `192.168.10.1`

| Service | Protocol / port | Configuration |
|---|---|---|
| DHCP | UDP 67/68 | `serverPool`, `192.168.10.100–129`, 30 leases; Branch 1 only |
| DNS | UDP/TCP 53 | `www.eastwestmart.local` and documented `mail.eastwestmart.local` resolve to `192.168.10.10` |
| HTTP | TCP 80 | Internal company web portal at `http://www.eastwestmart.local` |
| SMTP | TCP 25 | Send internal mail using domain `eastwestmart.com` |
| POP3 | TCP 110 | Receive internal mail from the central server |

HTTPS was enabled but not independently tested. FTP and dynamic routing are not claimed as implemented features of this project. The internal hostnames are for Packet Tracer, not public Internet destinations.

### Wireless networks

| Branch | SSID | Client addressing |
|---|---|---|
| 1 | `EastwestMart-B1` | DHCP |
| 2 | `EastwestMart-B2` | Static |
| 3 | `EastwestMart-B3` | Static |

All three WLANs use WPA2-PSK with AES and WPC300N laptop wireless modules. Passphrases are not reproduced in this README.

## Getting started

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) using Cisco's official distribution. Use a release compatible with the supplied `.pkt`; the exact authoring version is not documented here.
2. Download this repository (Code → Download ZIP) and extract it, or clone it after it is published.
3. Open `simulation/EastwestMart-Retail-Network.pkt` in Packet Tracer using **File → Open**.
4. Inspect the topology and allow devices to initialize. Use Realtime mode for interactive verification.
5. On a branch router, open the CLI and run:

   ```text
   enable
   show ip interface brief
   show ip route
   ```

6. On B1-Manager-PC, open **Desktop → Command Prompt**:

   ```text
   ping 192.168.10.1
   ping 192.168.20.11
   ping 192.168.30.11
   tracert 192.168.30.11
   ping www.eastwestmart.local
   ```

7. On any branch manager PC, open **Desktop → Web Browser** and enter `http://www.eastwestmart.local`.
8. For email, use the configured manager accounts in **Desktop → Email**, compose a message from Branch 1 to `b2manager@eastwestmart.com`, then click **Receive** on the Branch 2 manager PC. Check existing account configuration if authentication is required.

## Testing and results

The following are recorded observations from the supplied report and slides, rather than new tests performed on the packaged `.pkt`.

| Test | Documented outcome |
|---|---|
| Local gateway pings | 4/4 replies in each branch; 0% loss |
| B1 → B2 and B1 → B3 pings | 3/4 replies each on the first captured runs; 25% initial loss (possibly ARP resolution) |
| B1 → B3 traceroute | Completed: `192.168.10.1` → `10.0.13.2` → `192.168.30.11` |
| DHCP | B1 cashier and laptop received valid `.100` and `.101` leases |
| DNS and HTTP | Website hostname resolved; portal opened from all three branches |
| Wireless and printer | Gateway reachability documented; B2 printer ping returned 4/4 replies |
| Internal email | Successful B1 → B2 and B2 → B3 manager inbox retrieval |

<details>
<summary><strong>View ping and traceroute evidence</strong></summary>

![Documented inter-branch ping and traceroute](docs/screenshots/03-ping-and-traceroute.png)

</details>

<details>
<summary><strong>View internal website access from all branches</strong></summary>

![Website access from branches 1 and 2](docs/screenshots/04-web-access-branches-1-and-2.png)

![Website access from branch 3](docs/screenshots/05-web-access-branch-3.png)

</details>

<details>
<summary><strong>View cross-branch email delivery</strong></summary>

![Successful internal email inbox captures](docs/screenshots/06-email-delivery.png)

</details>

## Repository structure

```text
EastwestMart-Retail-Network/
├── simulation/
│   └── EastwestMart-Retail-Network.pkt
├── configs/
│   ├── R1.txt
│   ├── R2.txt
│   └── R3.txt
├── docs/
│   ├── Project-Report.pdf
│   ├── Final-Presentation.pptx
│   └── screenshots/
│       ├── 01-network-topology.png
│       ├── 02-logical-design.png
│       ├── 03-ping-and-traceroute.png
│       ├── 04-web-access-branches-1-and-2.png
│       ├── 05-web-access-branch-3.png
│       └── 06-email-delivery.png
├── .gitignore
└── README.md
```

## Limitations and future improvements

- The physical router triangle offers alternative links, but the configured static routes do not automatically fail over. Floating static routes or dynamic routing could improve resilience.
- DHCP is limited to Branch 1; additional pools and DHCP relay could support other branches.
- The central server is a single point of failure. Redundancy and configuration backups could improve availability.
- Printer reachability is documented, but actual printing is not tested. Email evidence covers two manager-to-manager paths, not every account. HTTPS was not separately verified.
- This is an educational private-network simulation, not a production-grade network. Future extensions could include VLANs, ACLs and stronger authentication/encrypted mail transport.

## Documentation and credits

| Resource | File |
|---|---|
| Packet Tracer simulation | [Download .pkt](simulation/EastwestMart-Retail-Network.pkt) |
| Final project report (18 pages) | [PDF](docs/Project-Report.pdf) |
| Final presentation (26 slides) | [PowerPoint](docs/Final-Presentation.pptx) |

**Project team**

- Md. Sabik Hossen
- Mohammad Tauhid Hossain
- Raisul Islam Al Sami

**Course:** CSE350 — Data Communications, Section 03, Fall 2026  
**Instructor:** Md Akhtaruzzaman Adnan  
**Institution:** Department of CSE, East West University  
**Submission date:** 7 December 2026

Academic coursework. No open-source license has been assigned in this package. Before public sharing, obtain team approval and review the original report and presentation for student IDs, and the Packet Tracer file for embedded lab passwords, saved mail and Wi-Fi credentials. Do not use real credentials in the simulation.

---

<div align="center">

**EastwestMart — Connecting branches, sharing resources, enabling communication.**

</div>
