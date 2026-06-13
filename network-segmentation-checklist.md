# Network Segmentation Checklist

## 1. Purpose

This checklist supports review of network segmentation, zoning, trust boundaries, and communication control.

Segmentation should reduce blast radius, limit lateral movement, protect critical services, and make network trust assumptions explicit.

## 2. Checklist

| Item | Status | Evidence / Notes |
|---|---|---|
| Network zones are documented. | Yes / No / Partial / N/A |  |
| Critical systems are separated from general user networks. | Yes / No / Partial / N/A |  |
| Administrative access paths are restricted. | Yes / No / Partial / N/A |  |
| Internet-exposed services are isolated from internal systems. | Yes / No / Partial / N/A |  |
| East-west traffic is considered, not only perimeter traffic. | Yes / No / Partial / N/A |  |
| Firewall rules are based on business need. | Yes / No / Partial / N/A |  |
| Unused rules are reviewed and removed periodically. | Yes / No / Partial / N/A |  |
| Remote access is controlled and monitored. | Yes / No / Partial / N/A |  |
| Management interfaces are not exposed unnecessarily. | Yes / No / Partial / N/A |  |
| Logging exists for denied and high-risk traffic. | Yes / No / Partial / N/A |  |
| Segmentation is tested or validated periodically. | Yes / No / Partial / N/A |  |
| Third-party connectivity is isolated and governed. | Yes / No / Partial / N/A |  |
| Cloud and on-premises segmentation are aligned. | Yes / No / Partial / N/A |  |
| Emergency access paths are documented. | Yes / No / Partial / N/A |  |
| Network diagrams are maintained. | Yes / No / Partial / N/A |  |

## 3. Review Questions

- What are the main network zones?
- Which systems are critical?
- What communication is allowed between zones and why?
- Can compromise of a user workstation reach critical systems?
- Are management interfaces protected?
- Are third-party connections restricted?
- Are firewall rules reviewed against actual need?

## 4. Typical Risks

| Risk | Example Cause |
|---|---|
| Lateral movement | Flat network or excessive internal trust |
| Critical system exposure | Missing separation between business and privileged zones |
| Rule sprawl | Old firewall rules remain active |
| Third-party compromise | Supplier access not isolated |
| Blind spots | Inter-zone traffic not logged or monitored |

## 5. Output

Document:

- network zones;
- allowed communication flows;
- high-risk exceptions;
- management access paths;
- third-party access;
- monitoring requirements;
- remediation actions.
