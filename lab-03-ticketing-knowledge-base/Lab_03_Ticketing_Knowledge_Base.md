# Lab 3: IT Help Desk Ticketing Queue & Knowledge Base SOPs

## Objective & Environment
Configured a live IT Help Desk ticketing workflow in **Spiceworks Cloud Help Desk** (`moreno-it-lab.on.spiceworks.com`), triaged and resolved simulated Tier 1 incidents with separate public user replies and internal technical notes, practiced Tier 2 escalation handoffs, and authored standardized Knowledge Base (KB) Standard Operating Procedures (SOPs).

* **Ticketing Platform:** Spiceworks Cloud Help Desk (Core Plan)
* **Categories Configured:** `Account & Password`, `Network & VPN`, `Hardware & Printers`, `Software & M365`
* **Scope:** 5 simulated Tier 1 tickets (4 resolved/closed with SLA-tracked response and close times; 1 escalated to Tier 2 Network Engineering) + 3 Tier 1 Knowledge Base SOPs

---

## Ticket Queue Summary

| ID | Summary | Priority | Category | Status | Resolution / Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#3** | Account locked out on WIN11-01 (Sarah Jenkins) | High | Account & Password | Closed | Verified identity; unlocked `sjenkins` in ADUC on `DC01`; confirmed sign-in on `WIN11-01`. |
| **#4** | Missing Sales Shared Drive (`S:`) after login | Medium | Network & VPN | Closed | Confirmed `GG_Sales_Team` membership; ran `gpupdate /force` and `gpresult /r`; verified `S:` mounted. |
| **#5** | Thermal receipt printer stalling and printing blank labels | Medium | Hardware & Printers | Closed | Cleared Print Spooler (`net stop spooler` / `net start spooler`), verified driver, printed test label. |
| **#6** | Outlook desktop app not syncing shared mailbox | Low | Software & M365 | Closed | Verified M365 connectivity, rebuilt Outlook mail profile, confirmed shared mailbox sync. |
| **#7** | VPN connected but unable to reach internal file server | High | Network & VPN | Open | Ran `ipconfig /flushdns`, `nslookup`, and `ping`; documented diagnostics and escalated routing check to Tier 2. |

---

## Tier 1 Knowledge Base SOPs

### SOP-01: Active Directory Account Lockout Triage & Unlock
* **Trigger:** User sees *"The referenced account is currently locked out and may not be logged on to"* when signing in.
* **Procedure:**
  1. **Verify Identity:** Confirm the caller's full name, username, and department before making any account changes.
  2. **Check ADUC on `DC01`:** Open **Active Directory Users and Computers**, locate the user under `_Corp → Departments`, and open **Properties → Account**.
  3. **Confirm & Unlock:** Verify the *"This account is currently locked out"* notice, check **Unlock account**, and click **Apply → OK**.
  4. **Check for Repeat Lockouts:** Ask if the user recently changed their password and still has an old password saved on a mobile device, mapped drive, or browser.
  5. **Verify & Document:** Confirm the user can sign in cleanly, then close the ticket with both a public confirmation and an internal note.

### SOP-02: Missing Mapped Network Drive (`S:`) Troubleshooting
* **Trigger:** Domain user logs in and expected department drive (`\\DC01\SalesDocs`) is missing in File Explorer.
* **Procedure:**
  1. **Verify Network & Domain Connectivity:** On the workstation, run `ipconfig /all` and `ping DC01` (or `192.168.50.10`) to confirm the PC is on `LabNet` and using the domain DNS server.
  2. **Verify Security Group Membership:** In ADUC, confirm the user is a member of the required group (e.g., `GG_Sales_Team`).
  3. **Force Group Policy Refresh:** Run `gpupdate /force` in Command Prompt, then run `gpresult /r` to verify `Map Sales Drive` appears under *Applied Group Policy Objects*.
  4. **Refresh Session:** If the drive still does not appear, have the user sign out and sign back in so User Preferences Drive Maps execute at logon.

### SOP-03: Stalled Print Queue & Thermal Printer Reset
* **Trigger:** Print jobs are stuck in the queue or a thermal/receipt printer outputs blank labels.
* **Procedure:**
  1. **Check Physical & Connection Status:** Confirm power, USB/Ethernet cabling, and that media/thermal ribbon are loaded with the printable side facing the printhead.
  2. **Restart Print Spooler & Clear Queue:** Open an elevated Command Prompt and run:
     * `net stop spooler`
     * Delete stuck files in `C:\Windows\System32\spool\PRINTERS`
     * `net start spooler`
  3. **Verify Driver & Print Test Page:** Open **Printers & scanners → Printer properties**, confirm the correct vendor driver is selected, and click **Print Test Page**.

---

## Verification Screenshots
*(Upload these two screenshots into `lab-03-ticketing-knowledge-base/screenshots/` on GitHub)*

* `screenshots/01-spiceworks-ticket-queue.png` — Spiceworks `All Tickets` view showing IDs #3–#7, Priorities, Categories, Statuses, Response Time, and Close Time.
* `screenshots/02-ticket-resolution-notes.png` — Ticket #3 showing user-facing **Public comment** alongside technical **Internal note**.
