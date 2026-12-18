# iam-mock-user-access-review
Mock Quarterly User Access Review (UAR) identifying orphaned accounts, privilege creep, excessive permissions, and SoD conflicts.
# Quarterly User Access Review (UAR) — IAM Analyst Portfolio Project

## Objective
Conducted a mock User Access Review (UAR) across 8 enterprise accounts (`mock_access_review.csv`) to detect orphaned accounts, privilege creep, excessive permissions, shared admin logins, and Separation of Duties (SoD) conflicts.

## Summary of Findings

| Employee ID | Account | Issue Type | Risk Level |
| :--- | :--- | :--- | :--- |
| EMP-105 | Karan Gill | Orphaned Leaver Account (Active Post-Termination) | **Critical** |
| EMP-107 | Neha Joshi | Separation of Duties (SoD) Conflict | **Critical** |
| EMP-102 | Priya Verma | Mover / Privilege Creep (`ERP Admin`) | **High** |
| EMP-106 | Shared-IT01 | Shared Privileged Admin Account | **High** |
| EMP-103 | Rohit Kumar | Excessive Access (`Payroll Viewer`) | **Medium** |

## Analyst Remediation Report (Issue → Risk → Recommendation)

### 1. Terminated Employee with Active Account (`EMP-105` — Karan Gill)
* **Issue:** Account status remained `Active` two months after employee offboarding.
* **Risk:** Critical — Unauthorized access, data exfiltration, and audit failure.
* **Recommendation:** Immediately disable the account in Entra ID / Active Directory, revoke all active refresh tokens/sessions, and audit the HR-to-IT Leaver ticketing workflow to fix the missed offboarding trigger.

### 2. Separation of Duties (SoD) Conflict (`EMP-107` — Neha Joshi)
* **Issue:** Single user holds both vendor creation (`ERP Read/Write`) and `Vendor Approval` rights.
* **Risk:** Critical — Fraud risk allowing one individual to create a fictitious vendor and approve payouts.
* **Recommendation:** Decouple creation and approval permissions into separate RBAC roles assigned to different individuals.

### 3. Privilege Creep / Stale Mover Access (`EMP-102` — Priya Verma)
* **Issue:** Following a department transfer from Finance to HR, the user retained `ERP Admin` privileges.
* **Risk:** High — Violates the Principle of Least Privilege; allows unauthorized financial modifications.
* **Recommendation:** Revoke `ERP Admin` immediately and implement automated role-based revocation checks during internal Mover transfers.

### 4. Shared Administrative Account (`EMP-106` — Shared-IT01)
* **Issue:** Multiple IT staff share a single `Domain Admin` / `Server RDP` account without individual attribution.
* **Risk:** High — No audit trail; impossible to trace configuration changes or incidents to a specific user.
* **Recommendation:** Decommission the shared login, assign individual named privileged accounts, and enforce Just-in-Time (JIT) access or PAM vaulting.

### 5. Excessive Permissions (`EMP-103` — Rohit Kumar)
* **Issue:** Sales Representative holds `Payroll Viewer` access unrelated to job function.
* **Risk:** Medium — Unnecessary exposure of sensitive employee compensation data.
* **Recommendation:** Remove `Payroll Viewer` entitlement and align access strictly with the Sales role baseline.

## Outcome
Remediating these 5 findings aligns the environment with **Least Privilege**, **RBAC**, and **SOX/ISO-style access governance controls**.
