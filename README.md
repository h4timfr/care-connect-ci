# CareConnect disposable verification

The isolated CI control plane for [CareConnect](https://github.com/h4timfr/care-connect-chennai). This is verification infrastructure, not a second application or a deployed healthcare service.

The manually dispatched GitHub Actions workflow fetches an explicitly pinned application candidate and test patch, verifies control identities, and runs disposable Supabase/database and browser verification inside a constrained Docker execution boundary. Application changes do not automatically update the candidate under test.

## Review boundaries

- `.github/workflows/messaging-disposable-dispatch.yml` is the manual entry point; it is restricted to the protected default branch and expected owner.
- `scripts/` implements bootstrap, admission, service bindings and execution checks. These controls are intended for a disposable Linux runner, not a developer's production Docker daemon.
- Candidate identities, allowed paths and integrity manifests are review-controlled. Do not edit pins or dispatch the workflow merely to demonstrate the portfolio.
- Keep deployment integrations disconnected. The repository does not deploy CareConnect.

Read [security requirements](docs/security.md) and the [execution/recovery runbook](docs/execution-and-recovery.md) before attempting a run. These documents include original provisioning instructions; the repository is currently public, and any statements about settings awaiting creation are historical requirements rather than evidence of effective remote configuration. Confirm current rules independently.

## Validation prerequisites

Node.js 22, Linux, the pinned Supabase CLI archive and an isolated Docker environment are needed for the full verification path. The checked-in `scripts/*.test.mjs` suites test different control boundaries and have different prerequisites; they are not a generic cross-platform `npm test` command. No workflow was dispatched during the portfolio documentation review.

No license file is currently included.
