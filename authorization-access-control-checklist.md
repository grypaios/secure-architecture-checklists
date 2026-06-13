# Authorization and Access Control Checklist

## 1. Purpose

This checklist supports review of authorization, role design, privilege management, and access control enforcement.

Authentication confirms identity. Authorization determines what that identity may do. A system can have strong authentication and still fail if authorization logic is unclear, inconsistent, or excessive.

## 2. Checklist

| Item | Status | Evidence / Notes |
|---|---|---|
| Roles and permissions are documented. | Yes / No / Partial / N/A |  |
| Access is based on least privilege. | Yes / No / Partial / N/A |  |
| Administrative privileges are separated from standard user access. | Yes / No / Partial / N/A |  |
| Access to sensitive data is restricted by business need. | Yes / No / Partial / N/A |  |
| Authorization is enforced server-side. | Yes / No / Partial / N/A |  |
| Horizontal privilege escalation has been considered. | Yes / No / Partial / N/A |  |
| Vertical privilege escalation has been considered. | Yes / No / Partial / N/A |  |
| Access changes follow an approved process. | Yes / No / Partial / N/A |  |
| Access reviews are performed periodically. | Yes / No / Partial / N/A |  |
| Joiner-mover-leaver events are integrated into access management. | Yes / No / Partial / N/A |  |
| Emergency access is logged and reviewed. | Yes / No / Partial / N/A |  |
| Privileged actions are auditable. | Yes / No / Partial / N/A |  |
| Segregation of duties is considered for critical actions. | Yes / No / Partial / N/A |  |
| API permissions are scoped and validated. | Yes / No / Partial / N/A |  |
| Access exceptions are documented and time-bound. | Yes / No / Partial / N/A |  |

## 3. Review Questions

- Who can access what?
- Why is each privileged role necessary?
- Which actions can change data, configuration, users, or security settings?
- Are access decisions enforced centrally or inconsistently across components?
- How are access exceptions approved and reviewed?
- Can one compromised user account cause systemic impact?

## 4. Typical Risks

| Risk | Example Cause |
|---|---|
| Excessive privilege | Broad roles or unmanaged admin access |
| Broken access control | Client-side checks or missing server-side validation |
| Insider misuse | Lack of review, logging, or segregation of duties |
| Dormant access | Delayed removal after role change or departure |
| Uncontrolled exceptions | Permanent access granted for temporary reasons |

## 5. Output

Document:

- role model;
- privileged permissions;
- access review cadence;
- exceptions;
- open remediation actions.
