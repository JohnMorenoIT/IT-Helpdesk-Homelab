# Lab 4: Windows 11 OS Troubleshooting, Event Viewer Triage & WinRE Recovery

## Objective & Environment
Performed hands-on Windows 11 OS diagnostics, log triage, system file integrity checks, Safe Mode verification, and an offline WinRE local-administrator recovery on a domain-joined workstation.

* **Workstation (`WIN11-01`):** Windows 11 Enterprise Evaluation (domain-joined to `lab.local` in VirtualBox 7.2.22)
* **Tools Used:** Windows Recovery Environment (WinRE), `regedit` (offline `SAM` hive), Event Viewer (`eventvwr.msc`), `eventcreate`, `DISM`, `sfc /scannow`, `services.msc`, `msconfig`, `shutdown /r /f /t 0`

---

## Step-by-Step Procedure

### 1. Prerequisite Recovery: Restore Local Admin Access via WinRE & Offline SAM
1. **Symptom:** Only a standard user session was available on `WIN11-01`; the built-in `Administrator` account was disabled by default (with no default password), blocking elevated commands (`DISM`, `sfc /scannow`, `eventcreate`).
2. **Safe Mode Blocker:** Attempting **Shift + Restart → Troubleshoot → Advanced options → Startup Settings → Restart** (`4` / `F4`) failed three times due to VirtualBox console key-interception / fast-boot timing.
3. **Offline Registry Recovery:**
   * Booted into **WinRE Command Prompt** (**Troubleshoot → Advanced options → Command Prompt**) and located the Windows volume.
   * Loaded the offline `SAM` hive:
     ```cmd
     reg load HKLM\OFFLINE D:\Windows\System32\config\SAM
     ```
   * Opened `regedit`, navigated to `HKEY_LOCAL_MACHINE\OFFLINE\SAM\Domains\Account\Users\000001F4`, and edited binary value `F` (row `0038`) from `11` (disabled) to `10` (enabled).
   * Unloaded the hive and rebooted:
     ```cmd
     reg unload HKLM\OFFLINE
     wpeutil reboot
     ```
4. Signed into `Administrator`, granted local admin rights to the primary user (`net localgroup Administrators <username> /add`), and captured a clean VirtualBox snapshot.

### 2. Event Viewer Error Simulation & Log Triage
1. Opened an elevated Command Prompt (**Run as administrator**) and generated a simulated application crash event:
   ```cmd
   eventcreate /ID 101 /L APPLICATION /T ERROR /SO "LabTestApp" /D "Simulated app crash for Tier 1 log triage"
   ```
2. Launched **Event Viewer** (`eventvwr.msc`), opened **Windows Logs → Application**, and applied **Filter Current Log** for **Error / Critical** events (isolating Event ID `101`, source `LabTestApp`) to verify timestamp, source, and error payload.

### 3. OS Image & System File Integrity (`DISM` & `sfc /scannow`)
1. Verified Windows component store health and system file integrity from an elevated Command Prompt:
   ```cmd
   DISM /Online /Cleanup-Image /CheckHealth
   sfc /scannow
   ```
2. Opened `services.msc` to review core Windows services, startup types (**Automatic** vs. **Manual**), and running status.

### 4. Safe Mode Verification & Multi-Session Reboot Handling
1. Opened `msconfig` (**Boot** tab) and enabled **Safe boot (Minimal)**.
2. **Multi-Session Blocker:** Standard restart was blocked because both `Administrator` and `sjenkins` had active concurrent sessions. Forced a clean reboot via elevated Command Prompt:
   ```cmd
   shutdown /r /f /t 0
   ```
3. Verified the **Safe Mode** desktop, opened `msconfig`, unchecked **Safe boot**, and rebooted back to the normal Windows 11 desktop.

---

## Verification Screenshots
*(Upload screenshots into `lab-04-win11-os-troubleshooting/screenshots/` on GitHub)*

* `screenshots/01-hive-admin-settings.png` — WinRE Command Prompt and offline `SAM` registry edit (`000001F4` binary value `F` updated to `10`).
* `screenshots/02-event-viewer-error.png` — Event Viewer displaying the filtered `LabTestApp` Event ID `101` error log.
* `screenshots/03-sfc-dism-repair.png` — Elevated Command Prompt showing `DISM` and `sfc /scannow` completion.
* `screenshots/04-safe-mode-boot.png` — `WIN11-01` booted into Safe Mode prior to returning to normal startup.
