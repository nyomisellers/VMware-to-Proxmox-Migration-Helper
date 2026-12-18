# VMware to Proxmox VE Migration Helper

[![License: MIT](https://shields.io)](https://github.com/nyomisellers/VMware-to-Proxmox-Migration-Helper/blob/main/LICENSE.txt)
[![Platform](https://shields.io)](https://github.com/nyomisellers/VMware-to-Proxmox-Migration-Helper)
[![GitHub release](https://shields.io)](https://github.com/nyomisellers/VMware-to-Proxmox-Migration-Helper/releases)

Open-source PowerShell & Bash automation toolkit designed to eliminate common headaches when migrating virtual machines from **VMware ESXi / vSphere** to **Proxmox VE**.

👉 **[Download Latest Release (.msi / .exe) here](https://github.com/nyomisellers/VMware-to-Proxmox-Migration-Helper/releases)**

---

## 🐛 What Migration Problems Does This Solve?
* **Lost Static IP & DNS Settings:** Windows resets network settings when changing from VMXNET3 to VirtIO NICs. Our script automatically exports your IP/Gateway/DNS config before migration.
* **Boot Loop / INACCESSIBLE_BOOT_DEVICE:** Verifies whether Red Hat VirtIO storage drivers (`viostor`) and BitLocker status are safe before you convert and switch disk controllers.
* **Repetitive Proxmox CLI Disk Imports:** Simplifies importing `.vmdk`, `.qcow2`, and `.raw` images into Proxmox storage pools (`local-lvm`, ZFS, Ceph, NFS).

## 📦 What's Included
* **`Invoke-WindowsVMPrep.ps1`** — PowerShell pre-migration check and network backup script for Windows guest VMs.
* **`import-proxmox-disk.sh`** — Bash wrapper for Proxmox VE hosts (`qm importdisk`) with validation checks.
* **`VMware-to-Proxmox-Helper-v1.0.0.msi` / `.exe`** — Packaged Windows helper utility available in [Releases](https://github.com/nyomisellers/VMware-to-Proxmox-Migration-Helper/releases).

## 🚀 Quick Start

### Step 1: Prepare the Windows VM (Before Migration)
Run PowerShell as Administrator inside the VMware Windows guest:
```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
.\Invoke-WindowsVMPrep.ps1
```

### Step 2: Import Disk on Proxmox VE Host
Copy your `.vmdk` or `.qcow2` image to Proxmox and run:
```bash
chmod +x import-proxmox-disk.sh
./import-proxmox-disk.sh 105 /var/lib/vz/images/vm-disk.vmdk local-lvm qcow2
```

## ⚠️ Disclaimer
*This is an independent open-source community toolkit and is not affiliated with Broadcom Inc. (VMware) or Proxmox Server Solutions GmbH.*
