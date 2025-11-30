
## Remediation Plan — Prioritized and Actionable

This plan describes the prioritized remediation steps for Snyk-identified issues, estimated effort, and validation steps to ensure safe rollouts.

### Immediate (Critical) Actions — 0 to 72 hours

1) Fix: Predictable value generation in `form-data` (CVE-2025-7783)
- Impact: High / Critical for certain request flows
- Steps:
  1. Upgrade `superagent` to `^10.2.2` (brings `form-data@4.x`)
  2. Run unit and integration tests focusing on HTTP client code paths
  3. Validate behavior in a staging environment and monitor logs
- Rollback: Revert `package.json` changes and redeploy if regressions discovered
- ETA: 2–4 hours (including CI runs)

### Short-term (High) Actions — 3 to 14 days

2) Fix: ReDoS in `marked` (CVE-2022-21680 and related)
- Steps:
  1. Upgrade `marked` to `^4.0.10`
  2. Review markdown rendering outputs and adapt code for API changes
  3. Add input-size limits and timeouts for markdown processing to reduce DoS risk
- ETA: 1–2 days (including manual UI checks for rendered content)

3) Dependency compatibility (redux / redux-thunk)
- Steps:
  1. Create a feature branch to upgrade `redux` to `^4.2.1`
  2. Run full test suite and resolve any breaking changes
  3. Merge after successful QA in staging
- Note: This is higher effort due to potential breaking changes; treat as a sprint task

### Medium / Low Priority (Best Practice) — 2 to 4 weeks

4) Remove hardcoded secrets in tests
- Steps:
  1. Replace hardcoded credentials with environment-backed fixtures or mocked values
  2. Add linting rule or pre-commit hook to detect secrets in new commits
  3. Re-scan the codebase with Snyk and secret-detection tools
- ETA: 0.5–2 hrs per file; overall 1–2 days depending on number of tests

### Verification & CI Integration

- After each upgrade, run:
  - Full unit and integration test suites
  - Snyk scanning: `snyk test` and `snyk code test`
  - Linting and static analysis
- Add Snyk (or an equivalent scanner) as a gate in CI to block merges that introduce new critical/high issues

### Rollback & Monitoring

- Maintain a rollback plan for library upgrades (revert dependency changes and rebuild) if critical regressions are discovered in staging.
- Monitor application error rates and logs for 48–72 hours after deployment of dependency upgrades.

### Summary Table (Updated)

| Issue                                | Severity | Package(s)         | Remediation                | ETA      |
|--------------------------------------|----------|--------------------|----------------------------|----------|
| Predictable Value in `form-data`     | Critical | form-data, superagent | Upgrade superagent/form-data | 2-4 hrs  |
| ReDoS in `marked`                   | High     | marked             | Upgrade marked & harden markdown processing | 1-2 days |
| Hardcoded passwords in tests         | Low      | N/A                | Refactor test code & add detection | 1-2 days |

---

**Notes:** Prioritize critical package upgrades immediately. High-priority upgrades should be scheduled with adequate testing windows. Integrate dependency scanning into CI to prevent regressions.