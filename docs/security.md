# CareConnect CI security

## Current status: execution paused

The December 14, 2026 audit verified that `h4timfr/care-connect-ci` is **public**, the account uses **GitHub Free**, and `h4timfr` is the only listed human collaborator and sole Code Owner. No other reviewer or pending invitation was found. The original private-repository policy has not been fulfilled or waived.

Repository Actions are disabled (`enabled: false`) as a containment measure. The existing workflow identity/file is retained; an individual workflow's `active` state does not override the repository-wide pause. No workflow was dispatched during this repair. This pause prevents execution while the prerequisites are unresolved; it is not a substitute for enforceable independent review or private visibility. An administrator can change settings, so this is not protection against an administrator deliberately removing the hold.

Documentation changes are proposed in PR #2, not merged into protected `main`. Until that PR is legitimately reviewed and merged, the default branch retains its earlier documentation. This section distinguishes verified remote settings from policy requirements and pending changes.

## Verified remote settings

| Control | Audited state after repair |
| --- | --- |
| Repository / default branch | Public / `main`; visibility unchanged |
| Plan | GitHub Free, verified in account billing overview |
| Ruleset | `27833687`, `Protect main`, active, targets exactly `refs/heads/main` |
| Pull requests | Required; **one approving review required** |
| Code Owner review | Required; current base-branch owner remains `@h4timfr` |
| Stale approval dismissal | Enabled |
| Most recent reviewable push | Requires approval by someone other than its pusher |
| Rule bypass | Empty bypass list; authenticated owner reports `current_user_can_bypass: never` |
| Branch lifecycle | Deletions restricted; force pushes blocked |
| Repository Actions | Disabled; selected-action endpoint unavailable (409); permission readback reports SHA enforcement false while execution is disabled |
| Workflow token default | Read-only; Actions cannot approve PRs |
| Workflow permission declaration | `contents: read`, unchanged |
| Secrets / variables / environments | None listed at audit |
| Webhooks / deploy keys / deployments / Pages | None listed / Pages disabled at audit |
| Human access | Only `h4timfr` (admin); no pending invitations or teams listed |

The classic branch-protection endpoint returns 404 because protection here is supplied by an active ruleset. The effective `/rules/branches/main` endpoint confirms the rule; the classic endpoint's result does not mean `main` is unprotected. No attempted merge or production write was used as a test.

Before the hold, the repository allowed six explicitly pinned action patterns, disallowed blanket GitHub-owned/verified actions and required full-SHA pinning. Those settings were exported before the mutation. While Actions is disabled, GitHub refuses the selected-actions endpoint and reports `sha_pinning_required: false`, including after an explicit disabled-state request for SHA enforcement. Dormant allowlist retention cannot be verified and is not claimed. No actions can execute in this state. Before any separately authorized re-enable, restore the reviewed exact selected-action allowlist and full-SHA requirement and verify both remotely; never enable with an unrestricted default. The checked-in action pins themselves are unchanged.

## Independent review: enforced requirement, missing reviewer

PR #2 is authored by `h4timfr`, has no approving reviews and cannot be approved by that same account. After the rule update, GitHub reports `REVIEW_REQUIRED` and a blocked merge state. The one-review requirement closes the previous zero-approval path even when the PR author is the only Code Owner. No successful independent review is claimed.

The CODEOWNERS mapping is retained, with comments explaining its limitation. Naming a nonexistent person, an app or another identity controlled by the author would not establish independence. Review by a person without the access required by GitHub does not satisfy the required-review/Code Owner gate. CODEOWNERS is evaluated from the **base branch**, so editing its mapping in a PR does not make a new owner effective for that same PR before merge.

No independent eligible reviewer has been established. Leave PR #2 unmerged and keep Actions paused. Selecting a real independent reviewer, granting any write or higher access, changing effective ownership, and resolving the bootstrap review process require an explicit access decision. Do not reopen identical changes under another identity merely to make self-review appear independent. Any eventual review must genuinely cover the change and satisfy the effective rules without a bypass.

## Visibility and plan constraints

No inspected CI/application workflow requires this **CI repository** to be anonymously readable. Its workflow checks out its own exact dispatch commit with its repository-scoped `GITHUB_TOKEN`; `contents: read` supports that authenticated checkout. The separate **application candidate repository** is fetched anonymously with credentials disabled by `messaging-dispatch.sh`. That application's pinned public commit must remain anonymously accessible for the existing dispatcher design; this requirement does not require public CI controls.

Private visibility remains the original confidentiality requirement. Changing visibility is prepared as a separate decision; it was not applied and public visibility is not being relabeled as equivalent confidentiality. Previously public clones, logs or copies cannot be recalled by a later privacy switch.

GitHub Free supports rulesets, protected branches and Code Owners in public repositories. It does **not** provide equivalent enforcement for a private repository. A public-to-private switch on the currently verified plan therefore cannot be described as preserving these guarantees. Private Actions also use metered included allowances/storage rather than the public standard-runner free entitlement. No plan purchase, upgrade or paid execution is authorized by this repair.

Keep Actions disabled until a supported enforcement arrangement, genuine review and the visibility policy are resolved. If private visibility is explicitly authorized on GitHub Free, retain the execution pause and clearly record the protection limitation. That is a non-executing holding state, not a secure independent-review CI service. Enabling it requires a separately verified supported plan/arrangement within the approved budget; do not silently substitute a manual checklist for server-enforced review.

