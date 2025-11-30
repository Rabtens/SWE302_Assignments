## Overview
This report captures API-specific security findings observed during ZAP testing, with a focus on authentication, authorization, input validation, rate limiting, and information disclosure. The tests combine manual probes with automated ZAP scans and include example requests and responses when applicable.

## Authentication & Token Handling

- Protected endpoints such as `POST /api/articles` correctly return `401` when no token is provided.
- Expired or tampered JWT tokens are rejected, returning `401 Unauthorized` and an appropriate error payload.
- Recommendation: Ensure token revocation and blacklisting policies for compromised tokens, and rotate signing keys on a schedule.

## Authorization Checks

- Ownership and resource-level checks (e.g., `GET /api/articles/{id}`, `DELETE /api/articles/{id}`) returned `403` for unauthorized attempts in the tested scenarios.
- Admin-only endpoints (e.g., `POST /api/admin/users`) reject regular-user tokens.
- Recommendation: Add automated tests to CI that validate authorization enforcement for a matrix of roles and endpoints.

## Input Validation & Injection Controls

- SQL injection attempts against search/author parameters did not return exploitable results in the API-specific tests, but active scans observed injection patterns elsewhere (see active-scan report). Continue to parameterize queries and use query builders / ORM protections.
- XSS payloads submitted via comment/article content are sanitized by the API and returned escaped (e.g., `&lt;script&gt;`). Prefer server-side sanitization plus output encoding at render time.
- XML uploads return `400` for malformed or potentially malicious XML payloads; ensure XML parsers disable external entity processing (XXE) by default.

## Rate Limiting & Resource Controls

- Rate limiting for authentication endpoints and write operations was observed in functional tests (429 responses were returned when thresholds exceeded).
- Recommendation: Centralize rate limiting (API gateway or middleware) and make thresholds configurable per endpoint.

## Error Handling & Information Disclosure

- API responses do not expose stack traces in production-like responses observed during testing. Error messages are concise and user-facing.
- Recommendation: Standardize an error response schema and log detailed diagnostics server-side only (not in responses).

## Summary & Next Steps

Overall, API endpoints demonstrate correct handling for authentication, authorization, input validation, and rate limiting in the tested scenarios. Continue to harden edge cases by adding automated API contract and negative tests in CI, and validate fixes from the active scan against these API endpoints.
