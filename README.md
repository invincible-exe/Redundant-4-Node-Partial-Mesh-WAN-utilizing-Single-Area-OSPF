# Redundant 4-Node Partial Mesh WAN utilizing Single-Area OSPF

**Author:** Victor Nzioka 

## 📌 Project Objective
This repository contains a fully converged Cisco CCNA lab demonstrating enterprise-grade routing redundancy. The objective was to design, cable, and configure a Partial Mesh Wide Area Network (WAN) using Cisco IOS routers and dynamically route traffic across all subnets utilizing Single-Area OSPF (Open Shortest Path First). 

By implementing a redundant topology, the network is designed to survive a physical link failure by automatically recalculating the shortest path to the destination network.


### Hardware & Interfaces Used:
* **4x Cisco ISR Routers** equipped with NIM-2T Serial Modules for WAN links.
* **2x Cisco Catalyst 2960 Switches** for local area network (LAN) distribution.
* **Gigabit Ethernet (`Gig0/0/0`)** configured for local gateway routing (`/24` subnets).
* **Serial DCE/DTE connections** configured for router-to-router point-to-point links.

## ⚙️ Key Technologies & Protocols
* **Dynamic Routing:** Single-Area OSPF (Area 0) using Wildcard Masking.
* **Redundancy & Failover:** Partial Mesh design ensuring alternate route availability.
* **Address Resolution Protocol (ARP):** Verified MAC/IP bindings across remote networks.
* **ICMP / Ping Diagnostics:** End-to-end connectivity verified across multiple hops.

## 💻 Configuration Highlights

### OSPF Routing Implementation
Below is a snippet of the dynamic routing configuration applied to the Core Router, advertising both its local LAN and redundant WAN links into OSPF Area 0:

```text
R1> enable
R1# configure terminal
R1(config)# router ospf 1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
R1(config-router)# network 192.168.12.0 0.0.0.255 area 0
R1(config-router)# network 192.168.13.0 0.0.0.255 area 0
R1(config-router)# end
