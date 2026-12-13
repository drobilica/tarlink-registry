# Registry instructions

Follow [CONTRIBUTING.md](CONTRIBUTING.md) for the manifest contract and
validation commands. Keep registry data declarative. Schema changes, tooling
and candidate research belong in TarLink. Research records are optional.

## Scope

- Make only the requested changes. Preserve unrelated work and report
  unrelated issues separately.
- Keep exact platform matches and integrity pins. Never run third-party
  applications during validation.
- Change these instructions, repository settings, release publishing
  workflows, tags or releases only on explicit request.
- Worker agents may research, edit and validate. Leave commits and remote
  writes to the primary agent.

## Pull requests and verification

1. Branch from current `main` and record its starting SHA. Before pushing or
   opening a PR, review the full diff and status, validate the entire registry
   and run the changed-artifact check against that starting tree. Follow the
   macOS guidance in CONTRIBUTING.md when Linux checks need Ubuntu CI.
2. Use a PR for every change. After pushing, fetch the branch and verify
   both the remote-tracking ref and `git ls-remote` match the intended commit.
   Read back the open PR and verify its base, head branch and head SHA.
3. Require successful Ubuntu `structural` and `artifacts` checks on the exact
   PR head before merging. Keep CI on the verified stable TarLink release
   resolved once per run.
4. After a merge attempt, confirm the PR is merged, fetch `origin/main` and
   verify the merged content and checks on the resulting commit. Report the
   verified state and any remaining blockers.
