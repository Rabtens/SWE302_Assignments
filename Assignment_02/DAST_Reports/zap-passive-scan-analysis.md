## Alerts Summary

- Total alerts observed: **12**
- Severity breakdown:
  - **High:** 2
  - **Medium:** 3
  - **Low:** 4
  - **Informational:** 3

## High Priority Findings

1) Missing Content Security Policy (CSP)
- Risk: High
- Affected: `http://localhost:4100/` and API responses in scope
- Description: No CSP header was present, which increases the risk of cross-site scripting attacks and unsafe script execution.
- Recommendation: Implement a restrictive CSP and iterate to add allowed third-party domains as needed.

2) Session Cookie Missing `Secure` Flag
- Risk: High
- Affected: `http://localhost:4100/` (and any endpoints served over HTTP)
- Description: Session cookies were observed without the `Secure` attribute; when transmitted over HTTP these can be intercepted.
- Recommendation: Serve cookies only over HTTPS (`Secure`), set `HttpOnly`, and consider `SameSite` attributes.

## Recurring Themes

- Common missing headers: CSP, X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security (HSTS)
- Cookie security: several cookies lack `Secure`/`HttpOnly`/`SameSite` attributes
- Information exposure: server banners (e.g., `X-Powered-By`) may leak implementation details
- CORS: ensure `Access-Control-Allow-Origin` is not overly permissive

## Impact & Recommended Next Steps

- Address header and cookie issues immediately; these are quick wins with high security ROI.
- Implement a CSP reporting endpoint during rollout to detect blocked resources before enforcing strict policies.
- Remove server banner headers and ensure production responses do not reveal internal details.

## Summary

The passive scan highlights configuration gaps that are straightforward to remediate (headers, cookie flags, CORS). Remediating these items will materially improve the application's defense-in-depth posture.