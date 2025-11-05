# 🌐 Databridge Company Network Design Project

![Status](https://img.shields.io/badge/Project%20Status-Completed-brightgreen)
![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-blue)
![Protocol](https://img.shields.io/badge/Network%20Security-ACL%20Rules-orange)
![Language](https://img.shields.io/badge/Configuration-Cisco%20IOS-lightgrey)

---

## 📌 Project Overview

This project implements a structured network topology for **Databridge Company**, connecting three departments:

- **Admin**
- **Sales**
- **HR**

A central Admin server hosts internal web services. **Access Control Lists (ACLs)** were used to strictly regulate which departments are allowed to access the server, ensuring secure communication.

---

## 🗂️ Network Topology Diagram

```mermaid
graph TD

A[Admin Network<br>192.168.10.0/24] -->|Gig0/0 192.168.10.1| R((Router))
B[Sales Network<br>192.168.20.0/24] -->|Gig0/1 192.168.20.1| R
C[HR Network<br>192.168.30.0/24] -->|Gig0/2 192.168.30.1| R

A1[Admin Server<br>192.168.10.5 - HTTP Enabled] --> A
A2[PCs] --> A
B1[Sales PCs] --> B
C1[HR PCs] --> C
🧰 Tools & Technologies
Tool / Technology	Purpose
Cisco Packet Tracer	Network design and simulation
Cisco IOS CLI	Router, ACL, DHCP configuration
HTTP Server Service	Provides internal web access
Ping / Web Browser	Connectivity testing

🌍 IP Addressing Scheme
Department	Network	Gateway	Subnet Mask
Admin	192.168.10.0	192.168.10.1	255.255.255.0
Sales	192.168.20.0	192.168.20.1	255.255.255.0
HR	192.168.30.0	192.168.30.1	255.255.255.0

🏗️ Key Configurations
🔹 Router Interface Setup
bash
Copy code
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/2
 ip address 192.168.30.1 255.255.255.0
 no shutdown
🔹 ACL Rules
✅ Sales → Allowed to access server
bash
Copy code
ip access-list extended SALES-ACL
 permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any
interface GigabitEthernet0/1
 ip access-group SALES-ACL in
❌ HR → Completely denied from server
bash
Copy code
ip access-list extended HR-ACL
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
interface GigabitEthernet0/2
 ip access-group HR-ACL in
✅ Results & Verification
Test	Expected	Result
Admin → Server	Allowed	✅ Success
Sales → Server	Allowed	✅ Success
HR → Server	Blocked	🔒 Access Denied

🎯 Key Takeaways
ACLs enforce controlled network access and security isolation.

Proper subnetting ensures clear departmental segmentation.

Traffic filtering reduces unauthorized access attempts.

Testing confirms reliability and correctness of configurations.

🔐 Importance of ACLs in Security
ACLs:

Protect sensitive assets from unauthorized access.

Support Zero Trust by enforcing “never trust, verify every request.”

Improve performance by filtering unnecessary traffic.

Help in compliance, auditing, and incident prevention.

🙌 Author
Ololade Odeseye
Module: Network Assignment — Network Design Project
