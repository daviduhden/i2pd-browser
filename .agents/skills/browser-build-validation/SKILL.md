---
name: browser-build-validation
description: Validate Firefox ESR bundle changes and report honest evidence. Use after editing the build, preferences, policies, launchers, installers, or localization, and when deciding whether a build was actually tested.
---

# Browser build validation

## When to use

Use this skill after a change to the build pipeline, Firefox
configuration, profile seed, launchers, installers, or localization.
It separates static analysis, syntax checks, unit tests, a real bundle
build, and a runtime smoke test. Do not collapse those categories into
"tested".

## Validation levels

### 1. Static and syntax

No network, no generated bundle:

```sh
git diff --check
git status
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
```

On a host with PowerShell, parse every `.ps1` and run the PowerShell
test:

```powershell
$files = Get-ChildItem -Recurse -Filter *.ps1 | ForEach-Object FullName
foreach ($file in $files) {
    $tokens = $null; $errors = $null
    [void][System.Management.Automation.Language.Parser]::ParseFile(
        $file, [ref]$tokens, [ref]$errors)
    if ($errors) { $errors | ForEach-Object Message; exit 1 }
}
pwsh -NoProfile -File tests/test-i18n.ps1
```

### 2. Unit tests

```sh
bash tests/test-i18n.bash
pwsh -NoProfile -File tests/test-i18n.ps1   # if available
```

The i18n suites cover catalog key parity, locale normalization, selection
precedence, fallback, config preservation, and the presence of
`intl.locale.requested` in both builders. They do not test Firefox,
downloads, policies, router lifecycle, or launchers.

### 3. Real build

Only when the task needs a bundle and network access is allowed. The
builders download Firefox ESR and NoScript, extract or install Firefox,
stage in `.browser-build/`, and publish to `browser/`. They preserve the
existing `browser/data/` profile. Use a disposable clone or a backed-up
profile; never test on a user's only installation.

```sh
cd build
./build.bash --language=en-US
cd ..
```

Windows, from the repository root:

```bat
build\build.cmd --language=en-US
```

`build/build.ps1` accepts `--language` and `--help`; pass arguments
through `Main @args`. If `pwsh` is unavailable, do not claim the
PowerShell build was exercised.

### 4. Bundle inspection

After a successful build:

```sh
test -x browser/firefox
test -f browser/data/user.js
grep -q 'intl.locale.requested' browser/data/user.js
test "$(cat browser/.i2pd-browser-locale)" = en-US
expected="${ROUTER_HTTP_PROXY_HOST:-127.0.0.1}:${ROUTER_HTTP_PROXY_PORT:-4444}"
jq --arg expected "$expected" -e '
  .policies.Proxy.Mode == "manual" and
  .policies.Proxy.Locked == true and
  .policies.Proxy.HTTPProxy == $expected and
  .policies.Proxy.SSLProxy == $expected and
  .policies.Proxy.UseProxyForDNS == true and
  .policies.Proxy.Passthrough == ""
' browser/distribution/policies.json
test -f browser/defaults/pref/autoconfig.js
test -f browser/i2pd-browser.cfg
test -f browser/browser/override.ini
test -f browser/i18n.bash
test -f browser/i18n.ps1
test -f browser/locales/en-US.properties
head -c 2 browser/browser/extensions/\
{73a6fe31-595d-460b-a920-fcc0f8843232}.xpi | grep -q PK
```

On Windows, use `browser\firefox.exe` and the equivalent `Test-Path`
checks. If the build claims locale verification, compare the final URL
locale and the marker; do not trust the marker alone.

### 5. Runtime smoke test

This requires a running or startable router and a display, and it can
contact the I2P network. Do not run it as a substitute for static
checks, and do not browse clearnet to prove a leak.

```sh
./install.bash status
./install.bash detect
./browser/start-i2pd-browser.bash --help
```

`--help` prints launcher usage without starting Firefox, preparing IBus,
writing logs, or updating desktop entries. It does not prove that the browser
executable works. Starting Firefox normally or starting a router is a separate
action; record it only if actually performed. There is no automated
post-build smoke test in this repository.

