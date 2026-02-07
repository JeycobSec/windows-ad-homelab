# 🖥️ Windows Server 2022 Active Directory Homelab

## 📌 Overview
This project demonstrates building an enterprise-style Active Directory environment using a Linux host with KVM/QEMU virtualization.

The lab simulates a real-world corporate network with a Windows Server 2022 Domain Controller, Windows client machines, Organizational Units, security groups, and multiple Group Policy Objects (GPOs).

All infrastructure runs locally on:
- openSUSE Tumbleweed (host OS)
- KVM/QEMU (virtualization)
- Windows Server 2022 (Domain Controller)
- Windows 10 Enterprise (domain client)

---

## 🏗️ Architecture

![Architecture Diagram](screenshots/architecture-diagram.png)

---

## 🖥️ Lab Environment

### Host
- openSUSE Tumbleweed
- virt-manager
- KVM/QEMU
- 32GB RAM (ThinkPad X1 Carbon Gen 9)

### Virtual Machines
| Machine | Role | Notes |
|--------|-------|--------|
| DC01 | Windows Server 2022 | AD DS + DNS |
| CLIENT01 | Windows 10 Enterprise | Domain joined |

---

## 🌐 Network Configuration

### Domain Controller
- Static IP configured
- DNS pointing to itself
- Roles: Active Directory Domain Services + DNS

Proof:
![DC IP Config](screenshots/dc-ipconfig-all.png)

---

## 🗂️ Active Directory Design

### Organizational Units
- USA
- Europe
- Asia
  - Users
  - Computers/Servers

### Security Groups
- IT
- Accounting
- Management

---

## 🔐 Group Policy Objects (GPOs)

Configured policies:

- Disable USB devices
- Enforce desktop wallpaper
- Drive mappings
- Password policy (length/complexity)
- Account lockout policy
- Restrict Control Panel access

Overview:
![GPO Overview](screenshots/gpo-overview-list.png)

---

## ✅ Client Validation Tests

### Domain Join Success
![Domain Join](screenshots/client-domain-joined.png)

### DNS Connectivity to Domain Controller
![DNS Connectivity](screenshots/client-dns-connectivity.png)

### Password Policy Enforcement
![Password Policy](screenshots/password-policy-enforced.png)

### Password Length Requirement Test
![Password Length](screenshots/password-policy-length-test.png)

### Control Panel Restriction
![Control Panel Restricted](screenshots/control-panel-restricted.png)

---

## 🧪 Commands Used

### Check network configuration
ipconfig /all

### Verify applied GPOs
gpresult /r

### Test domain controller discovery
nltest /dsgetdc:domain.local

---

## 🎯 Skills Demonstrated

- Linux system administration
- KVM/QEMU virtualization
- Windows Server administration
- Active Directory Domain Services
- DNS configuration
- Organizational Unit design
- Group Policy management
- Security policy enforcement
- Domain client management
- Troubleshooting enterprise environments

---

## 🚀 Future Improvements

- Additional domain controller (replication)
- File server
- pfSense router
- Central logging/SIEM
- Automation with Ansible/Terraform
- Multiple clients

---

## 📚 Purpose

This lab was built for hands-on practice with enterprise infrastructure, system administration, and Active Directory management.

Designed as a portfolio project to demonstrate real-world IT and sysadmin skills.
