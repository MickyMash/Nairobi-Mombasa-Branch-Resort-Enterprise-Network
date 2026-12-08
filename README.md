
# Multi-Site Resort & Hospitality Enterprise Network (Version 2.0)

## 📌 Project Overview
This project is a Cisco Packet Tracer simulation of a resilient, multi-site enterprise network for a large Resort and Hospitality organization. It connects the Corporate Headquarters (Nairobi) to a major Resort Branch (Mombasa). 

**Version 2.0 Upgrade:** This topology has been heavily expanded to include a fully redundant Branch site, an extensive Zero-Trust ACL matrix, dedicated Management VLANs, and a pivot to Autonomous APs for wireless stability.

![Network Topology](topology-v2.png)

## 🛠️ Technologies & Protocols Implemented
*   **Layer 2 Switching:** VLANs, 802.1Q Trunking, Rapid PVST+ (Per-VLAN Root Bridging).
*   **High Availability:** HSRP (Hot Standby Router Protocol) at both sites. LACP EtherChannels for link aggregation.
*   **Routing & WAN:** OSPFv2 for internal routing. GRE Tunnels wrapped in Site-to-Site IPsec VPN (AES-256) to encrypt traffic over the public ISP network.
*   **Zero-Trust Security:** Extensive Extended ACLs blocking inter-site access to sensitive Server Farms. Port Security, DHCP Snooping, and Dynamic ARP Inspection (DAI) enabled at the access layer.
*   **Management:** Dedicated Management VLAN 99, SSHv2 enforced across all devices, VTP for domain management.
*   **Wireless:** Autonomous Access Points deployed on dedicated Guest VLANs for hotel guests.

## 🗺️ Site Segmentation & IP Scheme
| Site | VLAN | Purpose | Subnet |
| :--- | :--- | :--- | :--- |
| HQ (NBO) | 10 | Corp Reservations | 192.168.10.0/24 |
| HQ (NBO) | 20 | Finance | 192.168.20.0/24 |
| HQ (NBO) | 30 | Marketing & Events | 192.168.30.0/24 |
| HQ (NBO) | 40 | Guest Waiting Area | 192.168.40.0/24 |
| Resort (MBA)| 15 | Reception | 192.168.15.0/24 |
| Resort (MBA)| 25 | Housekeeping | 192.168.25.0/24 |
| Resort (MBA)| 35 | Resort Staff | 192.168.35.0/24 |
| Resort (MBA)| 45 | Guest Waiting Area | 192.168.45.0/24 |
| Both | 99 | Management | 192.168.X.99.0/24 |

## 🧠 Key Challenges & Solutions
*   **Challenge:** Ensuring HQ Finance (VLAN 20) and Resort Staff (VLAN 35) could not access the opposite site's critical servers.
    *   **Solution:** Authored and applied Extended ACLs on the core routers to deny specific source/destination IP pairs, ensuring strict data isolation between the sites while maintaining routing for general traffic.
*   **Challenge:** Preventing Spanning Tree from blocking the redundant LACP links between the Multilayer switches.
    *   **Solution:** Configured Rapid PVST+ and manually assigned Root Bridge priorities. `HQ-MLS1` was set as the primary root for VLANs 10-30, while `HQ-MLS2` was set as primary for VLANs 40+, load-balancing the topology.
*   **Challenge:** Packet Tracer 9.0.0 introduced bugs with the Wireless LAN Controller (WLC) CAPWAP association. 
    *   **Solution:** Opted to pivot from a centralized WLC to Autonomous Access Points to ensure 100% stability and functionality of the routing protocols and security configurations.

## 📂 Repository Structure
*   `topology-v2.png` - High-resolution network map.
*   `Enterprise-Network-v2.pkt` - The full Cisco Packet Tracer simulation file.
*   `configs-v2/` - Raw CLI configurations for all routers and switches.

## 🚀 How to Test
1. Download and open `Enterprise-Network-v2.pkt` in Packet Tracer.
2. Allow time for OSPF and HSRP to converge.
3. Ping from an HQ PC to a Resort PC to verify end-to-end routing.
4. Attempt to ping the Resort Server Farm from a Guest PC to verify the ACLs are blocking unauthorized access.
