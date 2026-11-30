# Lab 2: Active Directory OUs, User Lifecycle & Group Policy (GPO)

## Objective & Environment
Configured an enterprise-style Active Directory Organizational Unit (OU) structure, role-based security groups, account lockout policy, and automated network drive mapping via Group Policy on the `lab.local` domain.

* **Domain Controller (`DC01`):** Windows Server 2025 Standard Evaluation (`lab.local`, `192.168.50.10`)
* **Client Workstation (`WIN11-01`):** Windows 11 Enterprise Evaluation (domain-joined to `lab.local`)
* **Tools Used:** Active Directory Users and Computers (ADUC), Group Policy Management Console (`gpmc.msc`), Windows File & Share Permissions, `gpupdate /force`, `gpresult /r`

---

## Step-by-Step Procedure

### 1. Build Organizational Units (OUs) & Security Groups
1. Opened **Active Directory Users and Computers** on `DC01` and created a top-level `_Corp` OU under `lab.local`.
2. Created `Departments` (`IT` and `Sales` sub-OUs) and `Workstations` under `_Corp`.
3. Moved `WIN11-01` from the default `Computers` container into `_Corp → Workstations`.
4. Created Global Security Groups: `GG_IT_Support` (in `IT`) and `GG_Sales_Team` (in `Sales`).

### 2. Provision Test User Accounts & Simulate Account Lockout
1. Created test user accounts `Sarah Jenkins` (`sjenkins@lab.local` in `Sales`, member of `GG_Sales_Team`) and `Marcus Chen` (`mchen@lab.local` in `IT`, member of `GG_IT_Support`).
2. Configured **Default Domain Policy** → **Account Lockout Policy** with an **Account lockout threshold** of **5 invalid logon attempts** (30-minute lockout duration and reset counter) and ran `gpupdate /force`.
3. Signed into `WIN11-01` as `LAB\sjenkins` to verify domain profile creation, then signed out and intentionally entered 5 invalid passwords to trigger a domain account lockout.
4. Resolved the lockout from `DC01` in ADUC (**Sarah Jenkins → Properties → Account → Unlock account**) and verified successful re-login on `WIN11-01`.

### 3. Configure Shared Folder & Mapped-Drive GPO (`Map Sales Drive`)
1. Created `C:\Shares\SalesDocs` on `DC01` and configured both **Share Permissions** (`GG_Sales_Team`: Full Control; removed `Everyone`) and **NTFS Security Permissions** (`GG_Sales_Team`: Modify).
2. In **Group Policy Management**, created and linked a new GPO named **`Map Sales Drive`** to `_Corp → Departments → Sales`.
3. Edited **User Configuration → Preferences → Windows Settings → Drive Maps** to map `\\DC01\SalesDocs` to drive letter **`S:`** (`Sales Shared Drive`, Action: `Update`).
4. On `WIN11-01` (logged in as `sjenkins`), ran `gpupdate /force` and `gpresult /r`, confirming `Map Sales Drive` applied and `Sales Shared Drive (S:)` mounted in File Explorer.

---

## Verification Screenshots
*(Upload these three screenshots into `lab-02-ad-users-gpo/screenshots/` on GitHub)*

* `screenshots/01-aduc-ous-users.png` — ADUC showing `_Corp` OU hierarchy, `GG_Sales_Team`, and `Sarah Jenkins`.
* `screenshots/02-aduc-account-unlock.png` — `Sarah Jenkins` Account Properties showing active domain lockout state prior to unlock.
* `screenshots/03-gpo-mapped-drive.png` — `WIN11-01` showing `gpresult /r` (`Map Sales Drive` applied, `GG_Sales_Team` membership) alongside `Sales Shared Drive (S:)` in File Explorer.

---

## Troubleshooting & Notes

1. **Windows 11 Brute-Force Throttle During Lockout Testing**
   * **Observation:** After repeated wrong passwords, Windows 11 displayed *"Invalid credentials, delaying next attempt..."* before reaching the 5-attempt AD lockout threshold.
   * **Takeaway:** Pausing 3–5 seconds between attempts allows the local credential throttle to clear so the domain Account Lockout Policy triggers cleanly and can be verified in ADUC.
