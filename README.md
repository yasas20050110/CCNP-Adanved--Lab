# 🚀 End-to-End MPLS VPN Lab with VRF, MP-BGP & Route Redistribution

## 📌 Overview

This project demonstrates a complete **MPLS Layer 3 VPN (L3VPN)** deployment in a service provider environment.
It includes **multi-customer VRF segmentation**, **MP-BGP**, and **dynamic routing protocol redistribution**.

Two enterprise customers (**IBM** and **Dell**) are connected through a shared MPLS backbone while maintaining full traffic isolation using VRFs.

---

## 🧱 Network Architecture

* **Service Provider Core**

  * IGP: **OSPF**
  * MPLS enabled
  * MP-BGP for VPNv4 route exchange

* **Customer VRFs**

  * Separate routing instances per customer
  * Overlapping IP addressing supported

---

## 🏢 Customer Configuration

### 🔹 IBM VRF

* **RD:** `1:1`
* **Route Target:** `100:100`
* **Routing Protocol:** RIP v2

#### Sites:

* Site 1: `192.168.1.0/24`
* Site 2: `192.168.2.0/24`

---

### 🔹 Dell VRF

* **RD:** `2:2`
* **Route Target:** `200:20`
* **Routing Protocol:** EIGRP

#### Sites:

* Site 1: `192.168.1.0/24`
* Site 2: `192.168.2.0/24`

---

## 🌐 Key Features Implemented

* ✅ MPLS Core Configuration
* ✅ VRF Creation and Isolation
* ✅ Route Distinguisher (RD) & Route Target (RT)
* ✅ MP-BGP (VPNv4 Address Family)
* ✅ OSPF as IGP in Service Provider Network
* ✅ Multi-Protocol Redistribution:

  * RIP ↔ BGP (IBM)
  * EIGRP ↔ BGP (Dell)
* ✅ Overlapping IP Address Support

---

## 🔁 Routing Design

| Layer             | Protocol |
| ----------------- | -------- |
| Customer (IBM)    | RIP v2   |
| Customer (Dell)   | EIGRP    |
| Provider Core     | OSPF     |
| VPN Control Plane | MP-BGP   |

---

## 🔐 Traffic Isolation

* IBM and Dell use **identical IP ranges**
* VRF ensures:

  * No route leakage
  * Secure segmentation
  * Independent routing tables

---

## 🖼️ Topology

![Lab Topology](lab.png)

---

## ⚙️ Technologies Used

* MPLS (Label Switching)
* VRF (Virtual Routing and Forwarding)
* MP-BGP (Multiprotocol BGP - VPNv4)
* OSPF (Provider Core)
* RIP v2 (IBM)
* EIGRP (Dell)

---

## 🎯 Learning Objectives

This lab helps understand:

* How MPLS L3VPN works in real environments
* Interaction between **IGP and MP-BGP**
* Route redistribution between different protocols
* VRF-based multi-tenant network design

---

## 📂 Project Structure

```
.
├── lab.unl
├── lab.png
└── README.md
```

---

## ⚠️ Notes

* IOS images : c7200-adventerprisek9-mz.152-4.S6
* I Include It: put it eve-ng : "/opt/unetlab/addons/dynamips"
* Ensure MPLS and BGP support in your lab environment
* Designed for **CCNP / Service Provider level learning**
* You Wanna Test put "tes-lab.unl" file to eve-ng "/opt/unetlab/labs"

---

## 🙌 Author

**yasa sanjaya**


---

## ⭐ If you found this useful

Give this repo a star and share with others!
