---
name: github-security-integration
description: Manage GitHub security policy, vulnerability reporting, Dependabot, dependency review, CodeQL status, secret scanning, and Actions hardening. Use when changing security files, issue forms, workflow security, or remote GitHub security recommendations.
---

# GitHub security integration

## When to use

Use this skill for `.github/SECURITY.md`, `.github/VULNERABILITY_REPORT.yml`,
`.github/ISSUE_TEMPLATE/**`, `.github/dependabot.yml`, security-related
workflow changes, secret-exposure prevention, or GitHub security
administration instructions. Use `agent-maintenance` for instruction or skill
structure changes and `privacy-and-leak-audit` for browser/router traffic
controls.

## Project facts

- The repository is public and owned by `daviduhden`; the default branch is
  `main`. It has no package-manager manifests, lock files, versioned releases,
  tags, or published artifacts. Firefox ESR, NoScript, i2pd, and I2P (Java) are
  downloaded from upstream release channels by the build or installer.
- `.github/SECURITY.md` is the reporter-facing policy. `.github/VULNERABILITY_REPORT.yml`
  is the custom Private Vulnerability Reporting form. Keep the direct link
  in `config.yml` and the policy aligned with the reporting API status.
  Preserve the fallback contact instructions and public bug forms.
- Private Vulnerability Reporting, secret scanning, push protection,
  Dependabot alerts, Dependabot security updates, Actions permission defaults,
  and branch rulesets are remote repository settings. They cannot be enabled
  by committed files. Verify remote state read-only with `gh api`; do not
  change it, publish advisories, or request CVEs without explicit owner
  authorization.
- Dependabot version updates are configured for `github-actions` only.
  Minor and patch updates are grouped and major updates remain separate.
  SHA-pinned actions do not generate Dependabot alerts; version-update pull
  requests update the pinned SHA and adjacent version comment. Do not invent
  manifests for dynamically downloaded upstream components.
- CodeQL default setup, when configured, is GitHub-managed and stored
  remotely. Verify its state and languages with the API rather than assuming
  them; the tracked JavaScript is
  `build/preferences/defaults/pref/autoconfig.js`. Do not add a tracked
  advanced CodeQL workflow while default setup is active. CodeQL does not
  officially support Bash, PowerShell, or Perl; do not configure unsupported
  languages or describe ShellCheck or PSScriptAnalyzer as equivalent security
  analyzers.
- Repository-defined workflows are manual-only (`workflow_dispatch`) with a
  job-level gate requiring both `github.actor` and `github.triggering_actor` to
  equal `github.repository_owner` before checkout. Pin external actions to full
  commit SHAs with adjacent version comments, set explicit read-only job
  permissions, use timeouts and concurrency, and set
  `persist-credentials: false`. Do not add push, pull request, schedule, or
  reusable-workflow triggers without authorization.
- Dependency Review is implemented as the manual owner-gated workflow
  `.github/workflows/dependency-review.yml` using explicit `base` and `head`
  inputs, `actions/dependency-review-action` pinned to a full SHA, and a
  high-severity failure threshold. No license allow or deny policy is defined.
  The dependency graph parses workflow action references, but SBOM export does
  not include dynamically downloaded Firefox, NoScript, or router artifacts.
- Artifact attestations, build provenance, OIDC publishing, and published SBOM
  generation are not applicable without a verifiable release workflow. Revisit
  them only if the project starts publishing artifacts. OpenSSF Scorecard is
  not configured because it requires automatic triggers or additional write
  permissions; CodeQL default setup already scans workflow files.
- Never commit secrets, private keys, router identities, or unredacted logs.
  `.gitignore` excludes common local environment and keystore files, but ignore
  rules are not a security boundary. Report exposed credentials for revocation
  without reproducing their values; do not rewrite history or delete alerts
  automatically.

## Procedure

1. Inspect `.github/`, existing workflows, `SECURITY.md`, `CONTRIBUTING.md`,
   `docs/security-and-maintenance.md`, and `git status` before editing.
2. For reporting changes, keep `SECURITY.md`, `VULNERABILITY_REPORT.yml`,
   `ISSUE_TEMPLATE/config.yml`, `CONTRIBUTING.md`, and `README.md` aligned.
   Use the repository's actual owner/name links, support model, and no invented
   email addresses, deadlines, guarantees, or rewards.
