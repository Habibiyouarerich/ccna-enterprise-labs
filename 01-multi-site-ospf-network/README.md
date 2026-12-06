# Multi-Site Routed Network (OSPFv2 & Router-on-a-Stick)

![Multi-Site OSPF Topology](Topolgy.png)

## Overview
Designed and configured a two-site enterprise WAN connecting Headquarters (`R1-HQ`) and a Branch Office (`R2-Branch`) using **802.1Q Router-on-a-Stick** inter-VLAN routing, **Single-Area OSPFv2** over a `/30` point-to-point link, and hardened **SSHv2** management access.

* **Packet Tracer Lab File:** [`multi-site-ospf.pkt`](./multi-site-ospf.pkt)

## IP Addressing & VLAN Plan

| Site | Device | Interface | IP Address | VLAN / Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **HQ** | `R1-HQ` | `Gi0/0.10` | `192.168.10.1/24` | VLAN 10 (IT) Gateway |
| **HQ** | `R1-HQ` | `Gi0/0.20` | `192.168.20.1/24` | VLAN 20 (Staff) Gateway |
| **WAN** | `R1-HQ` ↔ `R2-Branch` | `Gi0/1` ↔ `Gi0/1` | `10.0.0.1/30` ↔ `10.0.0.2/30` | Point-to-Point OSPF Area 0 |
| **Branch** | `R2-Branch` | `Gi0/0.30` | `192.168.30.1/24` | VLAN 30 (HR) Gateway |
| **Branch** | `R2-Branch` | `Gi0/0.40` | `192.168.40.1/24` | VLAN 40 (Finance) Gateway |

## Key Engineering Highlights
* **OSPF Optimization & Security:** Configured `ip ospf network point-to-point` to eliminate unnecessary DR/BDR elections and set `passive-interface default` so OSPF Hellos are only sent across the WAN interface (`Gi0/1`).
* **Layer 2 Hardening:** Disabled Dynamic Trunking Protocol (`switchport nonegotiate`) on 802.1Q trunks and enabled `spanning-tree portfast` on end-user access ports.
* **Management Plane Security:** Enforced SSHv2 (`crypto key generate rsa modulus 2048`, `transport input ssh`) with local authentication across VTY lines.

## Verification & Proof of Convergence

### 1. OSPF Neighbor Adjacencies & Routing Tables

#### HQ Router (`R1-HQ`)

![R1 OSPF Neighbor](R1_OSPF_neighbor.png)

![R1 IP Route](R1_IP_Route.png)

#### Branch Router (`R2-Branch`)

![R2 OSPF Neighbor](R2_OSPF_neighbor.png)

![R2 IP Route](R2_IP_Route.png)

### 2. Switch VLAN & Interface Verification

#### HQ Switch (`SW1-HQ`)

![S1 VLAN Brief](S1_VLAN_Brief.png)

![S1 Interfaces Brief](S1_Interfaces_Brief.png)

#### Branch Switch (`SW2-Branch`)

![S2 VLAN Brief](S2_VLAN_Brief.png)

![S2 Interface Brief](S2_Interface_Brief.png)

### 3. End-to-End Cross-Site Ping (`PC0` → `PC2`)

![End-to-End Ping](Ping_PC0_to_PC2.png)
