# Reusable PHP images

| Docker Hub image | Purpose | Parent |
| --- | --- | --- |
| paha77/php-82-cli | PHP CLI with GD, EXIF, mbstring, ZIP, GMP, BCMath and Europe/Vienna timezone | Official PHP CLI, Debian Bookworm |
| paha77/s2i-ubi9-php82 | Apache/FPM, S2I CLI runner, status endpoints, prelogin | Red Hat UBI 9 PHP 8.2 |
| paha77/php-82-dev | Xdebug, Composer, wait scripts and local UID aliases | Freshly built custom UBI |
| paha77/php-83-cli | Same CLI behavior as 8.4 | Official PHP 8.3 CLI, Debian Bookworm |
| paha77/s2i-ubi10-php83 | Same Apache/FPM and S2I behavior as 8.4 | Red Hat UBI 10 PHP 8.3 |
| paha77/php-83-dev | Same dev tools as 8.4 | Freshly built custom UBI 10 PHP 8.3 |
| paha77/php-84-cli | Same CLI extensions, timezone and user as 8.2 CLI | Official PHP 8.4 CLI, Debian Bookworm |
| paha77/s2i-ubi10-php84 | Apache/FPM, S2I CLI runner, status endpoints, prelogin | Red Hat UBI 10 PHP 8.4 |
| paha77/php-84-dev | Xdebug, Composer, wait scripts and local UID aliases | Freshly built custom UBI 10 PHP 8.4 |

All releases target `linux/amd64` and `linux/arm64/v8` (including M1 Macs).
This repository builds, validates and publishes all three branches; the existing 8.2
repositories and aliases remain in place.

## Security and updates

