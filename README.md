\# Enterprise Network Design and Implementation Using Cisco Packet Tracer



\## 📌 Project Overview



This project demonstrates the design and implementation of a small enterprise network using Cisco Packet Tracer. The network is segmented into multiple departments using VLANs and provides communication between different networks using inter-VLAN routing and static routing.



\## 🎯 Objectives



\- Design a scalable enterprise network topology.

\- Implement VLAN-based network segmentation.

\- Configure Router-on-a-Stick for inter-VLAN communication.

\- Configure static routing between routers.

\- Provide connectivity between departments, servers, and IT networks.

\- Test and troubleshoot network connectivity.



\## 🏗️ Network Topology



The network consists of:



\- 1 Cisco Router

\- 3 Cisco Switches

\- 7 PCs



\## 🔧 Technologies \& Concepts Used



\- Cisco Packet Tracer

\- IPv4 Addressing

\- VLANs

\- VLAN Trunking

\- Router-on-a-Stick

\- Inter-VLAN Routing

\- Static Routing

\- Default Gateways

\- Network Troubleshooting



\## 🚀 Key Configurations



\### VLAN Configuration



\- VLAN 10 → HR

\- VLAN 20 → SALES

\- VLAN 30 → TECH



\### Router-on-a-Stick



R1 uses subinterfaces to route traffic between VLANs:



```text

G0/0.10 → VLAN 10 → 192.168.1.100

G0/0.20 → VLAN 20 → 192.168.2.100

G0/0.30 → VLAN 30 → 192.168.3.100





**Static Routing**



Static routes are configured to provide connectivity between the departmental networks and the IT network.





**🧪 Testing \& Verification**



Connectivity was tested using:



ping

show ip interface brief

show ip route

show vlan brief

show interfaces trunk





**Testing includes:**



* Same-VLAN connectivity
* Inter-VLAN connectivity
* Router-to-router connectivity
* PC-to-server connectivity
* Connectivity between departmental and IT networks
