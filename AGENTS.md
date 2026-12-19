# I2Pd Browser Agent Instructions

This repository builds a preconfigured Firefox ESR for I2P on Linux and
Windows. It also prepares and manages one of two I2P routers, either from
a system installation or from a project-managed copy under `vendor/`.

## Architecture

- `install.bash` / `install.ps1` are both installer and router manager.
  The selected backend, source, and language are stored in
  `i2pd-browser.conf` at the repository root.
- `lib/router.bash` / `lib/router.ps1` define the shared router
  abstraction. `lib/backends/i2pd.*` and `lib/backends/i2p-java.*`
  implement it.
- `i2pd/` holds the vendored i2pd configuration, certificates, address
  book, and launcher. i2pd runs with `--datadir=.`, so configuration and
  runtime state stay together; runtime state is ignored by Git.
- `i2p-java/config/` is vendored configuration. `i2p-java/data/` is the
  effective configuration plus runtime state, seeded from `config/`
  without overwriting existing files. The launcher passes an absolute
  `-Di2p.dir.config`, so the user's `~/.i2p` is never used.
- `build/` contains the Firefox ESR builders, Firefox preferences,
  enterprise policies, autoconfig, launcher scripts, and the portable
  profile seed. `browser/` is generated and ignored; `browser/data/` is
  the portable Firefox profile.
- Builds are staged in `.browser-build/` and published only after the
  layout, artifact metadata, and proxy policy validate. `.browser-build.lock`
  excludes concurrent builds; an existing `.browser-old/` requires recovery.
  `.browser-switch.lock` coordinates backend changes with launchers;
  `I2PD_BROWSER_KEEP_BACKUP=1` retains the old bundle until configure commits.
  Profile locks are checked before copying and publishing. A rebuild preserves `browser/data/`
  (bookmarks, history, cookies, logins, extensions) instead of deleting
  the user profile.
- `vendor/` contains managed router releases and is ignored. `locales/`
  contains data-only message catalogs. `tests/` contains i18n, proxy-policy,
  router-safety, build-safety, and validator contract checks.
- `.github/` contains the security policy, private vulnerability report form,
  issue forms, Dependabot configuration for GitHub Actions, and manual
  owner-gated workflows. Remote repository security settings and the
  GitHub-managed CodeQL default setup are administered on GitHub, not by local
  files.

## Supported targets

- Linux build: `x86_64` and `aarch64`. A legacy `i686` mapping exists, but
  Mozilla supplies no updates beyond ESR 140 for 32-bit Linux; a redirector
  selector does not establish maintained support. Check upstream support first.
- Windows build: `x86_64`, `i386`, and `aarch64`. The vendored i2pd
  option currently provides Windows `x86_64` and `i386` only.
- Routers: i2pd (C++) and I2P (Java). Both expose the Firefox HTTP proxy
  on `127.0.0.1:4444`; consoles are `127.0.0.1:7070` and
  `127.0.0.1:7657` respectively. i2pd also enables SAM on `7656`; I2P
  (Java) does not start SAM.

## Commands that exist

```sh
./install.bash --help
./install.bash --i2p-router=i2pd
./install.bash --i2p-router=i2p-java --router-source=vendored
./install.bash status
./install.bash detect
./install.bash configure --language=es-ES
./install.bash start|stop|restart|console

(cd build && ./build.bash --language=en-US)
build\build.cmd --language=en-US          # Windows
```

`--install-deps` is opt-in and may use `sudo` or `winget`; never run it
as part of a documentation or review task. There is no Makefile. Repository
CI consists of manual-only, owner-gated test, dependency-review, and
agent-knowledge workflows. The test matrix runs Bash/Perl on Ubuntu and native
suites on Windows PowerShell 5.1 and 7; it does not build Firefox or start
routers. These manual checks are also available:

```sh
bash tests/test-i18n.bash
bash tests/test-proxy-policy.bash
bash tests/test-router-safety.bash
pwsh -NoProfile -File tests/test-i18n.ps1   # when pwsh is available
for script in install.bash build/build.bash build/scripts/*.bash \
  lib/*.bash lib/backends/*.bash tests/*.bash i2pd/*.bash \
  i2p-java/*.bash; do
  bash -n "$script" || exit 1
done
shellcheck install.bash build/build.bash build/scripts/*.bash \
  lib/*.bash lib/backends/*.bash tests/*.bash i2pd/*.bash \
  i2p-java/*.bash
shfmt -d install.bash build/build.bash build/scripts/*.bash \
  lib/*.bash lib/backends/*.bash tests/*.bash i2pd/*.bash \
  i2p-java/*.bash
jq -e . build/preferences/distribution/policies.json
actionlint .github/workflows/*.yml
yamllint --strict .github/workflows/*.yml .github/*.yml \
  .github/ISSUE_TEMPLATE/*.yml
zizmor --offline --no-progress .github/workflows/*.yml
perl scripts/validate-agent-knowledge.pl --scope worktree
git diff --check
```

A build downloads Firefox ESR and NoScript and writes `browser/`. Run it
only when the task needs a bundle and the environment allows network
access. `browser/`, `vendor/`, and `i2p-java/data/` are generated or
user state, not source.

## Security and privacy policy

- Never weaken or remove the proxy, update, telemetry, search, or
  extension restrictions. A change that can make Firefox fall back to a
  direct connection is a security regression.
- Preserve manual proxy mode, the loopback HTTP/SSL proxy endpoint,
  DNS-through-proxy, the empty passthrough list, and
  `network.proxy.failover_direct=false`. Keep DoH, captive-portal, and
  connectivity probes disabled.
- Keep every router listener on loopback. Do not expose a proxy,
  console, SAM bridge, or administrative interface to the LAN.
- Do not add external network connections, telemetry, analytics, or new
  download origins. Existing build/install downloads must stay HTTPS
  and integrity-checked where the code supports it. Firefox and i2pd
  use SHA-512 checks; NoScript is structurally checked but not
  signature-verified; vendored I2P (Java) requires `I2P_INSTALLER_SHA512`,
  supplied from an independently trusted source before executing its installer.
  Do not describe any of these as stronger than they are.
- Validate endpoints before any effective configuration write and validate
  saved listeners before startup. A safe environment does not validate an
  existing configuration. Preserve the staged Java config update and rollback.
- Never add automatic Defender exclusions or bypass Java installer verification.
  Its console installer requires an interactive terminal and is incompatible
  with provisioning under `--non-interactive`.
- Never stop a router that was not started by I2Pd Browser. Use the
  system service or the router's own tooling instead. Verify creation time,
  executable and installation identity; a PID or screen name alone is insufficient.
- Never commit keys, `netDb/`, peer profiles, logs, `i2p-java/data/`,
  `vendor/`, `browser/`, or `i2pd-browser.conf`. Keep `.gitignore` coverage
  for local environment and keystore files. Never paste secrets, private keys,
  router identities, or unredacted logs into public issues, pull requests,
  discussions, CI logs, or documentation.
- Report vulnerabilities privately as described in `.github/SECURITY.md`;
  keep issue forms and the private vulnerability report form aligned with the
  policy. Do not publish advisories, request CVEs, or modify remote GitHub
  security settings without explicit authorization.
- Preserve copyrights and licenses. The project is BSD-3-Clause; the
  routers, Firefox ESR, and NoScript keep their own terms.

## Testing and evidence

- Distinguish static analysis, syntax checks, unit tests, a real build,
  and a runtime smoke test. Do not claim one as another.
- Run the i18n test for catalog, locale-selection, installer, or build-message
  changes when execution is authorized. For a static-only task, parse and review
  tests but do not execute them; report behavioral validation as not run.
  Run PowerShell tests only when execution is authorized and `pwsh` exists.
- Run `bash -n`, `shellcheck`, and `shfmt -d` after shell changes. Do
  not add a lint dependency the repository does not already assume.
- Validate JSON with `jq`, and inspect the final diff with
  `git diff --check` and `git status`. The repository `.yamllint` extends the
  default rules to permit unbreakable inline mapping values such as full
  action commit SHAs; do not add other rule exceptions.
- A successful syntax check is not proof that Firefox starts, that
  policies apply, or that the router reaches the I2P network. State
  what was not run.

## Pre-existing changes and delivery

Inspect `git status`, `git diff`, and ignored generated files before
editing. Preserve unrelated work and user data. Do not run
`git clean`, delete `browser/`, `vendor/`, or `i2p-java/data/`, or reset
files without explicit authorization. Do not commit or push unless
asked. If an existing instruction or skill is useful, improve it in
place rather than replacing it.

## Localization conventions

- User-visible script text belongs in `locales/*.properties`; use a
  stable dotted key and keep the four catalogs key-for-key identical.
