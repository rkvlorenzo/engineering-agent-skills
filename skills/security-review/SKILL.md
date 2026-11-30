---
name: security-review
description: Perform a read-only defensive review of code and configuration for concrete security weaknesses. Use when asked to review an API, database access, authorization, sensitive data handling, or another trust boundary.
---

# Security review

Review the requested code and configuration using read-only inspection. Start with the changed files or the area the user identifies. Read related code when it establishes where a security control is enforced.

## Inspect relevant controls

- **Database queries:** Check that untrusted values are bound as parameters and that dynamic query structure uses application-defined choices. [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- **API access:** Check that protected operations enforce server-side authorization for the requested action, resource, and tenant where applicable. Check that expensive operations have appropriate input or resource limits. [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- **Sensitive data:** Check whether responses, logs, or committed configuration expose private data or credentials. Redact sensitive values in findings.

Trace the affected paths far enough to check whether a control is enforced elsewhere. Base findings on reachable code and relevant configuration. State which conclusions depend on deployment settings or other evidence outside the review.

## Report findings

Order findings by severity. For each, name the affected control, provide file and line references, explain the impact, and suggest a targeted fix. Label uncertain findings and identify the evidence needed to resolve them. State the review scope and any material limits.