PHP 8.3 follows the PHP 8.4 build and release path, including UBI 10, pinned
source-built Xdebug, matching fresh UBI parents and both architectures. Its pinned
version and independent security floor are 8.3.37, the
[19 November 2026 security release](https://www.php.net/archive/2026.php#2026-11-19-3).
Its signed EL10 fallback permits only `php-8.3.*` and `php-*-8.3.*` packages.
PHP 8.3 security support ends 31 December 2027.

The branch selector also accepts `83`; local tags include `83-amd64` and
`83-arm64`. There are now nine repositories and eighteen image archives per run.
Before publication, create `php-83-cli`,
`s2i-ubi10-php83` and `php-83-dev` in the selected Docker Hub namespace and grant
the existing token the same metadata and Read, Write & Delete access as for 8.4.
The generated CI matrices, publication, descriptions and retention include 8.3
automatically through `versions.env`.

`versions.env` owns the branch list, PHP minimum/exact official base patches, UBI
bases/generations, Xdebug package names/source version and Composer version. It is a Bash config
with associative arrays (Bash 4+); use the Docker tools wrapper on macOS.
All UBI branches deliberately follow the vendor's `latest` tag. Each new UBI
build uses `--pull --no-cache` and updates packages, so newly triggered workflows
fetch current UBI 9 PHP 8.2 and UBI 10 PHP 8.3/8.4 bases for both architectures.
Dev consumes the matching validated UBI artifact from that run; publication loads
those validated images without rebuilding or resolving another base. CLI PHP
patches and Composer remain pinned, and all PHP security floors remain enforced.
After normal package updates, each UBI build checks the installed PHP against
its configured minimum, expected branch and independent security floor. If it
passes, no alternative repository is contacted. If the version is too old, a
temporary AlmaLinux AppStream repository patches PHP: EL9 for PHP 8.2, EL10 for
PHP 8.3/8.4. This applies even when UBI offers PHP packages that are too old.
The patch is restricted with `includepkgs`: `php-8.2.*`/`php-*-8.2.*` for EL9,
and `php-8.3.*`/`php-*-8.3.*` or `php8.4`/`php8.4-*` for EL10. EL9 modular filtering is bypassed only in the
temporary repository, with version patterns preventing a switch to another PHP
branch. Non-PHP packages and dependencies continue to come from UBI.
Packages must pass GPG signature checks using the bundled
[AlmaLinux signing keys](https://almalinux.org/security/): EL9 fingerprint
`BF18 AC28 7617 8908 D6E7 1267 D36C B86C B86B 3716`, EL10 fingerprint
`EE6D B7B9 8F5B F5ED D9DA 0DE5 DEE5 C11C C2A1 E572`.
No AlmaLinux release/repository RPM is installed. The temporary repository is
removed after the PHP update and is not available to downstream package installs.
Every build checks PHP again after patching and fails if the requirement is still
unmet. Network, package-update and signature errors fail closed; they do not
trigger retries with weaker checks. Wrong branches and broken runtimes also fail.
Dev inherits its matching validated UBI parent; Debian CLI images keep their
pinned official PHP bases. The base OS, S2I runner and image
names remain unchanged; the fallback PHP RPMs are AlmaLinux packages, not Red Hat
packages. See the [AlmaLinux PHP security advisory](https://errata.almalinux.org/10/ALSA-2026-87071.html).

The [PHP advisory](https://www.php.net/archive/2026.php#2026-10-21-5)
requires PHP 8.2.35 and 8.4.27 for CVE-2026-109618 and CVE-2026-109619.
The runtime gate independently enforces those floors and the expected branch,
even if a configured minimum is lowered. PHP 8.2 security support ends
31 December 2026. PHP 8.4 active support ends 31 December 2026 and security support
ends 31 December 2028; see the [upstream schedule](https://www.php.net/supported-versions.php).
The [UBI catalog](https://catalog.redhat.com/en/software/containers/ubi9/php-82/657b0176999f2e3662c8159b)
lists version `1-1792440794`; an amd64 build with package updates still reported
PHP 8.2.33 and failed the security gate. The Red Hat pages for
[CVE-2026-109618](https://access.redhat.com/security/cve/CVE-2026-109618) and
[CVE-2026-109619](https://access.redhat.com/security/cve/CVE-2026-109619)
were inaccessible during implementation. No vendor backport exception is used.
UBI updates packages during build, then must pass the same upstream version floor.
The previously pinned UBI 10 base executed PHP 8.4.24 after updates on both
architectures and failed the floor.
On 22 October 2026, the current UBI 10 `latest` base executed PHP 8.4.27 on both
amd64 and arm64/v8. The subsequent workflow passed both custom UBI 10 jobs.
The remaining dev failure was the unavailable `php8.4-pecl-xdebug` package.
The available PHP 8.3 Xdebug package is not a substitute.
If either architecture lacks a fixed base/package, the workflow fails before login
or publication. Review vendor advisories, update versions.env as needed, and retry
with workflow_dispatch. Never lower the floor merely to get a green build.

Review security releases immediately; weekly refreshes fetch updated OS packages
with no build cache. Version tags should be advanced deliberately after reviewing
vendor changes. Migrate consumers to the separately named 8.4 images only after
extensions, FPM, Composer and CLI runner behavior pass on both platforms. Retain
8.2 images during migration and complete migration before 8.2 EOL. PHP 8.5 images
are deferred: neither UBI 9 nor UBI 10 currently has a `php-85` repository.

## Build and validation

Docker Engine/Desktop with Buildx and a running daemon is the only host dependency.
Docker Desktop supplies emulation. On Linux install binfmt using the same QEMU
setup as CI before running cross-platform checks. A containerized tool wrapper is
provided so Bash/jq need not be installed on the host:

```sh
docker build -t php-image-tools tools
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:/work" -w /work php-image-tools scripts/build.sh
```

Repository-selection tests (no package downloads or Docker socket required):

```sh
docker run --rm -v "$PWD:/work:ro" -w /work php-image-tools scripts/test-php-fallback.sh
```

The default Buildx **docker driver** loads each architecture under its own local
tag: `local/php-{cli,ubi,dev}:{82,83,84}-{amd64,arm64}`. The dev build consumes
that exact branch and architecture's local UBI tag, never Docker Hub latest.
For a single image, `scripts/build.sh KIND BRANCH ARCH` selects `cli`, `ubi` or
`dev`, a configured branch (`82`, `83` or `84`), and `amd64` or `arm64`. Run this through
the same Docker tools wrapper. A selected dev build requires its freshly built
UBI parent to be loaded first. With no arguments, the script still builds and
validates all images in dependency order.
Direct UBI Docker builds must supply `PHP_VERSION` as well as `UBI_BASE`;
`scripts/build.sh` supplies both from `versions.env`.
All nine images on both architectures execute PHP, check the release floor and
extensions, verify non-root defaults, and check common credential locations.
UBI/dev also validate FPM configuration and unlimited-memory CLI runner behavior;
dev checks Composer, Xdebug and wait scripts. Build contexts are allowlisted.
These are focused checks, not a full forensic audit of inherited vendor layers.

PHP 8.2 dev installs its existing vendor Xdebug RPM. For PHP 8.3/8.4 dev,
`XDEBUG_PACKAGES[83]` and `[84]` are empty, selecting the pinned `XDEBUG_SOURCE_VERSION`
(3.5.3) from `versions.env`. A separate official PHP build stage uses the same
configured PHP patch and target architecture to compile Xdebug through PECL;
only `xdebug.so` is copied into the custom UBI runtime. UBI's PHP runtime remains
in place. This avoids unavailable PHP 8.4 RPMs/development headers and adds no
compiler dependencies to the final image. Xdebug must load in UBI during build
and pass runtime validation; incompatible PHP ABI or library changes fail closed.
See [Xdebug installation](https://xdebug.org/docs/install) and
[supported versions](https://xdebug.org/docs/compat). Direct dev Docker builds
must now supply `PHP_VERSION`, plus `XDEBUG_SOURCE_VERSION` when selecting source
installation; `scripts/build.sh` supplies these automatically.

CLI retains extension headers and docker-php-ext helpers for compiling additional
modules. Its runtime default is UID 1000:0; UBI/dev use UID 1001. Derived Dockerfiles
installing packages must explicitly use `USER root`, then restore a non-root user.
UBI and dev restore UID 1001 ownership and owner/group write access to
`/etc/php.ini`, `/etc/php.d/10-opcache.ini` and `/var/log/php-fpm` after package
installation. RPM updates can reset these permissions; the S2I runner needs them
to apply runtime settings, including the unlimited CLI memory limit.
The shared UBI recipe restores group 0 access to /run/httpd after package
updates so arbitrary UIDs in GID 0 can manage Apache's default run/httpd.pid.
UBI and dev remove an empty `/root/.ssh` after package installation. A populated
directory fails the build, and runtime validation checks that the path is absent.

UBI sets `tsflags=nodocs` for package transactions, including security updates,
the PHP fallback and downstream dev installs. Inherited documentation remains in
vendor layers; deleting it later would not reclaim those bytes. Locale support
and the `glibc-common` reinstall are retained. PHP patch scripts and signing keys
are read-only BuildKit bind mounts and do not enter image layers. Package updates,
runner configuration and permission restoration share one layer; the three hook
directories retain their existing copy destinations. Source-built Xdebug has
debug symbols stripped before copying into dev; exported symbols remain available.
The CLI build tools and headers remain available for downstream extension builds.

Build-time SSH-key injection is excluded. Status/prelogin hooks are included in
the UBI image; the metrics script currently assumes cgroup v1. When both
`PRELOGIN_USER` and `PRELOGIN_PASSWORD` are set, the prelogin hook requires the
`x-prelogin-auth` header containing the Basic authentication value, except for
OPTIONS requests. Supply credentials only at runtime.

## Public repository policy

Keep source, documentation, examples, and Git history free of private project
names, paths, domains, infrastructure details, credential values, and personal
contact information other than the approved Git author name/email. The image
names and repository address documented here are the public identifiers of this
project. Documented environment variable and
Actions secret names are configuration interfaces; their values must stay private.

Before changing visibility, audit all branches and tags, commit author/committer
metadata, pull requests, issues, releases, wiki pages, and Actions logs/artifacts.
Deleting a reference in a later commit does not remove it from history. Any
history replacement requires explicit authorization and a separate review before
publication. Never make the repository public while historical disclosures remain.

## Releases and automation

### Automatic PHP patch review

`php-updates.yml` checks PHP's official JSON release feed daily at 06:41 UTC
and on manual dispatch. It reads the configured branches from `versions.env`
and opens a grouped PR changing only newer stable PHP patch pins. It never
adds branches, downgrades PHP, changes security floors, merges or publishes.
Failures fetching or validating any branch prevent the entire proposed update.
The weekly OS-package rebuild remains unchanged.

Enable **Settings → Actions → General → Workflow permissions → Allow GitHub
Actions to create and approve pull requests**. The checker uses the built-in
`GITHUB_TOKEN` with contents/PR write permissions; no additional secret is needed.
See [GitHub's repository settings documentation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository).

For notifications, select **Watch → Custom → Pull requests** on this repository,
and enable email delivery in your personal notification settings if desired.
See [GitHub's notification documentation](https://docs.github.com/en/subscriptions-and-notifications/get-started/configuring-notifications).
Each proposed version set has a unique branch. Repeated checks reuse it without
rewriting work or creating duplicate PRs. Closing a PR dismisses that exact set;
a later version set creates a new PR, which may supersede an older open PR.

Bot-created PR workflows require selecting **Approve workflows to run** in the
PR before the existing image builds execute; see
[GitHub's token trigger rules](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow).
Review upstream and vendor advisories and both architectures' results before
merging. Official PHP Docker tags or signed vendor packages can lag upstream;
keep failed updates open and rerun checks once available. Merging triggers the
normal default-branch build and publication after validation.

Offline checker tests (Docker tools image):

```sh
docker run --rm -v "$PWD:/work:ro" -w /work php-image-tools -c 'PYTHONDONTWRITEBYTECODE=1 python3 scripts/test-php-updates.py'
```

Pull requests and branch pushes build all images without publishing. Default-branch
pushes, Monday 05:23 UTC schedules, and manual runs on the default branch build,
validate, then authenticate and publish. PR steps receive no registry credentials;
there is no shared cache. Publishing runs serialize in one concurrency group.
The workflow derives branch/platform matrices from `versions.env`. CLI and UBI
have separate jobs for each branch and architecture, with matrix fail-fast
disabled so other images still report their results. After that matrix succeeds,
dev jobs load their exact UBI parent from the same workflow run and build and
validate each dev image separately. A final **Docker push** job waits for every
build and validation to succeed, loads all eighteen image archives before login,
then runs the existing publication script. A missing archive fails publication.
The push job is skipped for PRs and non-default branches.

Validated images are transferred with `docker save`/`docker load` using compressed
GitHub Actions artifacts, retained for one day. Artifact names include kind,
branch and architecture; rerun builds replace that run's matching artifacts.
Rerun the entire workflow after artifacts expire. No images are pushed to Docker
Hub for transfer between jobs. GitHub artifact storage limits must accommodate
the eighteen image archives. No new secrets or host dependencies are required.
Checkout, QEMU and artifact actions are pinned by full SHA; the new artifact pins
and action source were checked against the official upstream repositories.
Review source before updating pins. All workflow actions use Node 24 runtimes:
checkout v5, QEMU v4, upload-artifact v6 and download-artifact v7. These require
Actions runner v2.327.1 or newer, supplied by the GitHub-hosted Ubuntu runners.

Each repository gets these tags:

* `php<VERSION>-<full-source-sha>-run<run-id>.<attempt>`: unique release manifest,
  where VERSION is `8.2.35`, `8.3.37` or `8.4.27` for the corresponding repository.
* The same release tag plus `-amd64` or `-arm64`: platform staging images.
* `php<VERSION>` and `latest`: mutable, validated multi-platform compatibility aliases
  within each branch's separate repositories.

Release/staging tags must remain mutable in Docker Hub so retention can delete
them; disable any immutable-tag rule matching these tags. Never reuse them.
The run identity distinguishes scheduled package
refreshes without source changes. UBI can report a later 8.2 patch than the tag's
minimum (likewise for 8.4); runtime checks and rpm output record what was built.
All nine release manifests pass before aliases are promoted. Registries offer no
transaction across repositories: a network failure during promotion can update only some aliases;
the job fails and a new dispatch safely republishes a complete release.

Inspect a release (replace TAG with the actual workflow tag):

```sh
docker buildx imagetools inspect paha77/php-82-dev:TAG
docker run --rm --platform linux/amd64 --entrypoint php paha77/php-82-dev:TAG -v
docker run --rm --platform linux/arm64/v8 --entrypoint php paha77/php-82-dev:TAG -v
docker run --rm --platform linux/arm64/v8 --entrypoint php-fpm paha77/php-82-dev:TAG -t
# Use an 8.4 release tag for the new repositories:
docker buildx imagetools inspect paha77/s2i-ubi10-php84:TAG
docker run --rm --platform linux/amd64 --entrypoint php paha77/php-84-cli:TAG -v
docker run --rm --platform linux/arm64/v8 --entrypoint php paha77/php-84-dev:TAG -v
docker run --rm --platform linux/arm64/v8 --entrypoint php-fpm paha77/php-84-dev:TAG -t
```

Expected manifest excerpt, **illustrative, not an observed build result**:

```text
Platform: linux/amd64
Platform: linux/arm64/v8
```

Consume any of the nine images by its published name and tag. Pin a validated
immutable release tag or manifest digest for reproducibility; `latest` tracks the
most recently validated release.

### Docker Hub descriptions

After successful publication, `scripts/describe.sh` updates all nine Docker Hub
short descriptions and Markdown overviews through the Docker Hub API. Each
overview includes image features, GitHub source/Dockerfile/documentation links,
the published release tag, source commit, workflow run, platforms, and a summary
of the validation gates. Versions come from `versions.env`; source and run links
come from GitHub Actions. This describes the latest published run, not every tag's
individual history. Image pushes alone do not synchronize Docker Hub overviews.

The step reuses `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. The credential must
also be allowed to edit repository information; push permission alone may not
provide metadata access for every account/token type. No extra secret or action
is added. A metadata API failure fails the job visibly after images have already
been published, and retention is skipped. Updates across repositories can be
partial. The generated overviews replace manual Docker Hub overview edits; edit
`scripts/describe.py` to change their content. Live metadata updates remain
unverified until a successful publishing workflow executes this step.

### Automatic retention

After every successful publication, `scripts/cleanup.sh` keeps the newest two
complete releases per repository, including their `-amd64` and `-arm64` tags,
and deletes older complete release families. It follows every API page and
inventories all nine repositories before deleting. `latest`, all `php<VERSION>`
aliases and releases referenced by those aliases remain protected. Unrecognized
tags and incomplete releases are left alone. Fewer than two complete releases,
API failures, missing latest, and deletion failures fail the job visibly.
Publication has already completed if cleanup fails; deletion can be partial.
Older pinned release tags will stop being available after retention removes them.

The existing `DOCKERHUB_TOKEN` must have Read, Write **and Delete** access to the
nine repositories. No additional secret is used. Keep its account/repository scope
as narrow as Docker Hub permits. CI supplies Python 3; the Docker tools image
includes it for local execution. No new host dependency is required.

Run retention tests without registry access:

```sh
docker build -t php-image-tools tools
docker run --rm -v "$PWD:/work:ro" -w /work php-image-tools -c 'python3 -B scripts/test-cleanup.py'
```

## GitHub setup

### Choose the Docker Hub namespace

Publication defaults to `paha77`. To publish a fork's images to your own Docker Hub
account or organization, open **Settings → Secrets and variables → Actions →
Variables → New repository variable** and set `DOCKERHUB_NAMESPACE` to your namespace
(for example, `yourname`). This publishes `yourname/php-82-cli`,
`yourname/s2i-ubi9-php82`, `yourname/php-82-dev`, `yourname/php-84-cli`,
`yourname/s2i-ubi10-php84` and `yourname/php-84-dev`, including all release and alias
tags, plus `yourname/php-83-cli`, `yourname/s2i-ubi10-php83` and
`yourname/php-83-dev`. Create those nine Docker Hub repositories and use credentials with push
access to them. In the setup instructions below, replace `paha77` with your chosen
namespace and use your fork's GitHub repository address for GitHub CLI commands.

The namespace is separate from `DOCKERHUB_USERNAME`, which identifies the login
account and may differ when publishing to an organization. It is not a secret.
The publication script also accepts `DOCKERHUB_NAMESPACE` as an environment
variable, defaulting to `paha77` when unset or empty. Namespace selection does not
affect local build tags or the dev image's freshly built UBI parent.

### Obtain Docker Hub credentials

1. Sign in to [Docker Home](https://app.docker.com/) with the Docker ID that owns
   `paha77`, or an account with push access to that namespace. Verify the account's
   email address. Create `paha77/php-82-cli`, `paha77/s2i-ubi9-php82` and
   `paha77/php-82-dev`, `paha77/php-84-cli`, `paha77/s2i-ubi10-php84` and
   `paha77/php-84-dev`, `paha77/php-83-cli`, `paha77/s2i-ubi10-php83` and
   `paha77/php-83-dev` on Docker Hub before enabling publication.
2. Open your avatar → **Account settings** → **Personal access tokens** →
   **Generate new token**. Give it a dedicated description such as
   `php-docker-images GitHub Actions` and choose an expiration date.
3. Grant repository **Read, Write & Delete** access for publication and retention; leave
   unrelated product access disabled. A personal access token applies to all
   repositories the account can access, so use an account with limited access
   where practical. See Docker's [personal access token instructions](https://docs.docker.com/security/access-tokens/personal-access-tokens/).
4. Generate the token and copy it into a password manager immediately: Docker
   displays it only once. Use this token instead of your Docker account password.

If `paha77` is an organization with a Docker Team or Business subscription, prefer
an [organization access token](https://docs.docker.com/security/access-tokens/organization-access-tokens/):
select the organization in Docker Home → **Identity & auth** → **Access tokens**
and generate a token with read/write/delete access limited to the six repositories,
without organization administration permissions. For this token type,
use the organization name as the login username.

### Set GitHub Actions secrets

In the GitHub repository, open **Settings → Secrets and variables → Actions →
New repository secret** and create these two secrets (not Actions variables):

| Secret name | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | Docker ID that issued the personal token (for example, `paha77`), not an email address; for an organization token, the organization name |
| `DOCKERHUB_TOKEN` | The generated access token |

Alternatively, use the two `gh secret set` commands below and enter each value at
its prompt. Never put the token in a command argument, committed file, build
argument or workflow log. Local `docker login` is not required for CI: the workflow
reads these secrets only in the publication step after validation. Before the
token expires, create a replacement, update `DOCKERHUB_TOKEN`, and revoke the old
token after a successful publication with the replacement.

### Enable the workflow

The Git repository is initialized and its SSH remote is
`git@github.com:paha77/php-docker-images.git`. Inspect current Git status and history
before publishing. Review the committed build files and configure secrets before
pushing to enable the workflow. GitHub CLI is optional setup tooling, not a build dependency:

```sh
gh secret set DOCKERHUB_USERNAME --repo paha77/php-docker-images
gh secret set DOCKERHUB_TOKEN --repo paha77/php-docker-images
git push -u origin main
gh workflow enable images.yml --repo paha77/php-docker-images
gh workflow run images.yml --repo paha77/php-docker-images --ref main
```

Enable Actions in repository settings, protect the default branch, require the
new per-image build checks in place of the former single `images` check, and
review workflow changes. The first default-branch push publishes
automatically if secrets are already configured. Watch its result before consuming
any tag. No application deployment is performed.

## Implementation validation status

On 27 November 2026, the size/layer changes passed all six UBI and all six dev
builds and existing runtime checks on amd64 and arm64/v8, using fresh matching
UBI parents. UBI has eight filesystem layers (previously eleven), and dev has
twelve (previously fifteen). An unchanged PHP 8.3 amd64 baseline built against
the same vendor digest measured 1,330,414,148 local bytes after execution;
the optimized build measured 1,330,360,801 bytes, a 53,347-byte reduction.
No documentation-heavy package update occurred in that comparison, so larger
documentation savings remain unmeasured. The stripped PHP 8.3 Xdebug binary
measured 467,424 bytes on amd64 and 523,832 bytes on ARM64; native stack functions
passed on both architectures for PHP 8.3 and 8.4. Fallback selection/failure
tests, shell syntax and whitespace checks passed. CLI files were unchanged and
were not rebuilt. CI execution and publication of these changes remain unverified.
No images were published. No additional developer setup is required.

On 26 November 2026, all PHP 8.3 CLI, UBI and dev builds passed the existing
runtime checks on amd64 and arm64/v8. Both updated UBI 10 bases supplied PHP
8.3.37 without fallback. Dev used each fresh matching UBI parent and passed
Xdebug 3.5.3, Composer, FPM, extension, non-root and CLI runner checks. Fallback
selection/failure tests passed for all three branches, along with shell syntax,
shared branch configuration and whitespace checks. The PHP 8.3 runtime gate
also rejected a mismatched 8.4 requirement. CI and publication of PHP 8.3 remain
unverified; no images were published during these checks.

The version-driven patch passed all four UBI and all four dev builds locally
on 17 November 2026 (PHP 8.2/8.4, amd64/arm64/v8). Only PHP 8.4 amd64 needed
patching in these builds. Separate disposable tests downgraded PHP 8.2 to signed
archived 8.2.30 packages, hid UBI's PHP updates, and successfully patched to
AlmaLinux 8.2.35 on both architectures; no non-PHP AlmaLinux packages were added.
Mock tests cover compliant-version skips, outdated-version patches for both
branches, repository restrictions, failed updates, insufficient patches and
cleanup. The shared checker rejected a lowered minimum on PHP 8.4.24 and a
mismatched branch. Existing CLI checks passed on local PHP 8.2 amd64 and PHP 8.4
amd64/ARM64 images; the local PHP 8.2 ARM64 CLI image was absent and was not
rebuilt. Shell syntax and whitespace checks passed. CI execution and publication
of this refactor remain unverified. No images were published during these checks.

The PHP 8.4 repository fallback passed full local UBI checks on amd64 and
arm64/v8 on 17 November 2026. On amd64, public UBI offered no PHP 8.4 RPMs;
the restricted AlmaLinux repository supplied `8.4.27-1.el10_2`. On ARM64, public
UBI already supplied `8.4.27-2.el10_3.1`, so no fallback was used. The amd64
image contains no non-PHP AlmaLinux packages and no fallback repository or setup
files. Repository-selection tests cover native UBI preference, the PHP 8.2
no-op, fallback restrictions, metadata failure and update failure cleanup.
Both PHP 8.4 dev images also passed the existing runtime checks against their
fresh matching UBI parents, including FPM, Xdebug, Composer, extensions, non-root
defaults and CLI memory. Shell syntax and whitespace checks passed. CI execution
of this fallback and publication remain unverified; no images were published.

Run [43879000434](https://github.com/paha77/php-docker-images/actions/runs/43879000434)
failed on 17 November 2026 in the PHP 8.4 UBI amd64 job: the vendor `latest`
base, after a successful package update, still executed PHP 8.4.24 and failed
the required 8.4.27 floor. Dev and publication were skipped. This was a
vendor availability blocker and supersedes the earlier successful UBI 10 result
for this platform. Keep the security floor intact; after a fixed vendor base or
package becomes available, review its version and dispatch the entire workflow
again (the one-day artifacts from this run cannot safely be reused).
A fresh local amd64 build on 17 November reproduced the same failure after
`--pull --no-cache` and successful package updates. No images were published.

The workflow split passed containerized Actionlint 1.7.7, shell syntax and
whitespace checks. A Docker tools harness with a mock Docker command checked all
twelve selections, the no-argument build path, invalid selectors, missing-parent
failure and validation failure propagation. The split executed on GitHub: all
CLI/UBI jobs and PHP 8.2 dev jobs passed, including UBI artifact downloads.
PHP 8.4 dev failed on the missing RPM, so publication was skipped.

The Xdebug source-build fix is validated locally against PHP 8.4.27 on both
architectures: Xdebug 3.5.3 loads and its native stack function executes. Full
existing dev checks also validate FPM, Composer, extensions, non-root defaults,
credential locations, wait scripts and unlimited CLI memory. GitHub execution
of this fix and publication remain unverified. The older blockers below are
historical results, superseded by the newer checks where stated.

On 22 October 2026, the permission fix passed the full existing UBI 9 checks on
amd64 and arm64/v8 with updated PHP 8.2.35 packages. The amd64 build used no cache.
The PHP 8.2 dev image also passed on both architectures using each freshly built
UBI parent.
These checks supersede the earlier UBI 9 version blocker described below.
The latest CI run before this fix reached PHP 8.2.35, then failed the CLI runner
memory check after permission errors; publication was skipped.
PHP 8.4 release blockers below have not been rechecked as part of this fix.

Shell syntax and Git whitespace checks passed. Docker-only checks executed the
8.4.27 CLI image on amd64 and arm64/v8 successfully. The 8.2.35 CLI image also
passed on amd64.
UBI 10 builds completed on amd64 and arm64/v8; FPM configuration, expected
extensions and the unlimited-memory CLI runner passed isolated compatibility
checks on both platforms. Both UBI 10 builds failed the PHP floor with 8.4.24.
Negative gate tests also rejected a lowered minimum and a mismatched branch.
The full build stopped on UBI 9 amd64 reporting PHP 8.2.33. An ARM64 8.4 dev build
failed because the configured matching Xdebug package is unavailable. Dev runtime
validation and a complete successful build remain blocked. No images were pushed
or published during these checks; published manifests remain unverified.
