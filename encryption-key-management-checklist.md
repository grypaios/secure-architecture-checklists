# Encryption and Key Management Checklist

## 1. Purpose

This checklist supports review of encryption, cryptographic key management, certificate handling, and secret protection.

Encryption is only as strong as its key lifecycle. A system may use strong algorithms but remain exposed if keys are poorly generated, stored, rotated, distributed, revoked, or destroyed.

## 2. Checklist

| Item | Status | Evidence / Notes |
|---|---|---|
| Data requiring encryption is identified. | Yes / No / Partial / N/A |  |
| Encryption in transit is defined for relevant communication paths. | Yes / No / Partial / N/A |  |
| Encryption at rest is defined for sensitive data stores. | Yes / No / Partial / N/A |  |
| Approved cryptographic algorithms and protocols are documented. | Yes / No / Partial / N/A |  |
| Deprecated protocols and weak algorithms are disabled. | Yes / No / Partial / N/A |  |
| Key generation process is defined. | Yes / No / Partial / N/A |  |
| Key storage location is protected. | Yes / No / Partial / N/A |  |
| Key access is restricted and logged. | Yes / No / Partial / N/A |  |
| Key rotation process is documented. | Yes / No / Partial / N/A |  |
| Key revocation or retirement process is documented. | Yes / No / Partial / N/A |  |
| Key destruction process is documented where applicable. | Yes / No / Partial / N/A |  |
| Certificate expiry is monitored. | Yes / No / Partial / N/A |  |
| Secrets are not stored in source code. | Yes / No / Partial / N/A |  |
| Backup and recovery of keys is considered. | Yes / No / Partial / N/A |  |
| Emergency key compromise process is defined. | Yes / No / Partial / N/A |  |

## 3. Key Lifecycle Review

| Lifecycle Phase | Review Question |
|---|---|
| Generation | How are keys generated and with what entropy source? |
| Distribution | How are keys or certificates delivered securely? |
| Storage | Where are keys stored and who can access them? |
| Use | Which systems, services, or users can use the keys? |
| Rotation | How often are keys rotated and what triggers emergency rotation? |
| Revocation | How are compromised or retired keys invalidated? |
| Destruction | How are keys destroyed when no longer needed? |
| Audit | How is key usage logged and reviewed? |

## 4. Typical Risks

| Risk | Example Cause |
|---|---|
| Key disclosure | Keys stored in code, files, tickets, or shared locations |
| Weak encryption | Legacy protocols or insecure algorithms |
| Operational outage | Certificate expiry or lost keys |
| Uncontrolled access | Too many administrators can read or export keys |
| Poor recovery | Keys not backed up or recovery process untested |

## 5. Output

Document:

- encryption scope;
- key owners;
- storage approach;
- rotation policy;
- certificate monitoring;
- compromise response;
- open risks.
