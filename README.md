# Enterprise Network Design and Implementation

### Computer Networks – Semester Project

## 📌 Project Overview

This project demonstrates the design and implementation of an **enterprise-level computer network** using **Cisco Packet Tracer**. The network connects multiple independent city-based LANs through a WAN infrastructure while supporting active services such as VLANs, DHCP, dynamic routing, and PPP encapsulation.

The project is designed according to the **course requirements** and simulates a real-world enterprise network.

---

## 🎯 Objectives

* Design LANs with VLAN-based segmentation
* Implement WAN connectivity between multiple cities
* Configure dynamic routing using RIP version 2
* Apply PPP encapsulation on serial links
* Enable inter-city communication using enterprise networking concepts

---

## 🧱 Network Architecture

* **Total Routers:** 5

  * 4 City Routers
  * 1 Core Router (Central)
* **Topology:** Star topology (Core router in the center)
* **Tool Used:** Cisco Packet Tracer

Each city site contains:

* One router
* One switch
* Multiple VLANs
* End devices (PCs & Servers)

---

## 🖧 LAN Configuration (4 Requirements)

### 1️⃣ Multiple Switches and Router per Site

Each city site is implemented as an independent LAN with a router connected to a switch using Fast/Gigabit Ethernet.

---

### 2️⃣ VLAN Implementation

Each switch is configured with **three VLANs**:

| VLAN ID | Name    | Purpose         |
| ------- | ------- | --------------- |
| 10      | Student | Student PCs     |
| 20      | Staff   | Faculty & Staff |
| 30      | Server  | Servers         |

VLANs help in traffic separation, security, and better network management.

---

### 3️⃣ DHCP and Web Servers

* DHCP is used to automatically assign IP addresses to end devices.
* Web servers are placed in the Server VLAN to simulate enterprise services.

---

### 4️⃣ Spanning Tree Protocol (STP)

STP is enabled by default on switches to prevent switching loops and ensure network stability.

---

## 🌐 WAN Configuration (5 Requirements)

### 5️⃣ Five Routers (City-wise Naming)

Routers are named according to cities (e.g., Karachi, Lahore, Peshawar, Islamabad) to improve clarity and management.

---

### 6️⃣ Serial Connections

* Routers are interconnected using **Serial DCE/DTE links**
* `/30` subnets are used for point-to-point WAN links
* Clock rate is configured on the DCE side (Core Router)

---

### 7️⃣ PPP Encapsulation

PPP is configured on all serial interfaces instead of default HDLC because:

* It is vendor-independent
* Supports authentication
* Provides reliable WAN communication

---

### 8️⃣ RIP Version 2

Dynamic routing is implemented using **RIP v2**:

* Supports classless routing
* Works with VLSM
* Automatically shares routes between all routers

---

### 9️⃣ DNS and Logical Naming

* Routers are named city-wise
* Switches are named campus/business-wise
* Logical naming improves readability and network management
  (Optional DNS server can be used for name-to-IP resolution.)

---

## ✅ Verification and Testing

The network is verified using:

* `ping` for end-to-end connectivity
* `show ip route` to confirm RIP-learned routes
* `show interface serial` to verify WAN links

Successful pings between different cities confirm that both LAN and WAN configurations are working correctly.

---

## 🏁 Conclusion

This project successfully implements an enterprise-level network that meets all specified requirements. It demonstrates practical knowledge of LAN segmentation, WAN connectivity, dynamic routing, and protocol configuration using Cisco Packet Tracer.

---

## 🔮 Future Improvements

* Replace RIP with OSPF
* Add firewall and security policies
* Implement redundancy using HSRP
* Enable network monitoring using SNMP

---

## 👨‍🎓 Author

**BS Software Engineering Student**
Course: Computer Networks
Semester Project

---

## 🛠 Tools & Technologies

* Cisco Packet Tracer
* VLANs, RIP v2, PPP
* DHCP, STP
* Serial & Ethernet Networking


