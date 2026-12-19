# I2Pd Browser

This is a script-based builder of the I2Pd Browser for Linux and
Windows, supporting x86_64, i686 and arm64 (aarch64) architectures.
Any contribution is highly appreciated.

On Linux, Mozilla no longer publishes 32-bit (i686) Firefox ESR builds
in the current branch, so the default product cannot be resolved there.
Mozilla does not provide updates beyond ESR 140 for 32-bit Linux. A legacy
`ESR_PRODUCT=firefox-esr-latest` selector is not a guarantee of a maintained
32-bit release; check upstream support before use. Prefer a supported 64-bit
platform. See [compatibility and maintenance](docs/security-and-maintenance.md).

The I2Pd Browser is a pre-configured version of Firefox ESR for use on
the I2P network. It works against a generic "I2P router" abstraction,
so it can use either of the two supported router implementations, from
a system installation or from a managed (vendored) copy.

## Supported I2P routers

| Backend    | Implementation | Default HTTP proxy | Default SOCKS | Console               |
|------------|----------------|--------------------|---------------|-----------------------|
| `i2pd`     | C++            | 127.0.0.1:4444     | 127.0.0.1:4447| http://127.0.0.1:7070/|
| `i2p-java` | Java (I2P)     | 127.0.0.1:4444     | 127.0.0.1:4447| http://127.0.0.1:7657/|

The HTTP and SOCKS ports are intentionally normalized so the Firefox
configuration does not depend on the selected router. The router
console deliberately keeps each implementation's native port.

`i2pd` remains the default backend for compatibility with existing
installations.

## Features

- **Languages**: The installer, router manager, Firefox ESR build
  messages and launchers support English (`en-US`), Spanish (`es-ES`),
  Russian (`ru`) and Simplified Chinese (`zh-CN`).
- **Choice of I2P router**: `i2pd` (C++) or I2P (Java), selected once
  during installation and stored for later commands.
- **Auto-detecting system architecture**: The builder configures
  Firefox for the detected architecture.
- **Pre-configuring Firefox**: Firefox is pre-configured for use with
  I2P, including the required proxy settings.
- **Aggressive hardening profile**: Non-essential browser capabilities
  are disabled by default to minimize attack surface on Firefox ESR.
- **NoScript extension**: The builder downloads and installs the
  NoScript extension for added security.
- **Checksum verification**: Ensures the integrity of the downloaded
  Firefox package.
- **Vendored router configuration**: A maintained configuration is
  shipped for each backend.
- **Self-modifying .desktop file**: Supports relocation and
  registration as a desktop application.

## Dependencies

Common dependencies:

- **curl**: Used for downloading Firefox.
- **tar** and support for xz/bzip2: For extracting Firefox archives.
- **jq**: Required for generating and validating browser policies.
- **unzip**: Required on Linux for checking the NoScript ZIP and manifest.
- **sha512sum** and standard GNU text tools: Required by the Linux builder.
- **screen**: Required for managing detached router sessions.

Backend specific dependencies:

- **i2pd (C++)**: the `i2pd` package. No Java runtime is required.
- **I2P (Java)**: a Java runtime and the I2P router package (or an I2P
  installation in `/usr/share/i2p`). `i2pd` is not required.

Installation examples:

```sh
# i2pd
sudo apt install i2pd screen curl tar jq unzip xz-utils bzip2

# I2P (Java)
sudo apt install i2p default-jre-headless screen curl tar jq unzip xz-utils bzip2
```

The installer can also install the missing packages for the selected
backend with `--install-deps` (using the system package manager).

On Windows the same operations are provided by the PowerShell scripts
(`install.ps1`, `i2pd/i2pd.ps1`, `i2p-java/i2p-java.ps1`), run through
the matching `.cmd` launchers (`install.cmd`, `i2pd\i2pd.cmd`,
`i2p-java\i2p-java.cmd`); they use `winget` for dependencies.

With `--install-deps` the installer installs the missing router packages
for the selected backend: `winget` on Windows, and on Linux Homebrew
(`brew`) when available, otherwise the distribution package manager
(`apt`, `dnf`, `pacman` or `zypper`). This is opt-in.

Instead of using a system package, the installer can download a managed
copy of the latest stable router release into `vendor/` with
`--router-source=vendored` (see below).

## Installation

1. Clone or download this repository:

	```sh
	git clone https://github.com/daviduhden/i2pd-browser.git
	```

2. Run the installer from the repository root:

	```sh
	cd i2pd-browser
	./install.bash
	```

	It asks which I2P router to use and where to get it from:

	```
	Select I2P router:

	  1) i2pd (C++)
	  2) I2P (Java)

	Choice [1]:
	Select I2P router source:

	  1) system packages (already installed)
	  2) vendored (download the latest stable release)

	Choice [1]:
	```

	The source question is only asked on the first interactive install;
	the answer is stored in `i2pd-browser.conf`.

