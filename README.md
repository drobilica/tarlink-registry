# TarLink Registry

The [official TarLink registry](https://github.com/drobilica/tarlink-registry) is a data-only catalog of portable Linux applications and execution runtimes for [TarLink](https://github.com/drobilica/tarlink). TarLink owns the schema, parser, resolver, and installation policy; this repository contains only reviewable declarative manifests. It does not create, publish, or serve TarLink static artifact repositories.

## How it works

Each application lives under `apps/<id>/` with one strict schema-v5 manifest. Shared application, release, and desktop metadata appears once; platform availability is derived from exact artifact keys in retained releases. Declarative execution runtimes, when needed, live at `runtimes/<id>/manifest.yaml`; an application release pins the exact compatible runtime ID and version. TarLink owns the runtime implementation and launch behavior.

```text
apps/
├── blender/
│   └── manifest.yaml
└── godot/
    └── manifest.yaml
```

Platform resolution is exact: Linux amd64 selects `artifacts.linux-amd64`, and Linux arm64 selects `artifacts.linux-arm64` for the selected release. Unsupported platforms are omitted; there is no architecture fallback. The `apps/` directory and TarLink are the authoritative catalog; this README intentionally does not duplicate application names or versions.

Manifests are strict schema v5 and must declare an official upstream HTTPS
release artifact, an accepted archive type (`tar.gz`, `tar.xz`, `zip`, or
`appimage`), and the exact lowercase SHA-256 or SHA-512 digest approved in this
registry for those bytes. Maintainers may calculate that digest locally;
upstream does not need to publish a separate checksum. Unsupported applications
remain unsupported rather than widening the declarative model. Manifests cannot
contain commands, scripts, hooks, installers, environment variables, custom
destinations, or arbitrary integrations.

The stored digest is an integrity pin for the exact bytes TarLink downloads; it
is not a publisher signature or independent authentication of the mutable
registry. `verification.source` is informational release or artifact-origin
metadata.

TarLink's latest stable `v0.18.1` includes its static artifact repository
feature, while this repository remains data-only on both lines; repository
publication and external HTTPS hosting are outside this registry.

## Use and contribute

Install TarLink, then choose an application from this repository:

```sh
RELEASE=v0.18.1
curl -fL --proto '=https' --tlsv1.2 -o tarlink-install.sh \
  "https://raw.githubusercontent.com/drobilica/tarlink/$RELEASE/install.sh"
sed -n '1,$p' tarlink-install.sh
sh tarlink-install.sh "$RELEASE"
tarlink install blender
```

Validate the complete registry with TarLink's production validator:

```sh
tarlink registry validate .
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow. TarLink's
[registry research documentation](https://github.com/drobilica/tarlink/blob/main/docs/registry-research.md)
describes optional inspection and discovery aids; research records do not
belong in this data-only repository.

## Automated release maintenance

The **Maintain application releases** GitHub Actions workflow runs twice daily
and can also be dispatched for one application ID. It uses the latest verified
stable TarLink binary to discover updates from compiled, reviewed upstream
rules, selects the correct Linux archives, verifies their bytes and checks the
resulting manifests and changed artifacts. It opens a pull request and waits
for the required checks on its exact head before attempting a protected
merge. Open maintenance PRs defer only the apps they touch. Failed artifact checks
leave the affected manifest unchanged. The run summary groups failures by
reason. Full scans warn when an upstream returns HTTP 451, a platform asset
is missing or ambiguous, or a changed desktop icon needs review. These apps
remain unchanged. Other updater errors, failed artifact checks and errors in
single-app runs still fail the workflow. No installed
applications are modified by this workflow; users obtain approved updates
with `tarlink update <app>`.

For unattended operation, install a private GitHub App on this repository
only, with **Contents** and **Pull requests** read/write permissions and no
webhook. Set the Actions repository variable `RELEASE_UPDATE_APP_CLIENT_ID`
and the Actions secret `RELEASE_UPDATE_APP_PRIVATE_KEY`. The workflow mints
a short-lived installation token scoped to this repository; it uses no
personal token. Without the app, the repository Actions token can open a
validated PR if enabled in repository settings, but GitHub requires a
maintainer to approve the PR workflow and merge the PR.

The registry is licensed under Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
