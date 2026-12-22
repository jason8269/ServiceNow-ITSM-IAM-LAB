# ServiceNow ITSM & Access Administration Lab

## Overview
This lab simulates an enterprise Help Desk and Identity & Access Management (IAM) workflow in a ServiceNow Personal Developer Instance (PDI), focusing on Role-Based Access Control (RBAC), privileged access governance, and auditable ticket resolution.

## Lab Environment & Configuration
* **User Provisioning (`sys_user`):** Created a named IAM Analyst account (`Jason`) and test end-user account (`mark bill`) with initial password reset controls.
* **RBAC & Privileged Groups:** Assigned `itil` fulfiller roles and configured the `pam_vault_admins` security group to separate privileged access tasks from standard IT support.

## Incident Walkthrough (`INC0010001`)
| Field | Value |
| :--- | :--- |
| **Ticket Number** | `INC0010001` |
| **Caller** | `mark bill` |
| **Channel / Category** | Email / Inquiry |
| **Priority** | 4 - Low (Impact: 3 - Low, Urgency: 3 - Low) |
| **Assignment Group** | `pam_vault_admins` |
| **Assigned To** | `Jason` |
| **State** | Resolved |

### Workflow Steps
1. **Intake & Routing:** Logged an email request for temporary local administrator privileges needed for onboarding workstation setup and routed it to `pam_vault_admins`.
2. **Least-Privilege Verification:** Verified manager approval before granting elevated access, documenting the justification directly in the ticket record to maintain an audit trail.
3. **Resolution:** Completed the temporary access workflow and moved `INC0010001` to **Resolved**.

## Skills Demonstrated
* Principle of Least Privilege (PoLP) and approval verification for elevated access
* ServiceNow user administration (`sys_user`), group management, and `itil` RBAC
* Structured ITSM ticket documentation for audit readiness

## Lab Evidence
### Privileged Access Request Triage & Resolution (`INC0010001`)
<img width="1290" height="794" alt="ServiceNow Incident INC0010001" src="https://github.com/user-attachments/assets/ae53fda7-d3f4-45a5-9388-de332a766122" />