- Catalogs are UTF-8 data files. Do not source, dot-source or evaluate
  them; use `i18n_message` in Bash and `Get-I18nMessage` in
  PowerShell.
- Preserve technical identifiers, commands, paths, protocols and
  configuration values. Use `{0}`, `{1}`, and so on for interpolated
  values.
- Update both `lib/i18n.bash` and `lib/i18n.ps1`, documentation, and
  the i18n tests when adding a locale or changing locale selection.
- Do not loosen Firefox preferences, policies, proxy controls, update
  restrictions or telemetry restrictions for localization.

See `localization-maintenance` for the full procedure.

## Continuous Agent & Skills Maintenance

This requirement applies to every agent and tool that changes this repository.

> Agent instructions and skills are living repository artifacts.
>
> Every repository modification MUST include an agent/skills synchronization step.
>
> Before completing any task, inspect the applicable AGENTS.md and SKILL.md files, update the affected instructions, and validate their consistency with the implementation.
>
> A code change without the corresponding agent knowledge maintenance is considered incomplete.
>
> Never claim completion when the synchronization step has been skipped or has failed.

After any repository modification (including code, configuration, dependencies,
tests, workflows, or documentation), make one complete synchronization review:

1. Inspect all applicable `AGENTS.md` files, tool-specific agent instructions,
   and `.agents/skills/**/SKILL.md`, `.github/skills/**/SKILL.md`, and
   `.claude/skills/**/SKILL.md` files. Also check repository instructions for
   other agent tools, such as `.github/agents/*.agent.md` and Cursor rules.
2. Map changed paths and behavior to the existing agents and skills by their
   scope, triggers, procedures, validation commands, and references. Update
   every affected instruction and any reusable finding that improves future
   work; remove stale or contradictory details.
3. Update an existing skill when its scope matches and its procedure, facts,
   assumptions, examples, commands, or validation changed. Create a skill only
   when recurring work has a distinct reusable workflow not covered by an
   existing skill. Keep agent roles and skill scopes linked and non-duplicative.
4. Keep each specialized agent's triggers, workflow, delegation/validation
   expectations, and final report aligned with its related skills. Preserve
   skill frontmatter and Agent Skills compatibility.
5. Validate changed instruction files for readable Markdown, required
   headings/frontmatter, and working repository-relative links. Run
   `perl scripts/validate-agent-knowledge.pl --scope worktree` after synchronization.
   The validator checks Git change coverage and structural consistency; human
   review must still confirm that the update is semantically relevant.
6. If synchronization or validation cannot be completed, fix it or report the
   exact limitation and mark the task incomplete. Do not silently omit it.

Avoid maintenance loops: perform one full review at the end of a task, and
repeat only if that review finds an error that is corrected. Changes to this
policy, an agent, or a skill require checking the complete instruction/skill
system for consistency.

### Shared Agent Knowledge Validation Contract

Use `perl scripts/validate-agent-knowledge.pl --scope worktree` for local
changes and `prove tests/agent_knowledge_validator/test_validator.pl`
for its contract tests. The validator requires Perl 5.14+ (JSON::PP core) and Git, uses only
core Perl modules, and publishes contract version `1.0.0`. All
adopting repositories share the same CLI, AK001-AK006 identifiers, output
schema, and exit codes (`0` pass, `1` policy failure, `2` execution/configuration
error). To compare committed revisions locally, pass both with
`--scope range --base BASE_REF --head HEAD_REF`; compare from their merge base.

Read [Agent Knowledge Validation Contract](docs/agent-knowledge-validation.md)
for the complete rules, JSON schema, optional repository configuration,
warning semantics, and extension process. AK004 and AK006 can require human
review; their warnings do not prove or disprove semantic correctness. Keep the
canonical script and black-box Perl suite byte-identical across adopting
repositories. Repository-specific requirements belong in the documented TOML
configuration or a stable `AKX...` extension, never in a private fork of the
shared rules. All repository-defined workflows are manual-only and their jobs
require both `github.actor` and `github.triggering_actor` to match
`github.repository_owner`.
Do not add push, pull request, schedule, workflow-call, or other event triggers.
The owner can start them from Actions or `gh workflow run`; a non-owner dispatch
or re-run skips every job before checkout or runner work. The test workflow
executes offline fixtures in disposable runners, with no real browser/router
startup. The agent workflow runs the contract tests and
explicit range or worktree validation and does not edit files or require secrets.
Range mode needs base/head revisions (the workflow defaults head to checked-out
HEAD); clean worktree validation does not inspect committed change coverage.