3. For Dependabot changes, edit `.github/dependabot.yml` only for ecosystems
   with real manifests. Keep open pull requests low and separate major updates
   from grouped minor/patch updates. Do not claim alerts or security updates
   are configured by this file.
4. For workflow changes, keep manual owner gating, read-only permissions,
   immutable action pins, version comments, timeouts, concurrency, and no
   secret exposure. Validate with all three linters. Keep the pin table in
   `agent-maintenance` synchronized.
5. For CodeQL, query remote default setup and analyses rather than adding an
   incompatible advanced workflow. For unsupported languages, rely on existing
   native checks, ShellCheck, and PowerShell parsing as non-equivalent static
   analysis; do not invent SARIF integrations without a maintained, reliable
   converter.
6. Document administrative steps and equivalent `gh api` commands in
   [security and maintenance](../../../docs/security-and-maintenance.md#github-security-configuration-and-administration)
   and keep current-state claims out of committed docs when they will become
   stale. Do not execute remote mutations during local work.
7. For private vulnerability handling, keep discussion and fixes in GitHub
   Security Advisories and temporary private forks, use commit SHAs/revisions
   because there are no releases, request a CVE through GitHub only when
   authorized, and publish only after coordinated disclosure.

## Validation

Static and local checks:

```sh
actionlint .github/workflows/*.yml
yamllint --strict .github/workflows/*.yml .github/*.yml \
  .github/ISSUE_TEMPLATE/*.yml
zizmor --offline --no-progress .github/workflows/*.yml
jq -e . build/preferences/distribution/policies.json
perl scripts/validate-agent-knowledge.pl --scope worktree
git diff --check
```

Read-only remote verification when `gh` is authenticated:

```sh
gh api repos/daviduhden/i2pd-browser
gh api repos/daviduhden/i2pd-browser/private-vulnerability-reporting
gh api repos/daviduhden/i2pd-browser/automated-security-fixes
gh api repos/daviduhden/i2pd-browser/code-scanning/default-setup
gh api repos/daviduhden/i2pd-browser/actions/permissions
gh api repos/daviduhden/i2pd-browser/actions/permissions/workflow
gh api repos/daviduhden/i2pd-browser/rulesets
```

Do not claim a workflow ran, a security feature is active remotely, or an
advisory is published unless it was actually verified. State clearly when a
check is limited to static validation.

## Common problems

- **Private reporting link returns an error.** Private Vulnerability Reporting
  is disabled remotely; enable it with owner authorization and verify the API
  state before claiming the form works.
- **Dependabot creates no action alerts.** SHA-pinned actions do not generate
  Dependabot alerts. Version updates still refresh pins and comments.
- **CodeQL scans unexpected languages.** The repository has one tiny
  JavaScript file, so default setup may include JavaScript/TypeScript along
  with Actions. Do not add an advanced workflow while default setup is
  configured.
- **Dependency review has no package diff.** There are no package manifests;
  only workflow action changes or a future manifest are visible. Do not create
  fake manifests for Firefox, NoScript, i2pd, or I2P (Java).
- **Workflow trigger conflict.** Adding `pull_request`, `schedule`, or `push`
  violates the repository manual-only owner-gated model. Use manual workflows
  with explicit revision inputs instead.
- **Long SHA-pinned action line.** Keep the single-line `uses:` reference for
  Dependabot compatibility; `.yamllint` allows unbreakable inline mapping
  values while retaining the 80-character limit for other content.
- **Secret exposure.** Revoke or rotate first, report only location through the
  private channel, and never copy the credential into an issue, log, or doc.

## Maintenance & Continuous Learning

After using this skill to modify the repository, review this skill and the
applicable `AGENTS.md` and agent instructions once at task end. Update this skill
when its procedures, tools, configuration, project facts, assumptions, examples,
or validation steps have changed or when implementation work produced reusable
knowledge. Correct instructions that proved wrong, remove obsolete details,
and keep references and repository-relative paths valid. Avoid notes tied only
to one execution. If another agent or skill owns the affected procedure, update
or link that source rather than duplicating it. Run
`perl scripts/validate-agent-knowledge.pl --scope worktree` after synchronizing.
Its structural checks do not judge semantic relevance; review that manually.
Report the synchronization result and checks actually run in the final response.
If synchronization cannot be completed, state why and mark the task incomplete.
