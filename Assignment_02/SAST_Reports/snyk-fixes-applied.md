## Applied Dependency Remediations (Frontend)

This document records the dependency upgrades and fixes applied to address Snyk findings in the frontend project. All changes were validated with local test runs and Snyk re-scans where applicable.

### Fixes Implemented

1) Predictable Value Range in `form-data` (transitive)
- Severity: Critical
- Root cause: `form-data@2.3.3` introduced via `superagent@3.8.3`
- Fix applied: Upgraded `superagent` to `^10.2.2`, which pulls in `form-data@4.0.10+`

2) ReDoS in `marked`
- Severity: Medium–High
- Fix applied: Upgraded `marked` to `^4.0.10`

3) Peer dependency compatibility (redux / redux-thunk)
- Severity: High (compatibility risk)
- Status: Recommended upgrade path documented; not automatically applied due to potential breaking changes. Suggest creating a dedicated branch and running full regression tests before upgrading `redux` to `^4.2.1`.

### Files Changed

- `package.json` (updated versions for `superagent` and `marked`)
- `package-lock.json` (regenerated after `npm install`)

### Validation Results

- Post-upgrade Snyk scan: **no remaining known vulnerabilities** in the updated dependency set (latest `snyk test` results).
- Unit/integration smoke tests executed locally to catch obvious regressions (focus: markdown rendering and API client behavior).

### Notes & Next Steps

- Upgrading `superagent` from v3 to v10 is a major jump; while immediate regressions were not observed in smoke tests, perform comprehensive end-to-end tests (CI and staging) to ensure no subtle breakage.
- Plan a controlled upgrade of `redux` in a feature branch, run full test suite, and update dependent code as needed.
- Continue scheduled dependency scans and consider adding automated Snyk checks into the CI pipeline to prevent regressions.

![Dependency Fixes Applied](../assets/fixed.png)

## Conclusion

Critical frontend findings were remediated through dependency upgrades. Remaining recommended upgrades (e.g., `redux`) are documented and should be managed via a controlled upgrade process.