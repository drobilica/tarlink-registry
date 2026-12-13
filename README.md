# TarLink Registry

This is the official catalog of portable Linux [applications](apps) and
[execution runtimes](runtimes) for [TarLink](https://github.com/drobilica/tarlink).
TarLink reads the manifests, downloads software from upstream and verifies
the bytes before installation.

Follow the [TarLink quick start](https://github.com/drobilica/tarlink#quick-start)
to install TarLink. For example, to install [ripgrep](apps/ripgrep/manifest.yaml)
on Linux amd64 or arm64, run `tarlink install ripgrep`.

See [Contributing](CONTRIBUTING.md) for manifest examples and validation,
or [Security](SECURITY.md) to report a concern.

## Automated maintenance

[Release maintenance](.github/workflows/release-updates.yml) runs twice daily.
Maintainers can also start a full scan or select one app in GitHub Actions.
The workflow skips apps with pending update PRs and opens a PR for validated
changes. Check the run summary for skipped apps and errors.

Full scans warn when a platform asset is missing or ambiguous, a changed
desktop icon needs review, or an upstream returns HTTP 451. Those apps stay
unchanged. Other updater errors, failed artifact checks and errors in
single-app runs fail the workflow.

For automatic merging after PR checks pass, install a private GitHub App on
this repository with read/write access to **Contents** and **Pull requests**.
Set the Actions variable `RELEASE_UPDATE_APP_CLIENT_ID` and secret
`RELEASE_UPDATE_APP_PRIVATE_KEY`. Without the app, enable PR creation for the
repository Actions token and have a maintainer approve validation and merge.

[Desktop icon maintenance](.github/workflows/desktop-icons.yml) runs weekly.
When it publishes a repair branch, follow the run summary to open a PR.

## License

[Apache-2.0](LICENSE) · [Notice](NOTICE)
