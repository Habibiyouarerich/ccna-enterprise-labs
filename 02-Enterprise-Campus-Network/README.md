# Enterprise Campus Network (L3 SVI Routing, LACP & Rapid PVST+)

![Enterprise Campus Topology](topology.png)

## Overview
Designed and deployed a three-tier redundant campus switching architecture featuring a **Cisco 3560 Multilayer Core Switch** (`Core-l3-switch`) and two **2960 Access Switches** (`Access-SW1`, `Access-SW2`). Implemented **Layer 3 SVI inter-VLAN routing**, **802.3ad LACP EtherChannel** port aggregation, **Rapid PVST+** root bridge placement, and **DTP trunk hardening**.

* **Packet Tracer Lab File:** [`enterprise-campus.pkt`](./enterprise-campus.pkt)

## IP Addressing & VLAN Architecture

| VLAN ID | Name | Subnet | SVI Gateway (`Core-l3-switch`) | Assigned Switch / Port |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `HR` | `10.10.10.0/24` | `10.10.10.1` | `Access-SW1` (`Fa0/1`) |
| **20** | `IT` | `10.10.20.0/24` | `10.10.20.1` | `Access-SW2` (`Fa0/1`) |
| **99** | `Native` | — | Untagged Trunk Native | All 802.1Q Trunks (`Po1`, `Po2`, `Fa0/24`) |

## Key Engineering Highlights
* **LACP Link Aggregation (`Po1` & `Po2`):** Bundled redundant uplinks from both access switches into active LACP port-channels (`SU` / `P`), manually matching `100 Mbps / full duplex` across mismatched `Fa0/1-2` and `Gi0/1-2` interfaces on `Po2`.
* **Rapid PVST+ Loop Prevention:** Configured `Core-l3-switch` as `root primary` across all VLANs and verified Rapid PVST+ convergence blocking the redundant cross-switch trunk (`Fa0/24`) while keeping a failover path active.
* **Layer 2 Security Hardening:** Migrated untagged trunk traffic off default VLAN 1 to dedicated `Native VLAN 99`, restricted allowed VLANs (`10,20,99`), disabled DTP negotiation (`switchport nonegotiate`), and enabled `spanning-tree portfast` on host ports.

## Verification & Proof of Convergence

### 1. LACP EtherChannel Summary (`Core-l3-switch`)

![EtherChannel Summary](R1_Etherchannel_Summary.png)

### 2. Layer 3 SVI Interfaces & Routing Table (`Core-l3-switch`)

![Core IP Interface Brief](R1_Interface_Brief.png )

![Core IP Route](R1_IP_Route.png)

### 3. Access Switch VLAN & Trunk Verification

#### Access-SW1 (`HR` — VLAN 10)

![Access-SW1 VLAN Brief](S1_VLAN_Brief.png)

![Access-SW1 IP Interface Brief](S1_Interface_Brief.png)

![Access-SW1 Interface Trunk] (S1_Trunk.png)

#### Access-SW2 (`IT` — VLAN 20)

![Access-SW2 VLAN Brief](S2_VLAN_Brief.png)

![Access-SW2 IP Interface Brief](S2_Interface_Brief.png)
