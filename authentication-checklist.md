# Authentication Checklist

## 1. Purpose

This checklist supports review of authentication design for applications, platforms, administrative interfaces, APIs, and infrastructure services.

Authentication weaknesses often create systemic exposure because they affect the trust boundary between users, services, devices, and administrative functions.

## 2. Checklist

| Item | Status | Evidence / Notes |
|---|---|---|
| Authentication requirements are documented. | Yes / No / Partial / N/A |  |
| MFA is enforced for privileged accounts. | Yes / No / Partial / N/A |  |
| MFA is considered for standard users based on risk. | Yes / No / Partial / N/A |  |
| Default credentials are disabled or changed before production use. | Yes / No / Partial / N/A |  |
| Password policy or equivalent authentication control is defined. | Yes / No / Partial / N/A |  |
| Account lockout, throttling, or abuse controls exist. | Yes / No / Partial / N/A |  |
| Authentication events are logged. | Yes / No / Partial / N/A |  |
| Failed login attempts are monitored for abnormal patterns. | Yes / No / Partial / N/A |  |
| Session timeout is defined based on risk. | Yes / No / Partial / N/A |  |
| Session tokens are protected from disclosure and reuse. | Yes / No / Partial / N/A |  |
| Password reset or recovery flow is protected. | Yes / No / Partial / N/A |  |
| Service accounts are identified and governed. | Yes / No / Partial / N/A |  |
| Machine-to-machine authentication is explicitly designed. | Yes / No / Partial / N/A |  |
| Administrative access requires stronger authentication than standard access. | Yes / No / Partial / N/A |  |
| Authentication secrets are not stored in source code or configuration files. | Yes / No / Partial / N/A |  |

## 3. Review Questions

- What identities are allowed to authenticate?
- Which authentication methods are supported?
- Which accounts are privileged?
- What happens after repeated failed authentication attempts?
- How are authentication secrets stored and rotated?
- How is authentication monitored?
- How is emergency access handled?

## 4. Typical Risks

| Risk | Example Cause |
|---|---|
| Account compromise | Weak password, missing MFA, credential reuse |
| Privilege abuse | Shared admin accounts, unmanaged emergency access |
| Service compromise | Hardcoded secrets, unmanaged service credentials |
| Session hijacking | Weak session handling, exposed tokens |
| Monitoring gap | Authentication events not logged or reviewed |

## 5. Output

The output of this review should be:

- accepted controls;
- open risks;
- remediation actions;
- unresolved assumptions;
- evidence links.
