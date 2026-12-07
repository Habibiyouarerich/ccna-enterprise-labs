# Network Services Deployment (NAT/PAT, DHCP, DNS, NTP, Syslog & SSHv2)

![Network Services Topology](topology.png)

## Overview
Designed and deployed a core enterprise edge infrastructure on a **Cisco 2911 Router** (`R1-Edge`) providing automated client addressing (**DHCP**), local name resolution (**DNS**), outbound port address translation (**NAT/PAT Overload**), centralized time synchronization (**NTP**), event logging (**Syslog**), and encrypted remote administration (**SSHv2**).

* **Packet Tracer Lab File:** [`network-services.pkt`](./network-services.pkt)

## IP Addressing & Service Architecture

| Device / Role | Interface | IP Address | Services Provided / Configured |
| :--- | :--- | :--- | :--- |
| **`R1-Edge` (Inside)** | `Gi0/0` | `192.168.1.1/24` | `ip nat inside`, DHCP Server (`LAN_POOL`, `.1–.49` excluded), SSHv2 |
| **`R1-Edge` (Outside)** | `Gi0/1` | `203.0.113.1/30` | `ip nat outside`, PAT Overload public interface |
| **`Lan server`** | `Fa0` | `192.168.1.10/24` | DNS (`UDP/53`), NTP Stratum 1 (`UDP/123`), Syslog Collector (`UDP/514`) |
| **`Server1` (WAN)** | `Fa0` | `203.0.113.2/30` | External target host (`cisco.com`) |
| **`PC0` & `PC1`** | `Fa0` | `192.168.1.50–51` | Dynamic DHCP clients (`corp.local`) |

## Key Engineering Highlights
* **PAT Overload (`ip nat inside source list 1 interface Gi0/1 overload`):** Translated multiple private LAN hosts (`192.168.1.50` and `192.168.1.51`) concurrently behind a single public WAN IP (`203.0.113.1`) via port multiplexing.
* **DHCP Scope Hardening:** Reserved `.1–.49` via `ip dhcp excluded-address` to prevent IP conflicts with routers and infrastructure servers while automatically delivering Option 3 (Gateway) and Option 6 (DNS).
* **Centralized Observability (`NTP + Syslog`):** Synchronized `R1-Edge` to Stratum 2 via `192.168.1.10` and enabled millisecond log timestamps (`service timestamps log datetime msec`) forwarded to UDP port `514`.

## Verification & Proof of Convergence

### 1. NAT/PAT Overload Translations & Statistics

![NAT Translations](R1_NAT_Translations.png)

![NAT Statistics](R1_NAT_Statistics.png)

### 2. DHCP Server Bindings & Client IP Configuration

![DHCP Bindings](DHCP_Binding.png)

![Client ipconfig](IP_all.png)

### 3. DNS Resolution (`nslookup`) & External Connectivity

![DNS nslookup](nslookup.png)

![Outbound Ping](Ping.png)

### 4. NTP Synchronization & Remote Syslog Forwarding

![NTP Status](Ntp_status.png)

![Syslog Status](Logging.png)

### 4. SSH Verification

![SSH_Verification](SSHV2.png)
