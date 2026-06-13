# Logging and Monitoring Checklist

## 1. Purpose

This checklist supports review of security logging, monitoring, detection, alerting, and evidence readiness.

Logging should enable detection, investigation, accountability, and post-incident learning. It should not exist only as raw technical output.

## 2. Checklist

| Item | Status | Evidence / Notes |
|---|---|---|
| Security-relevant events are defined. | Yes / No / Partial / N/A |  |
| Authentication events are logged. | Yes / No / Partial / N/A |  |
| Privileged actions are logged. | Yes / No / Partial / N/A |  |
| Access to sensitive data is logged where appropriate. | Yes / No / Partial / N/A |  |
| Administrative configuration changes are logged. | Yes / No / Partial / N/A |  |
| Security alerts are routed to responsible owners. | Yes / No / Partial / N/A |  |
| Logs include sufficient time, source, identity, and action context. | Yes / No / Partial / N/A |  |
| Time synchronization is enabled across relevant systems. | Yes / No / Partial / N/A |  |
| Logs are protected from unauthorized modification or deletion. | Yes / No / Partial / N/A |  |
| Log retention requirements are defined. | Yes / No / Partial / N/A |  |
| Detection rules exist for material threat scenarios. | Yes / No / Partial / N/A |  |
| Alert triage and escalation process is documented. | Yes / No / Partial / N/A |  |
| False positives and tuning are reviewed periodically. | Yes / No / Partial / N/A |  |
| Incident evidence can be extracted when needed. | Yes / No / Partial / N/A |  |
| Logging requirements are considered during design, not only after deployment. | Yes / No / Partial / N/A |  |

## 3. Review Questions

- What events must be logged to detect misuse or compromise?
- Who reviews alerts?
- What happens when a critical alert is triggered?
- Can logs support investigation after an incident?
- Are logs protected against tampering?
- Are logs retained long enough for legal, operational, and investigative needs?
- Are high-risk actions traceable to named identities?

## 4. Typical Risks

| Risk | Example Cause |
|---|---|
| Undetected compromise | Missing alerts or incomplete logs |
| Poor investigation capability | Logs lack identity, source, or timestamp context |
| Loss of evidence | Logs overwritten too quickly or not retained |
| Tampering | Attackers can modify or delete local logs |
| Alert fatigue | Excessive low-quality alerts without triage ownership |

## 5. Output

The review should produce:

- list of required events;
- detection coverage gaps;
- log retention decision;
- alert ownership;
- evidence collection process;
- remediation actions.
