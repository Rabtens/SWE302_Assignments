## Security Hotspots — Practical Review and Action Plan

This note revisits the security hotspots surfaced by SonarQube and rewrites the findings with fresh phrasing, clearer priorities, and extra mitigations you can adopt now. It focuses on the highest-impact fixes and sustainable controls to prevent regression.

- **Scope:** Selected frontend and backend areas related to authentication, secrets, error handling, and credential management.

Principal hotspots and suggested actions

1) Token management (JWTs and session tokens)
   - Where: authentication modules and client storage logic (e.g., `src/agent.js`).
   - Why: improperly validated or long-lived tokens and insecure client storage enable session theft and replay attacks.
   - What to do:
     - Always validate signatures and expirations on the server for each protected route.
     - Prefer short-lived access tokens and rotate refresh tokens; implement refresh token rotation and revocation.
     - Store sensitive tokens in secure, HTTP-only cookies (with `Secure` and appropriate `SameSite`) where feasible; avoid localStorage for long-lived credentials.
     - Add usage monitoring (anomalous IPs, impossible travel) and alerting for suspicious token activity.

2) Secrets in source and config
   - Where: configuration files and any embedded credentials in the repo.
   - Why: checked-in secrets are high-risk and often abused to access other systems.
   - What to do:
     - Move secrets out of code into environment variables or a secret store (Vault, cloud KMS, etc.).
     - Add secret-scanning to CI (git-secrets, truffleHog, or built-in provider checks) and block commits containing high-entropy secrets.
     - Treat any discovered secrets as compromised: rotate and audit usage.

3) Error handling and information exposure
   - Where: API responses and server error handlers.
   - Why: detailed stack traces or debug messages in responses help attackers probe internals.
   - What to do:
     - Return generic error messages to clients in production; capture full details in server logs only.
     - Use structured logging and include request IDs to tie logs to client requests without exposing internals.
     - Harden log access controls and retention policies to limit sensitive data exposure.

4) Password and credential handling
   - Where: authentication flows, form handling, and any logging instrumention.
   - Why: mishandled credentials enable account compromise.
   - What to do:
     - Never log plaintext passwords or store them in client-side storage.
     - Require TLS for all authentication endpoints and enforce HSTS on production domains.
     - Store passwords server-side using modern algorithms (argon2 or bcrypt with sufficient work factor).

Cross-cutting improvements (additional, high-value items)
   - Add automated SAST and dependency-vulnerability scans to CI; include SBOM generation and supply-chain checks.
   - Harden HTTP headers: enable CSP, X-Frame-Options, X-Content-Type-Options, and Strict-Transport-Security.
   - Apply CORS policy least privilege: restrict origins and methods for sensitive endpoints.
   - Implement rate-limiting and brute-force protections on auth endpoints; consider account lockout and CAPTCHA on suspicious behavior.
   - Include threat modeling and a brief runbook for auth-related incidents (compromised key rotation, token revocation).

Prioritization (quick wins first)
   - 1: Remove/rotate secrets in repository and add CI secret scanning.
   - 2: Harden token storage and server-side validation; adopt refresh-token rotation.
   - 3: Replace verbose production errors with generic messages and centralize detailed logs.
   - 4: Add monitoring and anomaly alerts for authentication flows.

Summary
   - Fixing secrets and token handling provides the largest immediate reduction in risk. Follow-up items (headers, rate-limiting, CI controls, and monitoring) make the system resilient against common exploitation and regression.