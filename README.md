# CareConnect disposable verification

The isolated CI control plane for [CareConnect](https://github.com/h4timfr/care-connect-chennai). It verifies explicitly pinned application/test candidates inside a disposable Linux/Docker boundary; it does not deploy the healthcare application.

## Status: execution paused, independent review blocked

Repository Actions are **disabled** following the December 14, 2026 security-policy audit. The repository is still public on GitHub Free; its original private-visibility requirement is unresolved. No visibility or access grants were changed. This holding state is not equivalent to fulfilling the complete security policy.

The active `main` ruleset now requires one approval, Code Owner review, stale-review dismissal and approval of the latest reviewable push by another person. It has no bypass actors and blocks force pushes/deletions. PR #2 is owner-authored, and the owner is the only listed collaborator and Code Owner. No independent eligible reviewer or approval is available; do not self-approve, fabricate a reviewer or bypass the rule to merge it.

This README and the reconciled policy are proposed on PR #2. The default branch's earlier policy remains until a legitimate reviewed merge.

## Runtime and access boundaries

- `.github/workflows/messaging-disposable-dispatch.yml` is a manual-only workflow with `contents: read`. The unchanged gates require the exact CI repository, protected `main`, workflow identity, hosted Linux runner and `h4timfr` as both triggering/original actor.
- `.github/ci/` and `scripts/` implement bootstrap, admission, service bindings and cleanup. These controls belong in a disposable runner, not a production Docker daemon.
- Application candidates, test patches, supervisor identities and manifests remain fixed. No control script, workflow or pin was changed by the policy repair.
- The application candidate is fetched anonymously. The CI repository itself is checked out using its own workflow token and has no identified public-access dependency.
- Installed app scopes still require owner reauthentication to inspect. Empty deployment/webhook lists do not establish that deployment integrations are disconnected.

Read the [security policy and verified-state limitations](docs/security.md) and [execution/recovery runbook](docs/execution-and-recovery.md). Private review enforcement is unavailable on the currently verified Free plan. Do not change visibility, add reviewers or re-enable Actions without the corresponding explicit decision and verification. Keep the execution pause if the required protections cannot be enforced; no equivalent guarantee is claimed for that fallback.

## Validation

This repair was validated through live settings readback, effective branch-rule/PR status checks, document links and byte-for-byte comparison of the protected workflow/control files and pins. No workflow, Docker service, hosted database, application deployment or production infrastructure was started or changed.

The existing executable verification path needs Node.js 22, Linux, the pinned Supabase CLI archive and an isolated Docker environment. Its `scripts/*.test.mjs` suites have distinct prerequisites and are not a generic cross-platform `npm test`. They were not dispatched to demonstrate this documentation change.

No license file is currently included.
