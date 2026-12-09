# Experiment 01: Point-to-Point 4-Node Network & Bandwidth Performance Analysis

## Objective
Implement a 4-node point-to-point network topology (`PC0` — `Switch0` — `Sniffer0` — `PC1`) in Cisco Packet Tracer with duplex links, and analyze round-trip latency and packet delivery performance by varying link bandwidth and duplex/queue parameters.

## Topology & IP Addressing
| Device | Interface | IP Address | Subnet Mask | Role |
| :--- | :--- | :--- | :--- | :--- |
| **PC0** | `FastEthernet0` | `192.168.1.1` | `255.255.255.0` | Source Host |
| **Switch0** | `Fa0/1` – `Fa0/2` | — (Layer 2) | — | Bandwidth & Duplex Control |
| **Sniffer0** | `Port0` – `Port1` | — (Passive Tap) | — | Inline Packet Capture |
| **PC1** | `FastEthernet0` | `192.168.1.2` | `255.255.255.0` | Destination Host |

## Performance Comparison Results (`ping 192.168.1.2`)
| Test Case | Link Configuration | Packets Sent / Received | Packet Loss | Min RTT | Max RTT | Average RTT |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Run 1 (Baseline)** | `100 Mbps`, Full Duplex | 4 / 4 | `0%` | `0 ms` | `1 ms` | **`0 ms`** |
| **Run 2 (Reduced Bandwidth)** | `10 Mbps`, Varied Bandwidth / Duplex | 4 / 4 | `0%` | `0 ms` | `9 ms` | **`4 ms`** |

### Key Observation
Reducing link bandwidth from **100 Mbps** to **10 Mbps** increases transmission delay (serialization delay) on the link, raising the maximum round-trip time from **1 ms** to **9 ms** and average latency from **0 ms** to **4 ms**, while maintaining **0% packet loss** under normal ICMP load.

## Verification & Screenshots
### 1. Network Topology
![Topology](01_topology.png)

### 2. Switch Port Bandwidth & Duplex Configuration
![Switch Config](02_switch_bandwidth_duplex.png)

### 3. Inline Sniffer Packet Capture
![Sniffer Capture](03_sniffer_packet_capture.png)

### 4. ICMP Ping Latency Comparison
![Ping Performance](04_ping_performance_comparison.png)
