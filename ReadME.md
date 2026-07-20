
# 🏦 SmartBank Network Infrastructure & ATM Management System

A complete enterprise-level Bank Management Network designed in Cisco Packet Tracer featuring:

- Multi-floor banking infrastructure
- VLAN segmentation
- Inter-VLAN Routing
- OSPF Dynamic Routing
- DHCP Services
- DNS Services
- HTTP Banking Portal
- ATM Network Integration
- Secure Departmental Communication

---

# 📌 Project Overview

This project simulates a real-world banking environment consisting of multiple departments distributed across different floors.

Each department is logically separated using VLANs while still allowing secure communication through Layer-3 switching and dynamic routing protocols.

The network also includes an ATM branch connected through a dedicated router to simulate real banking ATM operations.

---

# 🏗 Network Architecture

## Core Components

- Core Router Network
- Layer 3 Switch
- Layer 2 Access Switches
- Banking Server
- ATM Router
- ATM Switch
- Customer PCs
- Employee PCs

---

# 🌐 Routing Protocol

## OSPF (Open Shortest Path First)

Configured Process ID:

```bash
router ospf 10
```

Used for:

- Dynamic route exchange
- Fast convergence
- Scalable branch connectivity

---

# 🔀 VLAN Configuration

# 🔀 VLAN Configuration

| VLAN | Department |
|--------|------------|
| 10 | Human Resources (HR) |
| 20 | Customer Support |
| 30 | Finance |
| 40 | Loans Department |
| 50 | IT Department |
| 60 | Management |
| 70 | Administration |
| 80 | Accounts |
| 90 | Customer Services |
| 100 | Operations |
| 110 | Security Department |
| 120 | Guest Services |
| 130 | ATM Network |
# 📡 Subnetting Scheme
| VLAN | Network Address | Gateway |
|--------|----------------|----------|
| VLAN 10 | 192.168.10.0/26 | 192.168.10.1 |
| VLAN 20 | 192.168.10.64/26 | 192.168.10.65 |
| VLAN 30 | 192.168.10.128/26 | 192.168.10.129 |
| VLAN 40 | 192.168.10.192/26 | 192.168.10.193 |
| VLAN 50 | 192.168.11.0/26 | 192.168.11.1 |
| VLAN 60 | 192.168.11.64/26 | 192.168.11.65 |
| VLAN 70 | 192.168.11.128/26 | 192.168.11.129 |
| VLAN 80 | 192.168.11.192/26 | 192.168.11.193 |
| VLAN 90 | 192.168.12.0/26 | 192.168.12.1 |
| VLAN 100 | 192.168.12.64/26 | 192.168.12.65 |
| VLAN 110 | 192.168.12.128/26 | 192.168.12.129 |
| VLAN 120 | 192.168.12.192/26 | 192.168.12.193 |
| ATM VLAN 130 | 192.168.13.0/26 | 192.168.13.1 |
---
# 🏢 Building Structure

## Floor 1
- VLAN 10
- VLAN 20
- VLAN 30

## Floor 2
- VLAN 40
- VLAN 50
- VLAN 60

## Floor 3
- VLAN 70
- VLAN 80
- VLAN 90

## Floor 4
- VLAN 100
- VLAN 110
- VLAN 120
- Server Room

## ATM Branch
- VLAN 130
- ATM Router
- ATM Switch
- ATM Client
# 🔄 Inter-VLAN Routing

Implemented using:

- Cisco Layer 3 Switch
- Switch Virtual Interfaces (SVIs)
- IP Routing Enabled

Example:

```bash
interface vlan 10
ip address 192.168.10.1 255.255.255.192

interface vlan 20
ip address 192.168.10.65 255.255.255.192

ip routing
```

Result:

✅ All VLANs can communicate securely.

---

# 🖥 DHCP Configuration

A centralized DHCP server automatically assigns:

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server

Benefits:

- Automatic client configuration
- Reduced administrative effort
- Centralized IP management

---

# 🌍 DNS Service

DNS server resolves:

- Banking Website
- Internal Services
- ATM Portal

Example:

bank.local

---

# 🌐 Banking Web Portal

Features:

- Login Page
- Customer Dashboard
- Account Information
- ATM Simulation

Technologies:

- HTML
- CSS
- JavaScript

---

# 🏧 ATM Integration

A dedicated ATM branch was connected using:

- ATM Router
- ATM Switch
- ATM Client PC

ATM Network:

```text
ATM PC
   │
ATM Switch
   │
ATM Router
   │
Core Router
```

ATM Router OSPF Configuration:

```bash
router ospf 10
network 10.10.60.0 0.0.0.3 area 0
network 192.168.13.0 0.0.0.63 area 0
```

ATM Services:

- Balance Inquiry
- Cash Withdrawal
- Deposit Simulation
- Account Verification

---

# 🔒 Security Features

- VLAN Segmentation
- Department Isolation
- Dynamic Routing
- Controlled Gateway Access
- DNS Resolution


# 🧪 Testing Performed

✔ VLAN Connectivity

✔ Inter-VLAN Routing

✔ DHCP Address Assignment

✔ DNS Resolution

✔ HTTP Access

✔ ATM Connectivity

✔ OSPF Neighbor Formation

✔ End-to-End Communication

---

# 🛠 Technologies Used

- Cisco Packet Tracer
- Cisco Routers
- Cisco Layer 3 Switches
- OSPF
- DHCP
- DNS
- HTTP
- VLANs
- HTML
- CSS
- JavaScript

---

# 🎯 Learning Outcomes

This project demonstrates:

- Enterprise Network Design
- Routing and Switching
- VLAN Implementation
- Inter-VLAN Routing
- Dynamic Routing with OSPF
- DHCP & DNS Deployment
- ATM Network Integration
- Banking Infrastructure Simulation

---
<img width="1279" height="720" alt="WhatsApp Image 2026-07-16 at 5 46 00 PM" src="https://github.com/user-attachments/assets/a29b554a-985e-4a5f-b492-c6a9acb55d38" />
<img width="1279" height="720" alt="WhatsApp Image 2026-07-16 at 5 47 56 PM" src="https://github.com/user-attachments/assets/d2d5b03d-6e58-46c7-b8fe-fe79561fb4a7" />
<img width="853" height="718" alt="WhatsApp Image 2026-07-16 at 5 25 15 PM" src="https://github.com/user-attachments/assets/49d41874-a471-4992-a991-cb91cffce324" />
# 👩‍💻 Author

Zainab Fatima

BS Computer Science

University of Management and Technology (UMT)

Lahore, Pakistan