## Apps and deployment isolation

The repository Apps settings page lists installed integrations, including deployment-capable apps. The classic-token installation inventory endpoint returns 403, and opening an installation's scope/permissions requires GitHub reauthentication. The per-app repository selection and full permissions were therefore **not verified**. Empty webhooks/deployments are not evidence that all Apps are disconnected. The earlier claim of disconnected deployment integrations must not be treated as established.

Before resuming, inspect each listed installation and any OAuth/personal-token access relevant to this repository. Require no deployment integration for the CI repository and no unauthorized workflow/control-plane writers. Limit any explicitly approved app to the necessary repository and minimum permissions. Reviewers with write access can generally dispatch workflows; the unchanged dispatcher separately restricts both actor identities to `h4timfr`. This runtime actor gate does not erase the reviewer's write privileges or replace review controls. Do not broaden access to resolve the bootstrap problem without approval.

## Conditions for any future execution

1. Resolve private visibility and supported review enforcement without waiving either guarantee silently. Preserve the active ruleset and no-bypass protections where supported.
2. Establish a genuine eligible independent reviewer and obtain review of the exact final changes under the base-branch ownership rules. Do not fabricate approval or change author metadata to evade the rule.
3. Complete the integration/access audit after owner reauthentication and separately authorize any necessary access changes. Keep secrets, production data, hosted service credentials and deployment integrations outside this control plane.
4. Merge only through the required review workflow. Preserve workflow identity, manifests, candidate/supervisor pins and deployment isolation.
5. Restore and read back the reviewed selected-action allowlist/full-SHA policy before any separately authorized execution, alongside effective branch rules, final access, token permissions and zero-cost availability. Repository admin permissions and setting changes remain part of the trusted boundary.
6. Re-enable Actions only after explicit authorization to resume and after all blockers are closed. Authorizing this repair does not authorize dispatch. A future disposable run requires its own approval and post-run isolation/cleanup evidence.

## Platform references

- [Ruleset availability and enforcement](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- [Required reviews and branch protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Code Owner permissions and base-branch evaluation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [Visibility-change consequences](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility)
- [Repository-scoped workflow token](https://docs.github.com/en/actions/concepts/security/github_token)
- [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)

## Execution boundary

The pinned public application repository is fetched anonymously over HTTPS into a bare, run-owned Git store. Git does not inherit credentials and redirects are disabled. The fetch accepts only the exact candidate identity. After isolation, root imports a sealed local Git bundle with network protocols disabled. It extracts only allowlisted application and test paths. Candidate workflows remain inert.

The protected workflow embeds the root bootstrap and independently pins the reviewed baseline manifest digest and the active manifest digest below. The bootstrap checks the repository, protected ref, owner, workflow path, and exact dispatch/workflow SHA. It imports a size-bounded Git bundle into a fresh root-owned object store with Git configuration isolated from the checkout. It verifies the baseline and current commit objects and materializes only the ten named regular blobs and their manifest. It checks both manifests and their contents before sealing the control tree. The launcher is the only changed control blob. The bootstrap audits the original checkout with runner permissions and immediately rechecks file count, permissions, and digests before calling the sealed launcher.

- Baseline commit `8270499e883af9bc503c3b54289fcc6eba4bafb6` manifest SHA-256 `48d9517f90645fe2281e546c5589f6a595575f78848661901beb75492c849f69`
- Active manifest SHA-256 `4e5b8c8ebb08ab72701460582cf8ebd237d14930bfa9ac9a7a7c97e4be4937ec`

The launcher verifies its sealed origin, checks the 17 workspace bootstrap inputs, rejects aliased trusted inputs, and installs runtime controls from the sealed Git blobs. It checks the exact Linux x64 Node 22.13.0 and Supabase CLI 2.117.0 executable copies before the supervisor can invoke them. This boundary treats the GitHub-hosted job runner and its delivery of the protected workflow command as trusted. The synthetic same-UID race tests exercise filesystem access without elevation.

The candidate runs under a dedicated unprivileged UID with private mount and PID namespaces inside the proven network namespace. It can write to its isolated build copy, browser profile, scratch directories, and dedicated artifact directory. It has read-only access to sealed controls and the run-owned receipt. The only Docker socket mounted is the run-owned socket subject to the admission plugin. The original checkout, runner temporary files, and shared sockets are outside the jail. A synthetic probe verifies access restrictions and process termination before disposable services start. Trusted cleanup runs separately and publishes only bounded allowlisted artifacts.

Docker admits one exact host bind, the trusted `supabase/tests` directory at `/tests:ro` for pg_prove. The pinned `supabase start` profile excludes Vector, Edge Runtime, Imgproxy, and Studio. It supplies bootstrap files through the Engine archive API and keeps PostgreSQL and Storage data in run-owned named volumes. Optional backup, template, and BigQuery mounts are outside this profile. No CLI temporary files need a host bind.

The supervisor stores the canonical ownership record in `ownership/network.json`, seals it to root with read access for the trusted runner group, and exposes a compatibility link in `evidence/` for the pinned startup observer. Trusted raw evidence lives under `evidence/`. CLI temporary files live under `cli-tmp/`. Docker rejects all three locations and the old broad `state/` location. The pre-start canary checks both access modes for each protected location and verifies that the approved read-only SQL bind can start.
