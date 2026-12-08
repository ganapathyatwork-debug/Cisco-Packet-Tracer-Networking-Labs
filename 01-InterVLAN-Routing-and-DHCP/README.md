# Lab 01: Multi-VLAN & DHCP (Router-on-a-Stick)

## Objective
Configure two isolated department VLANs (VLAN 10 IT and VLAN 20 HR) on a Cisco 2960 switch and enable automatic IP assignment (DHCP) and cross-VLAN routing using sub-interfaces on a Cisco 2911 router.

## IP Addressing & VLAN Table
| Device | Interface | VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 (Router0)** | `Gig0/0.10` | VLAN 10 (IT) | `192.168.10.1` | `255.255.255.0` | — |
| **R1 (Router0)** | `Gig0/0.20` | VLAN 20 (HR) | `192.168.20.1` | `255.255.255.0` | — |
| **PC0** | `FastEthernet0` | VLAN 10 (IT) | `192.168.10.11` (DHCP) | `255.255.255.0` | `192.168.10.1` |
| **PC1** | `FastEthernet0` | VLAN 10 (IT) | `192.168.10.12` (DHCP) | `255.255.255.0` | `192.168.10.1` |
| **PC2** | `FastEthernet0` | VLAN 20 (HR) | `192.168.20.11` (DHCP) | `255.255.255.0` | `192.168.20.1` |
| **PC3** | `FastEthernet0` | VLAN 20 (HR) | `192.168.20.12` (DHCP) | `255.255.255.0` | `192.168.20.1` |

## Verification & Proof of Work
### 1. Network Topology
![Topology](01_topology.png)

### 2. Router Sub-Interface Verification (`show ip interface brief`)
![Router CLI](02_router_cli_verification.png)

### 3. Switch VLAN Port Assignment (`show vlan brief`)
![Switch CLI](03_switch_vlan_verification.png)

### 4. DHCP Lease Verification (`PC0`)
![DHCP Config](04_dhcp_ip_config.png)

### 5. Inter-VLAN Ping Test (`192.168.10.11` to `192.168.20.11`)
![Ping Test](05_intervlan_ping_test.png)
