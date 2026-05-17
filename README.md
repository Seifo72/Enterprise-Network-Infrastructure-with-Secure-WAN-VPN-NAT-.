# Enterprise-Network-Infrastructure-with-Secure-WAN-VPN-NAT
A secure and scalable enterprise network simulation featuring Multi-VLANs, DHCP, Dynamic NAT (PAT), and Site-to-Site GRE VPN Tunnels using Cisco Packet Tracer.
# Enterprise Network Infrastructure with Secure WAN (VPN & NAT)

## Project Overview
This project demonstrates the design and simulation of a secure, scalable enterprise network for a hospitality organization using **Cisco Packet Tracer 9.0**. It connects two hotel branches (Hotel A & Hotel B) securely to a central Headquarters (HQ) through a simulated Internet Service Provider (ISP) core.

## Network Architecture & Topology
* **Core Layout:** Hub-and-Spoke Topology where HQ acts as the Hub and hotel branches act as Spokes.
* **IP Addressing:** Managed using Class-B public addresses for WAN links and structured private IP subnets for internal LANs.

## Key Technical Features Implemented
1. **Layer 2 Segmentation (VLANs):** Separated Guest networks from Admin networks to enforce security boundaries.
2. **Dynamic Host Configuration Protocol (DHCP):** Implemented on routers with optimized **Short Lease Times** to handle high guest turnover efficiently.
3. **Network Address Translation (NAT/PAT):** Dynamic NAT overloading configured on branch routers to grant internet access while protecting internal IPs.
4. **Site-to-Site VPN (GRE Tunnels):** Created secure tunnels over the ISP between HQ and branches for safe data transmission (e.g., booking/reservation servers).
5. **NAT Exemption:** Resolved traffic conflicts by using Extended Access Control Lists (ACLs) to bypass NAT for VPN-bound traffic.

## How to Run the Simulation
1. Download the `Project.pkt` file from this repository.
2. Open it using **Cisco Packet Tracer** (v9.0 or higher).
3. Use the **Simulation Mode** or **Command Prompt** on any Guest PC to verify connectivity (`ping` or `tracert`) to the HQ Server.
