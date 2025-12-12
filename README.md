# Computer Networks Final Project

## 📌 Project Overview

This project demonstrates the design and implementation of a **multi-branch enterprise network** using Cisco Packet Tracer. The network consists of **two branches (Branch 1 and Branch 2)** connected through a central router simulating Internet access. Each branch is securely segmented using VLANs and includes essential enterprise services such as DHCP, DNS, NAT, ACLs, STP, and Port Security.

The main goal of this project is to apply core **Computer Networks concepts** in a practical, scalable, and secure network design.

---

## 🎯 Objectives

* Design a full two-branch enterprise network
* Apply VLAN-based segmentation for departments
* Enable Inter-VLAN and inter-branch routing
* Provide DHCP and DNS services per branch
* Allow controlled Internet access using NAT/PAT
* Enforce security using ACLs and Port Security
* Prevent switching loops using STP

---

## 🏗 Network Architecture

* **Branches:** Branch 1 (B1) and Branch 2 (B2)
* **Departments per Branch:**

  * HR
  * IT
  * Sales
  * Servers
* **Topology Features:**

  * Redundant switch links
  * Router-on-a-stick for Inter-VLAN routing
  * Central router acting as ISP / Internet

---

## 🧩 VLAN Design

Each department is isolated in its own VLAN to improve security and manageability.

### Branch 1 VLANs

* VLAN 10 – HR → 192.168.10.0/24
* VLAN 20 – IT → 192.168.20.0/24
* VLAN 30 – Sales → 192.168.30.0/24
* VLAN 100 – Servers → 192.168.100.0/24

### Branch 2 VLANs

* VLAN 40 – HR → 192.168.40.0/24
* VLAN 50 – IT → 192.168.50.0/24
* VLAN 60 – Sales → 192.168.60.0/24
* VLAN 200 – Servers → 192.168.200.0/24

---

## 🔁 Inter-VLAN Routing

* Implemented using **Router-on-a-Stick**
* Sub-interfaces configured with `dot1Q` encapsulation
* Each VLAN uses the router sub-interface as its default gateway

---

## 🌐 Routing Between Branches

* Static routing is used between:

  * Branch 1 Router
  * Middle (ISP) Router
  * Branch 2 Router
* Ensures full inter-branch communication and correct NAT return paths

---

## 🖥 Servers & Network Services

Each branch contains a dedicated **Server VLAN**:

### Services Provided

* **DHCP Server**

  * Automatically assigns IP addresses per VLAN
* **DNS Server**

  * Resolves internal hostnames

### External Web Server

* IP Address: `66.41.22.6`
* Used to simulate Internet access for both branches

---

## 🔄 NAT / PAT

* Implemented on the ISP router
* Translates private IP addresses to a public IP
* Allows internal users to access the external web server
* Verified using NAT translation tables

---

## 🔐 Security Implementation

### Access Control Lists (ACLs)

* IT and Sales cannot communicate with each other
* HR Branch 1 has no web access
* HR Branch 2 allowed web access but denied DNS access

### Port Security

* Applied on access switch ports
* Maximum 1 MAC address per port
* Violation mode: **Shutdown**
* Unauthorized devices (Hacker PC) are automatically blocked

---

## 🌳 Spanning Tree Protocol (STP)

* Enabled on switches
* Prevents Layer 2 loops
* Ensures redundancy and failover
* Only one active forwarding path at a time

---


## ✅ Testing & Validation

The following tests were successfully performed:

* Inter-VLAN communication
* Inter-branch connectivity
* DHCP IP assignment and default gateway verification
* ACL enforcement (allowed & denied traffic)
* NAT translation verification
* Port Security violation detection
* STP operation confirmation

---

## 🧪 Tools Used

* Cisco Packet Tracer
* Cisco Routers & Switches
* PC and Server End Devices