3. Build the pre-configured Firefox if the installer did not do it, or
   rebuild it at any time:

	```sh
	cd build
	./build.bash
	```

	The builder stages the new bundle and publishes it only after the
	layout and proxy policy validate. Rebuilding preserves
	`browser/data/`, so bookmarks, history, cookies, logins and
	extensions survive; remove that directory explicitly if you want a
	clean profile.

4. Start the browser with the desktop entry:

	```sh
	cd ../
	./start-i2pd-browser.desktop
	```

### Non-interactive installation

The backend can be selected without prompting, for CI, scripts and
package builds:

```sh
./install.bash --i2p-router=i2pd
./install.bash --i2p-router=i2p-java

# Select the language explicitly (the same option works on Windows):
./install.bash --language=es-ES --i2p-router=i2pd
./install.bash --language=ru --non-interactive
./install.bash --language=zh-CN --no-browser

# Use a managed copy of the latest stable router release instead of a
# system installation:
./install.bash --i2p-router=i2pd --router-source=vendored
./install.bash --i2p-router=i2p-java --router-source=vendored
```

Additional options:

- `--i2p-router=NAME`: select the backend (`i2pd` or `i2p-java`).
- `--language=LANG`: select `en-US`, `es-ES`, `ru` or `zh-CN`.
- `--router-source=SRC`: use the system install (`system`, default) or
  a managed copy downloaded by I2Pd Browser (`vendored`).
- `--non-interactive`: never prompt; use the stored or default values.
- `--no-browser`: do not build the Firefox ESR bundle.
- `--no-start`: do not start the router after install/configure.
- `--install-deps`: install missing router packages (opt-in).
- `--no-install-deps`: do not install missing router packages (default).

## Managing the router

The installer is also the router manager:

```sh
./install.bash status     # Show the selected router and its state
./install.bash start      # Start the selected router
./install.bash stop       # Stop the router started by I2Pd Browser
./install.bash restart    # Restart the managed router
./install.bash console    # Open the backend's router console
./install.bash detect     # List the detected backends
```

The per-backend launchers are still available and behave as before:

```sh
./i2pd/i2pd.bash             # Start i2pd (C++)
./i2p-java/i2p-java.bash     # Start I2P (Java)
```

The router is never stopped if it was started outside I2Pd Browser
(for example by a system service); in that case you are told to use
the system service or the router's own tooling.

## Changing the backend

The selection is stored in `i2pd-browser.conf` in the repository root.
Change it with:

```sh
./install.bash configure --i2p-router=i2p-java
./install.bash configure --i2p-router=i2pd
```

When switching, the previously managed instance is stopped, the new
backend configuration is generated, the selection is persisted and the
new router is started and checked. Router data (keys, netDb, ...) is
never migrated between backends; they are independent.

## Language and localization

The language is selected in this order: an explicit `--language`
argument, the `I2PD_BROWSER_LANGUAGE` value in `i2pd-browser.conf`,
the `I2PD_BROWSER_LANGUAGE` environment variable (the legacy
`language` variable is also accepted for builder compatibility), the
operating system UI locale, then English. Linux evaluates `LANGUAGE`
(as an ordered colon-separated list), `LC_ALL`, `LC_MESSAGES` and
`LANG`; Windows uses the .NET user UI culture. Unsupported system
locales fall back to English. An explicitly supplied unsupported
locale fails with an error.

Use the same management command to persist a later change without
changing the router, user profile, keys or router data:

```sh
./install.bash configure --language=en-US
./install.bash configure --language=es-ES
./install.bash configure --language=ru
./install.bash configure --language=zh-CN
```

```powershell
.\install.ps1 configure --language=en-US
.\install.ps1 configure --language=es-ES
.\install.ps1 configure --language=ru
.\install.ps1 configure --language=zh-CN
```

On a first interactive install the language is requested before the
router. Non-interactive invocations never prompt. The installer stores
the normalized BCP 47 identifier alongside the existing router
selection and preserves unrelated configuration lines.

Firefox ESR is obtained from Mozilla's official localized ESR
distribution for the selected language. The build verifies the exact
locale path in Mozilla's `SHA512SUMS`, rejects a final download URL
whose locale does not match the request, writes
`intl.locale.requested` to the portable profile, and records the
locale. A locale change rebuilds only when that marker does
not match; it does not alter the hardened preferences, policies,
proxies, update settings or telemetry restrictions. A rebuild may
refresh the NoScript download. The builder also accepts
`--language=LANG` and retains the historical `language` environment
variable.

