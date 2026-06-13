# Secure API Design Checklist

## 1. Purpose

This checklist supports review of API security design. It is suitable for REST APIs, service-to-service interfaces, integration layers, and externally exposed application endpoints.

APIs often become critical trust boundaries because they expose business logic, data, identity context, and integration paths.

## 2. Checklist

| Item | Status | Evidence / Notes |
|---|---|---|
| API purpose and data flows are documented. | Yes / No / Partial / N/A |  |
| Authentication is required where appropriate. | Yes / No / Partial / N/A |  |
| Authorization is enforced server-side for every sensitive operation. | Yes / No / Partial / N/A |  |
| API permissions are scoped and least-privilege. | Yes / No / Partial / N/A |  |
| Input validation is performed server-side. | Yes / No / Partial / N/A |  |
| Output does not expose unnecessary sensitive data. | Yes / No / Partial / N/A |  |
| Error messages do not leak internal implementation details. | Yes / No / Partial / N/A |  |
| Rate limiting or abuse protection is considered. | Yes / No / Partial / N/A |  |
| Sensitive endpoints are logged and monitored. | Yes / No / Partial / N/A |  |
| API versioning and deprecation process is defined. | Yes / No / Partial / N/A |  |
| Secrets, tokens, and credentials are protected. | Yes / No / Partial / N/A |  |
| Transport security is enforced. | Yes / No / Partial / N/A |  |
| CORS or cross-origin policies are reviewed where relevant. | Yes / No / Partial / N/A |  |
| Administrative or debug endpoints are restricted. | Yes / No / Partial / N/A |  |
| Threat scenarios are reviewed before production exposure. | Yes / No / Partial / N/A |  |

## 3. Review Questions

- Who or what consumes the API?
- What data does the API expose or modify?
- Which operations are high risk?
- Can users access another user’s data?
- Can API parameters be manipulated to bypass authorization?
- How are tokens issued, validated, revoked, and expired?
- How are suspicious calls detected?

## 4. Typical Risks

| Risk | Example Cause |
|---|---|
| Broken object-level authorization | User can access another user’s object by changing an ID |
| Excessive data exposure | API returns more data than needed |
| Abuse or denial of service | No rate limiting or throttling |
| Token misuse | Long-lived or poorly protected tokens |
| Insecure integration | Weak service-to-service authentication |

## 5. Output

The review should produce:

- API trust boundary description;
- sensitive endpoint list;
- authorization model;
- abuse controls;
- logging requirements;
- open remediation actions.
