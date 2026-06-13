# Threat Model Review Template

## 1. Purpose

This template supports lightweight threat modelling for systems, applications, services, or architectural changes.

The goal is not to create a theoretical document. The goal is to identify credible threat scenarios early enough to influence design decisions.

## 2. System Overview

| Field | Details |
|---|---|
| System / Service Name |  |
| Business Owner |  |
| Technical Owner |  |
| Security Reviewer |  |
| Review Date |  |
| Environment | Development / Test / Production |
| Criticality | Low / Medium / High / Critical |

## 3. Scope

### Included

- [Component / service / interface]
- [Data flow]
- [User group]
- [Integration]

### Excluded

- [Out of scope item]
- [Reason]

## 4. Architecture Summary

Provide a short description of the system architecture:

> [Insert 1–2 paragraphs explaining major components, users, integrations, data flows, and trust boundaries.]

## 5. Assets

| Asset | Description | Sensitivity / Criticality |
|---|---|---|
| [Asset] | [Description] | Low / Medium / High / Critical |

## 6. Trust Boundaries

| Boundary | Description | Security Concern |
|---|---|---|
| [Boundary] | [Example: internet to application gateway] | Authentication, rate limiting, input validation |

## 7. Threat Scenarios

| Threat ID | Threat Scenario | Affected Asset | Likelihood | Impact | Existing Control | Required Action |
|---|---|---|---|---|---|---|
| TM-001 | Unauthorized user may access restricted data through weak authorization checks. | Application data | Medium | High | Role-based access | Validate object-level authorization |
| TM-002 | Service credentials may be exposed through configuration files or logs. | Secrets | Medium | High | Access restriction | Move secrets to protected storage |

## 8. Security Requirements

| Requirement | Rationale | Owner | Status |
|---|---|---|---|
| [Requirement] | [Why it matters] | [Owner] | Open / Accepted / Implemented |

## 9. Open Risks

| Risk | Severity | Owner | Decision Needed |
|---|---|---|---|
| [Risk] | Low / Medium / High / Critical | [Owner] | Yes / No |

## 10. Review Outcome

| Outcome | Meaning |
|---|---|
| Approved | No material security blockers |
| Approved with Actions | May proceed with tracked remediation |
| Deferred | More information required |
| Not Approved | Material risk requires redesign or management decision |

## 11. Final Notes

The threat model should be reviewed again when:

- architecture changes materially;
- new integrations are added;
- sensitivity or criticality increases;
- major incidents or findings affect assumptions;
- the system moves to production.
