# Disposable messaging execution and recovery

## Execution hold and publication

Repository Actions are disabled after the December 14, 2026 security-policy repair. No run is authorized during this hold. See [Security](security.md) for the verified settings, Free-plan/private-visibility limitation, missing independent reviewer and incomplete integration audit. PR #2 remains unmerged; do not bypass its review gate.

The original repository-creation steps are historical: this repository already exists publicly, and its `main` ruleset is active. Private visibility has not been authorized or applied. Do not recreate the repository or assume that the old prerequisites were satisfied because historical runs exist.

Before considering any future execution:

1. Close the security policy's visibility, plan-enforcement, genuine-review and app/access blockers, with explicit approval for any security-sensitive access or visibility change. Keep Actions disabled until then.
2. Review the standalone CI commit and exact application candidate `871007f3883b29e6767e1b93789132caae866833`. Confirm the candidate's root `vercel.json` excludes `codex/messaging-disposable-verification` from automatic Git deployments. Keep application PRs #3–#6 separate.
3. Preserve the existing default-branch history, controls, manifests and pins. Any candidate or supervisor correction needs its own reviewed change; this policy repair does not authorize repinning or an application push.
4. Verify anonymous access to the pinned public **application** commit. The CI repository's own checkout is authenticated using its scoped workflow token; no need for anonymous CI read access was found.
5. After a supported review/access arrangement and genuinely reviewed merge, obtain separate authorization to re-enable repository Actions and to perform a specific zero-cost disposable run as `@h4timfr`. Re-read effective branch rules and workflow permissions before execution.

No executable dispatch command is included here during the hold. The existing workflow identity is `.github/workflows/messaging-disposable-dispatch.yml`; keeping that file does not authorize running it.

## Verify the run

Confirm the reported workflow, candidate, test patch, and supervisor identities. Require the filesystem proof, admission evidence, and loopback canary before startup. Check the verified service bindings, egress removal, and candidate activation. The expected inventory is 46 canonical migrations, 25 pgTAP files with 609 planned assertions, nine booking concurrency scenarios, and four browser workflows. The clinic case keeps its 120-second budget. Review direct socket delivery and reconnection alongside the browser tests. A healthy anonymous subscription may receive a row-free denial envelope, and must receive zero row events and have no access to the target rows. Require cleanup verification as part of accepting the run.

The standalone checkout needs full history so the root bootstrap can verify the exact workflow commit against the reviewed control baseline. A bootstrap identity, manifest, or handoff error blocks candidate activation. Review the named failure category before retrying. In a dedicated Linux verification environment, `node --test scripts/ci-root-bootstrap.test.mjs` exercises the embedded bootstrap with synthetic Git objects and UID 65534. Run that test from a root session in the disposable environment.

Require a passing network cleanup summary and teardown summary. A missing, malformed, or mismatched ownership record fails the run. The supervisor independently verifies zero containers and volumes and only the built-in Docker networks before stopping the private units. It then checks the unit states, namespace removal, and removal of run-owned filesystem state.

## Recover from a blocked or failed run

Use only the allowlisted diagnostics and startup, test, and cleanup summaries. Exit 78 identifies a failed prerequisite or isolation check. If retrieval failed, check that the exact commit is published and accessible anonymously. If the filesystem proof or network gates failed, investigate the named phase before authorizing another run. The supervisor uses run-owned resources and handles normal exit, test failure, and cancellation signals. Forced termination may interrupt validation. Use the disposable runner's teardown evidence and keep application and hosted database resources outside recovery operations.

Make corrections through reviewed CI pull requests. Repin changed candidate or supervisor identities only after reviewing the exact new commits and checking their inventories and digests. Authorize any new hosted attempt separately.
