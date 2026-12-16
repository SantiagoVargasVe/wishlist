---
id: T116
title: Refresh vulnerable framework dependencies and the container runtime
epic: E7-deploy
status: done
depends_on: []
size: S
---

## Context

The deployed image contains outdated Node.js and dependency versions. Refresh compatible
security patches and pin the current Node 22 patch release so a cached base cannot retain
an older runtime. Read [architecture.md](../../docs/context/architecture.md) and
[testing.md](../../docs/context/testing.md).

## Acceptance criteria

- [x] Use patched Next.js 15, matching ESLint configuration, and React patch releases.
- [x] Use Node 22.24.0 Alpine in every Docker build stage.
- [x] Refresh compatible dependency fixes and record any remaining production audit findings.
- [x] Pass lint, type checking, tests with required coverage, and the production build.
- [x] Preserve application behavior, startup migrations, and the existing deployment contract.

## Out of scope

Application features, schema changes, credentials, and host-specific deployment configuration.

## Files likely touched

- `package.json`
- `package-lock.json`
- `infra/Dockerfile`

Validation: `npm run test:ci` passed with a disposable PostgreSQL database (783 tests);
`npm audit --omit=dev` reports zero vulnerabilities. PostCSS and css-what overrides
select patched compatible parser versions without a framework major upgrade.
