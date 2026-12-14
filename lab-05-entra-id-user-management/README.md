# Lab 05: Microsoft Entra ID — User, Group, MFA & RBAC Management

## Objective
Extend my on-premises Active Directory lab into cloud identity management using **Microsoft Entra ID** (`entra.microsoft.com`), practicing core Tier 1/Tier 2 Help Desk workflows.

## Tasks Completed
1. **User Provisioning:** Created a new internal user (`Mark Test`) in Microsoft Entra ID with UPN, auto-generated password, Job Title, and Department attributes.
2. **Security Group Management:** Created a Security Group and assigned the test user as a member for role-based resource access.
3. **MFA & Session Triage:** Inspected **Authentication methods** to practice Help Desk MFA workflows (**Require re-register multifactor authentication** and **Revoke MFA sessions** for lost/replaced phones).
4. **Least-Privilege Access (RBAC):** Reviewed **Assigned roles** to understand scoped administrative delegation (e.g., Helpdesk Administrator / User Administrator) rather than granting Global Admin.

## Verification Screenshots
- `images/01-user-created.png` — User profile and Job/Department properties
- `images/02-security-group.png` — Security group membership
- `images/03-mfa-triage.png` — Authentication methods and MFA reset options
- `images/04-rbac-roles.png` — Assigned roles view
