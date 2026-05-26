# MediCare Clinic — Network Security Design

**UTIVA Cybersecurity Internship 2026 | Task 1 & Task 4**

---

## Project Overview

Acting as a junior cybersecurity analyst for MediCare Clinic — a simulated private healthcare facility — I designed and implemented a secure network infrastructure from scratch using Cisco Packet Tracer.

The clinic handles sensitive patient records, billing data, and networked medical devices. Management reported unusual network slowness and requested a full security assessment.

---
<img width="960" height="355" alt="image" src="https://github.com/user-attachments/assets/cf36260c-ec99-493a-8157-5a90a68ffe8e" />

## Network Architecture

Designed using a **defence-in-depth** approach with 6 security layers:

| Layer | Implementation |
|-------|---------------|
| Network Segmentation | 6 VLANs separating devices by function |
| Perimeter Firewall | Cisco ASA 5505 (pfSense) |
| Access Control Lists | 4 ACLs controlling inter-VLAN traffic |
| Port Security | Max 1 device per port, violation restrict |
| Unused Port Shutdown | Fa0/15-24 on VLAN 99, administratively disabled |
| DMZ Zone | VLAN 60 hosting patient web portal |

---
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/4d67c06a-796f-4990-93a1-6cae3418b024" />

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/115af99b-8b3a-4c6f-a95d-449a7d066fed" />

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/cd8b9d85-12b6-4bc3-86d3-d5ac9ecc2eab" />


## VLAN Design

| VLAN | Name | Subnet | Devices |
|------|------|--------|---------|
| VLAN 10 | SERVERS | 192.168.1.0/24 | EMR, DB, File, Backup servers |
| VLAN 20 | CLINICAL | 192.168.2.0/24 | Workstations, Admin, Reception |
| VLAN 30 | LAPTOPS | 192.168.3.0/24 | Staff laptops, WAPs |
| VLAN 40 | MEDDEVICES | 192.168.4.0/24 | X-Ray machine, Vital monitors |
| VLAN 50 | IOT | 192.168.5.0/24 | CCTV cameras (fully isolated) |
| VLAN 60 | DMZ | 192.168.6.0/24 | Patient web portal |
| VLAN 99 | UNUSED | N/A | All unused ports (disabled) |

---

## Access Control Lists

```
BLOCK_IOT:        deny ip 192.168.5.0 0.0.0.255 any
BLOCK_MEDICAL:    deny ip 192.168.4.0 0.0.0.255 any
SERVERS_ONLY:     permit VLAN20,30 → VLAN10 only
DMZ_POLICY:       permit HTTP/HTTPS → VLAN60, deny VLAN60 → VLAN10
```

---

## Switch Configuration

```
switchport trunk encapsulation dot1q
switchport mode trunk
switchport port-security maximum 1
switchport port-security violation restrict
```

---

## Tools Used

- Cisco Packet Tracer 9.0
- CLI (Command Line Interface)

---

## Key Takeaway

> VLAN segmentation directly limits the blast radius of any breach. Even if VLAN 20 (clinical workstations) is compromised, ACLs prevent lateral movement to VLAN 10 (patient records servers).
>

