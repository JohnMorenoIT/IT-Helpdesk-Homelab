# Lab 5: Microsoft Entra ID — User Provisioning, MFA Triage & RBAC

## Objective & Environment
Extended my on-premises Active Directory lab into cloud identity management using **Microsoft Entra ID**, practicing core Tier 1/Tier 2 Help Desk workflows for user onboarding, group access, multifactor authentication (MFA) recovery, and least-privilege role delegation.

* **Platform:** Microsoft Entra admin center (`entra.microsoft.com`, Entra ID Free tenant)
* **Tools Used:** Entra ID Users, Properties, Security Groups, Authentication Methods, Assigned Roles (RBAC)

---

## Step-by-Step Procedure

### 1. User Provisioning: Create Internal User & Populate Attributes
1. Signed into the **Microsoft Entra admin center** and navigated to **Entra ID → Users → New user → Create new user**.
2. Configured **Identity** settings for test user `Mark Test` (User Principal Name, Mail nickname, auto-generated password, and Account enabled).
3. Selected **Next: Properties** to populate **Job title** and **Department** metadata under **Job information**, then verified creation via **Review + create**.

### 2. Security Group Management: Create & Assign Membership
1. Navigated to **Entra ID → Groups → New group** and created a **Security** group (`HelpDesk_Test`) with **Assigned** membership.
2. Added `Mark Test` as a group member to mirror role-based resource and application access patterns used in enterprise environments.

### 3. MFA & Session Triage: Authentication Methods Recovery
1. Opened **Users → Mark Test → Authentication methods** to simulate a common Help Desk ticket (lost/replaced phone or locked-out MFA token).
2. Reviewed **Require re-register multifactor authentication** and **Revoke MFA sessions** workflows to force clean MFA re-enrollment without deleting the user account.

### 4. Least-Privilege Access (RBAC): Scoped Role Delegation
1. Opened **Users → Mark Test → Assigned roles** (and **Entra ID → Roles & admins**) to review built-in least-privilege administrative roles.
2. Verified scoped delegation options such as **Helpdesk Administrator** and **User Administrator** as secure alternatives to granting **Global Administrator**.

---

## Verification Screenshots


### 1. User Profile & Properties (`Mark Test`)
![User Profile & Properties ('Mark Test')](screenshots/01_Entra_User_Create.png)

### 2. Security Group Membership
![Security Group Membership](screenshots/02_Entra_Add_Group_Member.png)

### 3. Authentication Methods & MFA Triage
![Authentication Methods & MFA Triage](screenshots/03_Entra_MFA_Revoke_Reregister.png)

### 4. Assigned Roles & Least-Privilege RBAC
![Assigned Roles & Least-Privilege RBAC](screenshots/04_Entra_Add_Helpdesk_Role.png)