i2pd's console language is controlled by i2pd itself and is not
overwritten. I2P Java's console has its own native localization and
the project starts it with an isolated configuration directory; this
project does not modify a system I2P installation's global language
settings. Consequently, console localization is available only where
the installed router version provides it.

Translation catalogs live in `locales/*.properties`, use UTF-8, and
are data only (they are never executed). Add a language by copying
`en-US.properties`, preserving every key, using BCP 47 normalization
in both `lib/i18n.bash` and `lib/i18n.ps1`, and extending
`tests/test-i18n.bash` and `tests/test-i18n.ps1`. Missing keys fall
back to English; catalog parity is checked by the tests.

## Windows

The same backend abstraction is available as PowerShell scripts, each
with a `.cmd` launcher that is not subject to the execution policy,
prefers PowerShell 7 (`pwsh`) when present, falls back to Windows
PowerShell, and bypasses the policy for its own invocation:

```bat
install.cmd
install.cmd --i2p-router=i2p-java
i2pd\i2pd.cmd
i2p-java\i2p-java.cmd
```

The equivalent explicit PowerShell invocations are also supported:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1
powershell -ExecutionPolicy Bypass -File install.ps1 --i2p-router=i2p-java
powershell -ExecutionPolicy Bypass -File i2pd/i2pd.ps1
powershell -ExecutionPolicy Bypass -File i2p-java/i2p-java.ps1
```

On Windows the router is started as a hidden background process and a
PID file is used instead of `screen`. The Firefox bundle is built with
`build/build.ps1` or the `build\build.cmd` shim, for example
`build\build.cmd --language=en-US`, and launched with
`browser/start-i2pd-browser.cmd` or `browser/start-i2pd-browser.ps1`
from the generated bundle. The files under `build/scripts/` are source templates,
not runnable browser installations.

The installer does not add Windows Defender exclusions. If Defender flags a
download, investigate the detection and verify the release before proceeding.
Do not assume every detection is a false positive. Any administrator-managed
exclusion is an explicit system security decision outside normal installation.

## Configuration layout

```
lib/
  router.bash / router.ps1        Shared I2P router abstraction
  backends/
    i2pd.bash / i2pd.ps1          i2pd (C++) specific logic
    i2p-java.bash / i2p-java.ps1  I2P (Java) specific logic
i2pd/                            Vendored i2pd configuration + launcher
i2p-java/
  config/                        Vendored I2P (Java) configuration
  data/                          Effective config + runtime state (ignored)
  i2p-java.bash / i2p-java.ps1   Launcher
