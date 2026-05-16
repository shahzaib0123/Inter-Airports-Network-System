# ✈️ Inter Airports Network System

A Wide Area Network (WAN) simulation connecting three airports of a single organization, built using **Cisco Packet Tracer**. The network implements VLAN segmentation, OSPF dynamic routing, inter-VLAN routing, and centralized DHCP across all sites.

---

## 🗺️ Network Topology

![Network Topology](topology.png)

---

## 🏗️ Project Overview

| Airport | Role |
|---------|------|
| Airport 1 | Main Airport — Head Office, central routing |
| Airport 2 | Cargo Airport |
| Airport 3 | Training Airport |

Each airport contains three departments, each isolated in its own VLAN:
- Arrival & Departure
- Air Traffic Control
- Airport Security

---

## 📡 IP Addressing & VLAN Scheme

### Airport 1 (Main Airport)
| VLAN | Department | Subnet | Gateway |
|------|-----------|--------|---------|
| 10 | Arrival & Departure | 192.168.3.0/24 | 192.168.3.1 |
| 20 | Air Traffic Control | 192.168.6.0/24 | 192.168.6.1 |
| 30 | Airport Security | 192.168.9.0/24 | 192.168.9.1 |

### Airport 2 (Cargo)
| VLAN | Department | Subnet |
|------|-----------|--------|
| 70 | Arrival & Departure | 192.168.13.0/24 |
| 80 | Air Traffic Control | 192.168.16.0/24 |
| 90 | Airport Security | 192.168.19.0/24 |

### Airport 3 (Training)
| VLAN | Department | Subnet |
|------|-----------|--------|
| 40 | Arrival & Departure | 192.168.23.0/24 |
| 50 | Air Traffic Control | 192.168.26.0/24 |
| 60 | Airport Security | 192.168.29.0/24 |

### WAN / Inter-Router Links
| Network | Purpose |
|---------|---------|
| 10.0.0.0/24 | Server Farm |
| 20.0.0.0/24 | Airport 1 → Airport 2 |
| 30.0.0.0/24 | Airport 1 → Airport 3 |

---

## ⚙️ Key Technologies Used

- **VLAN Segmentation** — each department isolated in its own VLAN across all airports
- **OSPF Dynamic Routing** — Process 1, Single Area 0, full connectivity between all sites
- **Router-on-a-Stick** — inter-VLAN routing via subinterfaces on the Airport 1 Main Router
- **DHCP** — centralized DHCP server at 192.168.90.20 (Main Server)
- **Serial WAN Links** — clock rate 64000 on all serial connections
- **Trunk Ports** — Layer 3 switch trunking to router
- **Layer 3 Switch** — VLAN assignment and uplink to main router

---

## 🔧 Core Router Configuration (Airport 1)

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.3.1 255.255.255.0

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.6.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.9.1 255.255.255.0

interface Serial0/0/0
 ip address 10.0.0.1 255.255.255.0
 clock rate 64000

router ospf 1
 network 192.168.3.0 0.0.0.255 area 0
 network 192.168.6.0 0.0.0.255 area 0
 network 192.168.9.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.255 area 0
 network 20.0.0.0 0.0.0.255 area 0
 network 30.0.0.0 0.0.0.255 area 0
```

---

## ✅ Testing & Verification

Commands used to verify the network:

```
show ip interface brief    → verify interface status and IP addresses
show ip route              → verify OSPF routes are learned
show vlan brief            → verify VLAN assignments
ping <destination>         → test connectivity between departments
traceroute <destination>   → trace path between airports
```

---

## 📁 Project Files

```
inter-airports-network/
│
├── airport_network_system.pkt   ← Cisco Packet Tracer simulation file
├── documentation.docx           ← Full project documentation
├── topology.png                 ← Network topology screenshot
└── README.md
```

---

## 🚀 How to Open

1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free with Cisco NetAcad account)
2. Open `airport_network_system.pkt`
3. Use the simulation mode to test connectivity between departments and airports

---

## 🛠️ Tools Used

- **Cisco Packet Tracer** — network simulation
- Cisco **3650-24PS** Layer 3 Switches
- Cisco **2960-24TT** Access Switches
- Cisco **Router-PT** Routers
- Server-PT for DHCP
