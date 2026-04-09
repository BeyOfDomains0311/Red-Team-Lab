# Red-Team-Lab
Technical documentation and post-mortem for my Offensive Security Home Lab build.
# 🛡️ Offensive Security Lab: Infrastructure Post-Mortem
**Project Scope:** Deploying a Proxmox-based Red Team Lab on Legacy Enterprise Hardware.

## 📖 The "Trial by Fire" (Development Log)

Building this lab was a masterclass in troubleshooting legacy constraints. This project began with an OptiPlex-style chassis running a **Pentium G630** on a severely outdated **A03 BIOS**.

### **Phase 1: The Firmware Brute-Force**
The goal was to reach **A13 firmware** to ensure stability for the i7-3770 upgrade. 
* **The Struggle:** Standard modern tools failed. **Ventoy** wouldn't boot the flash utility, **FreeDOS** standalone failed, and **Hiren’s BootCD (PE)** was incompatible with the aging BIOS environment.
* **The Solution:** I engineered a custom bootable ISO that merged the Dell firmware package with a FreeDOS kernel. Even then, the system refused a direct jump from A03 to A13. I performed a staged upgrade: **A03 → A11 → A13**.

### **Phase 2: Hardware Overhaul & SATA Migration**
Once the "brain" was updated, I performed the physical surgery:
* **CPU/RAM:** Swapped the Pentium for an **i7-3770** and replaced 4GB of generic RAM with **16GB Hynix DDR3 (1600MHz PC3-12800U)**.
* **Storage Re-mapping:** To optimize speed, I moved the original **128GB SSD** from the primary SATA port (Port 0) to the Optical Drive’s SATA bay. I then installed a **Samsung 860 EVO 256GB** into **Primary SATA Port 0** for maximum throughput.

### **Phase 3: The LVM "Ghost" Conflict**
Migration via **Rescuezilla** initially failed. Because the new Samsung was a clone of the SPCC 128GB, both drives shared identical **LVM UUIDs**.
* **The Hiccup:** Proxmox’s Logical Volume Manager (LVM) threw errors because it was trying to read two "identical" disks simultaneously. 
* **The Fix:** I physically disconnected the 128GB drive, performed a full **Backup & Restore** (rather than a direct clone) to the Samsung, and only then reconnected the 128GB drive to **wipe it clean** within Proxmox to clear the conflict.

### **Phase 4: Networking & The "Opal Pivot"**
The final hurdle was the **Netgear GS105Ev2** switch, which arrived with **v1.2 firmware**.
* **The Discovery Gap:** The Netgear ProSAFE Plus Utility couldn't find the switch because it was on a different subnet than my workstation.
* **The Pivot:** I accessed my **GL.iNet Opal** gateway (which is in IP Passthrough mode from my AT&T tower). I identified the switch's rogue IP in the Opal's client list.
* **The Manual Jump:** I manually configured my PC with a **Static IP** on the switch's subnet, bypassed the discovery tool, and accessed the Web GUI directly to flash **v1.6 firmware**. I then locked down the management interface with a complex credential policy.

---

## 🛠️ Technical Appendix (The Command Log)

### **1. BIOS & OS Deployment**
| Task | Tool/Command | Result |
| :--- | :--- | :--- |
| **Firmware Flash** | `A13.EXE /s /f /forceit` | **SUCCESS** (After A11 Jump) |
| **Disk Migration** | Rescuezilla (Backup/Restore) | **SUCCESS** (After Disk Isolation) |
| **LVM Management** | `pvremove /dev/sdb` (Wipe) | **SUCCESS** (Cleared UUID Conflict) |

### **2. Networking Configuration**
To reach the management GUI of the "invisible" switch, I moved from DHCP to a temporary static route:
```powershell
# Step 1: Document existing Opal DHCP config
ipconfig /all 

# Step 2: Manually set static to reach Netgear v1.2 Subnet
# IPv4: [Switch-Subnet-IP] | Mask: 255.255.255.0 | GW: 192.168.8.1

# Step 3: Verify path to Switch
ping [Netgear-IP]
