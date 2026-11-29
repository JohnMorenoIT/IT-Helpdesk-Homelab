# Lab 1: Windows Server 2025 Active Directory Domain, DNS & DHCP

## Objective & Environment
Built an isolated client–server Active Directory lab in Oracle VirtualBox to practice domain controller promotion, DNS/DHCP administration, workstation domain-join workflows, and Tier 1 troubleshooting.

* **Hypervisor:** Oracle VirtualBox 7.2.22 (Host: Windows 11, AMD Ryzen 7 5800U, 16 GB RAM)
* **Domain Controller (`DC01`):** Windows Server 2025 Standard Evaluation (Desktop Experience) — 4 GB RAM, 2 vCPUs, 50 GB VDI
  * Adapter 1: NAT (internet updates)
  * Adapter 2: Internal Network `LabNet` (Static IP: `192.168.50.10/24`, DNS: `192.168.50.10`)
* **Client Workstation (`WIN11-01`):** Windows 11 Enterprise Evaluation — 4 GB RAM, 2 vCPUs, 64 GB VDI, UEFI + Secure Boot + TPM 2.0
  * Adapter 1: Internal Network `LabNet` (DHCP-assigned IP: `192.168.50.100`)
* **Active Directory Domain:** `lab.local` (NetBIOS: `LAB`)

---

## Step-by-Step Procedure

### 1. Provision `DC01` & Configure Networking
1. Created `DC01` in VirtualBox Expert mode with NAT (Adapter 1) and an isolated Internal Network `LabNet` (Adapter 2).
2. Installed Windows Server 2025 Standard Evaluation (Desktop Experience) and installed VirtualBox Guest Additions for display scaling and clipboard integration.
3. Renamed the `LabNet` interface in `ncpa.cpl` and assigned a static IPv4 address (`192.168.50.10`, subnet `255.255.255.0`, preferred DNS `192.168.50.10`).
4. Renamed the server to `DC01` and rebooted.

### 2. Promote `DC01` to Domain Controller & Configure DNS
1. Installed the **Active Directory Domain Services (AD DS)** and **DNS** roles via Server Manager.
2. Promoted `DC01` to a Domain Controller in a new forest (`lab.local`) and verified AD DS and DNS health in Server Manager.

### 3. Install & Configure DHCP (`LabNet-Clients`)
1. Installed the **DHCP Server** role and authorized it in Active Directory.
2. Created and activated an IPv4 scope (`LabNet-Clients`: `192.168.50.100` – `192.168.50.150`, `/24`), configured with `lab.local` and DNS server `192.168.50.10`.

### 4. Provision `WIN11-01` & Join `lab.local`
1. Created `WIN11-01` with UEFI, Secure Boot, TPM 2.0, and Adapter 1 attached to `LabNet`.
2. Completed Windows 11 Enterprise setup with a local admin account (`LocalAdmin`).
3. Verified DHCP lease, connectivity, and name resolution from Command Prompt:
   * `ipconfig /all` → confirmed IP `192.168.50.100`, DHCP `192.168.50.10`, DNS `192.168.50.10`
   * `ping 192.168.50.10` → 0% packet loss
   * `nslookup lab.local` → resolved to `192.168.50.10`
4. Renamed the workstation to `WIN11-01` and joined `lab.local` via `sysdm.cpl`, then rebooted and verified with `systeminfo | findstr /B /C:"Host Name" /C:"Domain"`.

---

## Verification Screenshots
*(Upload these three screenshots into a `screenshots/` folder inside this lab directory on GitHub)*

* `screenshots/01-dc01-network.png` — `hostname` (`DC01`) and `ipconfig` confirming static IP `192.168.50.10` on `LabNet`.
* `screenshots/02-dc01-adds-dhcp.png` — Active Directory Users and Computers (`lab.local`) alongside the active `LabNet-Clients` DHCP scope.
* `screenshots/03-win11-domain-join.png` — Side-by-side view of `DC01` and `WIN11-01` confirming `Host Name: WIN11-01` and `Domain: lab.local`.

---

## Troubleshooting Log ("What Broke & How I Fixed It")

1. **Missing Adapter 2 Tab in VirtualBox Settings**
   * **Symptom:** Only Adapter 1 appeared under VM Network Settings.
   * **Root Cause:** VirtualBox 7.2 defaults to Basic mode, which hides secondary network adapters.
   * **Fix:** Switched the Settings window to **Expert** mode to expose and configure Adapter 2 on `LabNet`.

2. **Non-Bootable Windows Server ISO (`SERVER_LOF_PACKAGES_OEM.iso`)**
   * **Symptom:** `DC01` failed to boot with *"missing operating system or misconfigured boot order"*.
   * **Root Cause:** The downloaded file was Microsoft's Languages and Optional Features (FOD) companion ISO rather than the bootable OS installer.
   * **Fix:** Downloaded `SERVER_EVAL_x64FRE_en-us.iso`, mounted it to SATA Port 1, and booted cleanly.

3. **Error `0xc000035a` & Black Screen on `DC01` Boot**
   * **Symptom:** `DC01` threw `0xc000035a` (*"your PC doesn't have a 64-bit processor"*) and hung on a black screen.
   * **Root Cause:** Display/EFI and virtualization passthrough settings needed alignment for Windows Server 2025.
   * **Fix:** Set 64-bit OS version, `VBoxSVGA` with 128 MB video memory (3D Acceleration disabled), Hyper-V paravirtualization, and standard BIOS mode.

4. **VirtualBox Guest Additions ISO Not Visible**
   * **Symptom:** `VBoxWindowsAdditions.exe` did not appear in File Explorer after clicking *Insert Guest Additions CD Image*.
   * **Root Cause:** The Windows Server installation ISO was still locked in the virtual optical drive.
   * **Fix:** Removed the OS ISO via **Devices → Optical Drives → Remove disk from virtual drive**, then inserted Guest Additions and ran `VBoxWindowsAdditions.exe`.

5. **Windows 11 System Requirements Gate (TPM 2.0 & Secure Boot)**
   * **Symptom:** Windows 11 Setup blocked installation due to missing TPM 2.0 and Secure Boot.
   * **Root Cause:** Virtual TPM and Secure Boot were disabled by default on the new VM.
   * **Fix:** Enabled **EFI**, **Secure Boot**, and **TPM v2.0** under `WIN11-01` **Settings → System → Motherboard**.
