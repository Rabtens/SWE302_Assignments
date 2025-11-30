## Vulnerability Summary

- Total issues discovered by active scan: **7**
- OWASP Top 10 mapping includes Injection (A1), Sensitive Data Exposure (A3), Broken Access Control (A5), and Security Misconfiguration (A6)

Risk distribution:

- **Critical:** 1
- **High:** 2
- **Medium:** 3
- **Low:** 1

## Notable Findings and Remediation Guidance

1) SQL Injection (Critical)
- Risk: Critical
- Affected endpoints: parameterized article queries and creation endpoints
- Description: Unparameterized query construction allowed injection via search/author parameters
- Evidence: `GET /api/articles?author=' OR 1=1--` returned results bypassing intended filters
- Impact: Full read/write access to database rows is possible; data exfiltration and modification
- Remediation: Adopt parameterized queries / prepared statements or ORM query APIs; add input validation and query whitelisting

2) Cross-Site Scripting (XSS) (High)
- Risk: High
- Affected endpoints: article creation and article detail rendering
- Description: Unsanitized user content was rendered into pages, enabling script execution
- Evidence: Injected `<script>alert(1)</script>` executed in browser when viewing a crafted article
- Impact: Account takeover, cookie theft, and unwanted actions in user sessions
- Remediation: Encode output, sanitize stored content, and use a strict Content-Security-Policy

3) Sensitive Data Exposure — Cookie Flags (High)
- Risk: High
- Affected scope: session cookies transmitted without `Secure` flag on non-HTTPS responses
- Evidence: `Set-Cookie` header observed without `Secure` attribute
- Impact: Session tokens could be intercepted on insecure networks
- Remediation: Enforce `Secure` and `HttpOnly` flags; redirect HTTP to HTTPS and enable HSTS

## Additional Observations

- Security misconfiguration: missing or weak security headers and directory listings on some static routes
- Verbose error messages exposing implementation details; sanitize error output in production
- Rate limiting absent on some endpoints (login, article creation) — recommend throttling and anomaly detection
- CSRF protections: verify presence of CSRF tokens for state-changing operations or rely on same-site cookies

## Exported Reports

- `zap-active-report.html`
- `zap-active-report.xml`
- `zap-active-report.json`

## Summary

The active scan identified several high-impact vulnerabilities that must be remediated prior to production deployment. The highest priority fixes are parameterizing database queries, hardening cookie handling and transport security, and sanitizing content rendering to mitigate XSS. Follow-up scans should validate the effectiveness of implemented changes.