## Static-only tasks

When the user authorizes only static analysis, write and inspect regression
tests but do not execute them: the suites create temporary files and exercise
production functions. Run syntax, lint, format-diff, JSON and workflow checks
instead; the read-only knowledge validator is also available. Report every
behavioral suite, real build and runtime check as not run. Never label test
authoring as passing tests.

## Inspecting failed manual runs

Select the repository from its configured Git remote and pass `--repo OWNER/REPO`
to `gh run list` and `gh run view --log-failed`. In a fork with an upstream
remote, gh's default repository may select upstream rather than the push target.
Read the failing job and step before changing YAML: successful parsing does not
prove PowerShell persistence works. Exercise the native offline suites locally
when a runtime is available, and distinguish PowerShell on Linux from Windows
PowerShell 5.1 or a real Windows job. Do not automatically dispatch or rerun a
workflow while investigating; preserve the manual owner-only gates.

## Evidence rules

- State the exact commands, host platform, and whether `pwsh` was
  available.
- Do not say "build passes" if only `bash -n`, `shellcheck`, or
  `tests/test-i18n.bash` ran.
- Do not say "privacy verified" without inspecting the generated
  policies and prefs, and without a runtime test if traffic behavior is
  claimed.
- Do not say "PowerShell tested" without a PowerShell parser or run.
- Report failures and unrun checks explicitly.

## Common problems

- **Manual workflows, no Makefile.** The owner-only test matrix runs six Bash
  suites and the Perl contract on `ubuntu-latest`, and four native suites on
  `windows-2025` under PowerShell 5.1 and 7 after parsing source. The separate knowledge workflow
  validates explicit ranges or a worktree. Neither runs real browsers or routers.
  Both original and re-run actors must equal the owner. A clean worktree
  validation does not inspect committed proposal coverage.
- **Build is network-dependent and destructive to the generated
  bundle.** Staging protects the published tree, and the profile is
  preserved, but a failed build can leave `.browser-build/` or
  `.browser-old/`.
- **Stale source edits.** A bundle is not rebuilt automatically when
  `build/preferences/` changes; the installer checks the binary and
  locale marker and now warns when build inputs are newer. Rebuild
  explicitly after changing build inputs.
- **PowerShell argument trap.** A bare `Main` call drops `$args`; use
  `Main @args`.
- **Marker timing.** The locale marker is written in staging and
  published only after layout and proxy validation. Do not move it
  earlier.
- **NoScript checks.** ZIP integrity, a unique bounded manifest, expected ID,
  numeric version and Gecko compatibility are checked. These do not establish
  independent signature authenticity or prove activation in Firefox.
- **Checksum scope.** SHA-512 covers the Mozilla archive/installer.
  It does not authenticate the checksum origin or cover NoScript.
- **No version pin.** Two builds at different times can use different
  Firefox or NoScript versions.

## References

- `build/build.bash`, `build/build.ps1` - build pipelines.
- `build/preferences/**` - prefs, policies, autoconfig.
- `build/scripts/**` - launchers.
- `tests/` - i18n, proxy-policy, router/build safety and validator contract suites.
- `README.md` - user-facing build and troubleshooting notes.
- `docs/configuration-and-source-map.md` - tracked config inputs and generated bundle outputs.
- Related skills: `firefox-esr-bundling`, `privacy-and-leak-audit`,
  `cross-platform-installers`.

## Maintenance & Continuous Learning

After using this skill to modify the repository, review this skill and the
applicable `AGENTS.md` and agent instructions once at task end. Update this skill
when its procedures, tools, configuration, project facts, assumptions, examples,
or validation steps have changed or when implementation work produced reusable
knowledge. Correct instructions that proved wrong, remove obsolete details, and
keep references and repository-relative paths valid. Avoid notes tied only to one
execution. If another agent or skill owns the affected procedure, update or link
that source rather than duplicating it. Run `perl scripts/validate-agent-knowledge.pl --scope worktree` after synchronizing. Its structural checks
do not judge semantic relevance; review that manually. Report the synchronization
result and checks actually run in the final response. If synchronization cannot
be completed, state why and mark the task incomplete.