### Mandatory Definition of Done

- [ ] Repository changes implemented.
- [ ] Relevant agent instructions reviewed.
- [ ] Relevant skills reviewed.
- [ ] Affected AGENTS.md / SKILL.md files updated.
- [ ] Obsolete knowledge removed.
- [ ] New reusable knowledge incorporated.
- [ ] Agent and skill references validated.
- [ ] Automated maintenance checks passed.
- [ ] Final synchronization status reported.

Every final report must contain **Agent & Skills Synchronization** and state
agents reviewed, skills reviewed, instruction files updated, reusable knowledge
added/corrected, validations actually run, and a final `PASS` or `FAIL` status.
An unavailable check must be reported as not run, never as passed.

## GitHub security integration

- Keep repository-defined workflows manual-only: `workflow_dispatch` with
  both `github.actor` and `github.triggering_actor` gated to
  `github.repository_owner` before checkout. Do not add push, pull request,
  schedule, or reusable-workflow triggers without explicit owner authorization.
  Keep actions pinned to full commit SHAs with adjacent version comments,
  explicit read-only job permissions, timeout limits, concurrency controls,
  and `persist-credentials: false`.
- `.github/dependabot.yml` covers only `github-actions`; Firefox ESR,
  NoScript, i2pd, and I2P (Java) are dynamic upstream downloads, not manifest
  dependencies. Do not invent package manifests or dependency-submission data
  for them. SHA-pinned actions do not generate Dependabot alerts, so use
  version-update pull requests and manual upstream advisory review.
- CodeQL default setup is administered remotely; verify its state and
  languages with the API before changing or describing it. When configured, it
  must not be combined with a tracked advanced CodeQL workflow. CodeQL has no
  official Bash, PowerShell, or Perl support; do not configure unsupported
  languages or present ShellCheck/PSScriptAnalyzer as equivalent security
  analyzers. Dependency Review is available through the manual owner-gated
  workflow for explicit base/head revisions; no license policy is defined.
- Secret scanning and push protection, private vulnerability reporting,
  Actions permission defaults, and branch rulesets are remote settings.
  Document exact administrative steps and `gh api` commands in
  [security and maintenance](docs/security-and-maintenance.md#github-security-configuration-and-administration)
  and `.github/SECURITY.md`; do not claim a remote setting is active without
  verifying it, and do not change it without authorization. Keep public
  forms linked to the policy so the private contact fallback remains visible
  when GitHub disables the report form. Artifact
  attestations and published SBOM require a real release pipeline and are not
  applicable to the current local-build distribution model.

See [security and maintenance](docs/security-and-maintenance.md) for download
trust, bundle manifests, local maintenance warnings, recovery, compatibility,
accessibility, vulnerability management, and performance evidence
requirements.

## Specialized skills

Use these instead of re-deriving project details:

| Skill | Use when |
| --- | --- |
| [agent-maintenance](.agents/skills/agent-maintenance/SKILL.md) | Changing repository agent instructions, skills, or maintenance enforcement. |
| [firefox-esr-bundling](.agents/skills/firefox-esr-bundling/SKILL.md) | Changing the Firefox ESR download, extraction, profile, or bundle layout. |
| [i2p-router-integration](.agents/skills/i2p-router-integration/SKILL.md) | Changing router detection, lifecycle, backend config, or vendored routers. |
| [privacy-and-leak-audit](.agents/skills/privacy-and-leak-audit/SKILL.md) | Reviewing Firefox or router changes for clearnet leaks and weakened controls. |
| [cross-platform-installers](.agents/skills/cross-platform-installers/SKILL.md) | Editing installers, `.cmd` shims, PowerShell ports, or CLI behavior. |
| [browser-build-validation](.agents/skills/browser-build-validation/SKILL.md) | Validating a build change or deciding what evidence is required. |
| [localization-maintenance](.agents/skills/localization-maintenance/SKILL.md) | Adding or changing user-visible text, catalogs, or locale selection. |
| [github-security-integration](.agents/skills/github-security-integration/SKILL.md) | Managing security policy, vulnerability reporting, Dependabot, dependency review, CodeQL status, secret scanning, or GitHub Actions hardening. |
