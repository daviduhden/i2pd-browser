# Security Policy

## Supported versions

I2Pd Browser does not publish versioned releases or maintained release
branches. Security fixes target the latest commit on the default branch
(`main`) of
[daviduhden/i2pd-browser](https://github.com/daviduhden/i2pd-browser).
Older commits, forks, and locally modified bundles do not receive security
updates.

The project downloads or uses maintained upstream components: Firefox ESR,
NoScript, i2pd, and I2P (Java). Their security support and update policies
belong to their upstream projects. See
[security and maintenance](../docs/security-and-maintenance.md) for the
supported target matrix and upstream support limits. Obsolete upstream
branches are not kept secure by this project.

## Scope

In scope:

- Installer, router manager, builder, launcher, and configuration scripts
  under the repository root, `lib/`, `build/`, `i2pd/`, and `i2p-java/`.
- Firefox ESR preferences, enterprise policies, AutoConfig, portable
  profile seed, and generated bundle layout.
- Download, checksum, lock, publication, and rollback behavior.
- Repository GitHub Actions workflows and security configuration.

Out of scope:

- Vulnerabilities in upstream Firefox ESR, NoScript, i2pd, I2P (Java), or
  the operating system. Report those to their upstream maintainers, although
  integration problems caused by this project's configuration remain in
  scope.
- Issues that require an already compromised local account, a malicious
  profile or extension installed by the user, or disabling documented
  security controls.
- Spam or social engineering.

## Reporting a vulnerability

Use GitHub Private Vulnerability Reporting:

<https://github.com/daviduhden/i2pd-browser/security/advisories/new>

On GitHub, open the repository's **Security and quality** tab, then
**Advisories**, and select **Report a vulnerability**. The reporting form
uses the structure defined in
[`.github/VULNERABILITY_REPORT.yml`](VULNERABILITY_REPORT.yml).

Do not open a public issue, discussion, or pull request with vulnerability
details. If the private reporting form is unavailable, open a minimal public
issue asking the maintainer for a private reporting channel without
disclosing technical details, affected versions, or reproduction steps.

Include the information needed to reproduce and assess the issue:

- A summary of the vulnerability and the affected component.
- The affected commit, branch, or release revision, and any relevant Firefox,
  NoScript, i2pd, or I2P (Java) versions.
- The operating system, architecture, shell, and runtime version.
- Detailed reproduction steps, a minimal proof of concept or fixture, and
  the security impact.
- Relevant sanitized logs or configuration excerpts.
- Any known mitigation, related public reports, or disclosure constraints.

Do not include private keys, router identities, credentials, personal data,
or other secrets in a report. If a credential may be exposed, revoke or
replace it first and report only its location and remediation status.

## Disclosure and handling

Reports are handled privately through GitHub Security Advisories. The
maintainer reviews and validates the report, discusses remediation with the
reporter, prepares and tests a fix in a temporary private fork when
appropriate, and publishes a GitHub Security Advisory once a remediation is
available. Public issues, pull requests, commits, CI logs, and documentation
must not contain vulnerability details before coordinated disclosure.

Reporters are encouraged to allow time for investigation and remediation
before public disclosure and to coordinate disclosure timing through the
private advisory. This policy does not define response deadlines or a bug
bounty, reward, or compensation program. Credit can be offered in the
published advisory if the reporter accepts it.

## Dependencies and upstream projects

This repository has no package-manager manifests or lock files. Firefox ESR,
NoScript, i2pd, and I2P (Java) are downloaded by the build or installer from
their official origins with the integrity checks documented in
[security and maintenance](../docs/security-and-maintenance.md). Report
vulnerabilities in those upstream components to their maintainers. Report
issues in this project's download origins, integrity checks, configuration,
or packaging here.

## Published security advisories

Published advisories are listed at:

<https://github.com/daviduhden/i2pd-browser/security/advisories>

The maintainer procedure for private reports, advisories, and CVE requests is
documented in
[security and maintenance](../docs/security-and-maintenance.md#vulnerability-management-and-security-advisories).
