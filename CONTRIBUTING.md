# Contributing

Start a branch from `main` and keep each pull request focused. Related
application and runtime changes can share a PR. For artifact changes, link
the official release and downloads so reviewers can verify the selection.

## Manifests

- Use one schema-v5 file per app at `apps/<id>/manifest.yaml`. Share metadata
  across releases. For each release, include only the exact `linux-amd64`
  and `linux-arm64` artifact and executable paths that upstream supports.
  See [ripgrep](apps/ripgrep/manifest.yaml) for a two-platform example.
- Put execution runtimes in `runtimes/<id>/manifest.yaml` using the
  [runtime schema example](runtimes/steam-linux-runtime-3/manifest.yaml).
  Pin the compatible runtime ID and version on the release that needs it.
- Use official portable Linux artifacts over HTTPS. Pin the exact bytes with
  a lowercase SHA-256 or SHA-512 digest. If upstream omits checksums, use
  TarLink's inspection tooling to calculate the digest. Prefer SHA-256 for
  new calculations. Set `verification.source` to the official release or
  artifact origin even when you calculated the digest yourself.
- Pin external desktop icons separately with an immutable upstream URL
  and the SHA-256 of the icon bytes.
- Keep manifests declarative. Omit unsupported platforms and applications
  that require custom commands, hooks, installers or environment settings.
  TarLink owns the schema and validation tools.

## Validation

From the registry root, compare your changes with the commit where your
branch started. For a branch based on the current history of `origin/main`,
run the following before pushing.

```sh
base=$(git merge-base HEAD origin/main)
previous=$(mktemp -d)
git archive "$base" apps runtimes | tar -x -C "$previous"
tarlink registry validate .
tarlink registry check . --old-root "$previous"
```

The first TarLink command validates the full registry. The second materializes
new or changed artifacts without launching the applications. On macOS, run
host-compatible checks locally and use Podman for Linux checks when available.

Open a PR against `main`. GitHub Actions uses the latest stable TarLink on
Ubuntu. Wait for both `structural` and `artifacts` to pass before merging.