vendor/                          Managed router builds (ignored)
```

- `install.bash` and `install.ps1` are the installers and managers.
- `build/build.bash` and `build/build.ps1` build the Firefox bundle.
- Every PowerShell entry point has a sibling `.cmd` launcher
  (`install.cmd`, `build\build.cmd`, `i2pd\i2pd.cmd`,
  `i2p-java\i2p-java.cmd`, `build\scripts\start-i2pd-browser.cmd`) that
  bypasses the execution policy for its own invocation.

- `i2pd/` keeps its configuration and runtime state together, which is
  the historical behaviour of this project.
- The I2P (Java) backend keeps the vendored configuration in
  `i2p-java/config/` and the effective configuration plus runtime state
  in `i2p-java/data/`. The launcher passes `-Di2p.dir.config` to the
  router, so the user's global `~/.i2p` is never touched.
- Generated state (`i2p-java/data/`, i2pd `netDb/`, keys, logs) is
  ignored by Git and must not be committed.

All vendored files contain only the values I2Pd Browser must control
explicitly. Router state, keys, identities and caches are never
vendored.

## Ports

| Service        | i2pd              | I2P (Java)        | Used by Firefox |
|----------------|-------------------|-------------------|-----------------|
| HTTP proxy     | 127.0.0.1:4444    | 127.0.0.1:4444    | yes             |
| SOCKS proxy    | 127.0.0.1:4447    | 127.0.0.1:4447    | no              |
| Router console | 127.0.0.1:7070    | 127.0.0.1:7657    | no              |
| SAM bridge     | 127.0.0.1:7656    | not started       | no              |

All services listen on the loopback interface only. No administrative
interface or proxy is exposed to the LAN.

Firefox uses the selected router's loopback HTTP proxy endpoint (default
`127.0.0.1:4444`) and never falls back to a direct connection:
`network.proxy.failover_direct` is locked to `false`.

Proxy endpoints can be changed per invocation with `ROUTER_HTTP_PROXY_HOST`,
`ROUTER_HTTP_PROXY_PORT`, `ROUTER_SOCKS_PROXY_HOST`, and
`ROUTER_SOCKS_PROXY_PORT`. Bind hosts are restricted to `127.0.0.1`,
and ports must be between 1 and 65535. The installer passes these values to the
selected router and rebuilds an existing Firefox bundle when its generated
policy does not match. Both builders rewrite the generated HTTP and SSL proxy
policies to the selected HTTP endpoint, replacing the template default.
Because these are environment overrides, provide them again when starting or restarting a router from a later command.
The defaults remain HTTP 4444 and SOCKS 4447. See
`docs/configuration-and-source-map.md` for the affected files.

## Additional information

- To stop the router you can also use the console page of the selected
  backend (see the table above).
- The pre-compiled i2pd binaries available for Unix-like operating
  systems such as Linux and *BSD do not have built-in support for UPnP
  by default, which makes it very inconvenient for client use. If you
  want UPnP to work you need to compile I2Pd yourself. For more
  information refer to the
  [official documentation](https://i2pd.readthedocs.io/en/latest/devs/building/unix/).

## Troubleshooting

- **The router is not detected.** Check `./install.bash detect` and
  install the missing backend (`--install-deps`).
- **The browser cannot connect.** Confirm the router is running with
  `./install.bash status` and that the HTTP proxy port (4444) is
  reachable. The proxy may take a moment to start after the router
  starts.
- **The router is "misconfigured".** A runtime dependency is missing
  (for example `screen`, or `java` for the Java backend).
- **Wrong backend selected.** Change it with
  `./install.bash configure --i2p-router=<i2pd|i2p-java>`.
- **Browser changes do not appear.** The installer warns when build
  inputs are newer than the bundle; rebuild explicitly with
  `cd build && ./build.bash` (or `build\build.cmd` on Windows).

## Licensing

The scripts and configuration files in this repository are licensed
under the BSD 3-Clause "New" or "Revised" License; see the `LICENSE`
file.

The routers downloaded or used by these scripts keep their own terms:

- [i2pd](https://github.com/PurpleI2P/i2pd/) is licensed under the BSD
  3-Clause "New" or "Revised" License.
- [I2P (Java)](https://github.com/i2p/i2p.i2p/) is public domain except
  for the components listed in its `LICENSE.txt`; for example the
  I2PTunnel HTTP and SOCKS proxies (used by this project) are GPLv2 or
  later with an exception, I2PSnark and SusiDNS/SusiMail are GPLv2 or
  later, and several bundled third-party libraries keep their own
  licenses.

The Firefox ESR bundle and the NoScript extension downloaded by the
builder are subject to their own terms and conditions.

## Security maintenance and validation

Automatic Firefox updates remain disabled. Rebuild explicitly to receive
security updates, after closing every Firefox instance using the portable
profile. Build locks and profile checks refuse unsafe concurrent operations;
do not delete locks without first investigating their owner. Staging is not a
substitute for a separate backup of important profile data.

Managed I2P Java installation requires `I2P_INSTALLER_SHA512`, containing the
trusted SHA-512 digest of the exact installer, obtained independently. The
installer refuses to execute an unverified JAR. Its console installation is
interactive and cannot be combined with `--non-interactive`; install the router
manually first for unattended use. Firefox/i2pd checksums and NoScript structural
checks are not independent signature authentication. A fixed NoScript artifact
can be selected with `NOSCRIPT_XPI_URL` (official AMO HTTPS file URL only) and
a trusted `NOSCRIPT_SHA512`; floating latest remains the default.

Security vulnerabilities are handled privately through the channel described
in the [security policy](.github/SECURITY.md), which prefers GitHub Private
Vulnerability Reporting when the repository administrator has enabled it. Do
not disclose vulnerabilities, credentials, private keys, or router identities
in public issues, pull requests, discussions, or logs. Published advisories are
listed in the repository's **Security and quality** tab.

See [security, maintenance, and compatibility](docs/security-and-maintenance.md)
for the update procedure, artifact trust boundaries, platform matrix, recovery,
accessibility limitations, performance evaluation, vulnerability management,
and GitHub security administration. See [contributing](CONTRIBUTING.md) for
static versus behavioral validation. The agent-knowledge workflow is
manual-only and can inspect an explicit Git range; it is not an automatic pull
request check. Dependabot version updates for pinned workflow actions are
configured in `.github/dependabot.yml`; review the resulting pull requests and
run the relevant manual checks before merging.

## Manual CI

The repository owner can run **Actions → Tests (Linux and Windows) → Run
workflow** to execute the offline suites on Ubuntu and on Windows with
PowerShell 5.1 and 7. There are no automatic push, pull request, or scheduled
triggers. Jobs require both the original and re-run actors to be the repository
owner; other actors' jobs are skipped. The agent-knowledge and dependency-review
workflows use the same restriction. See [contributing](CONTRIBUTING.md) for
coverage and commands.
