# Copilot instructions for aptui

## Session initialization

At the beginning of each new development session, before editing:

1. Read `docs/architecture.md` if it exists.
2. Read `docs/decisions.md` if it exists.
3. Read `docs/progress.md` if it exists.
4. Review the current release tags and their relationship to the current branch,
   the existing release configuration, and `CHANGELOG.md` if it exists. Release
   versions currently come from Git tags, not a version file.
5. Check the current Git branch and working tree.
6. Identify current status, known issues and unfinished tasks.

Note missing documentation; do not assume it exists or create it without a
request. These instructions apply when Copilot processes a request; opening an
empty session alone does not guarantee document reads.

## Development

- Before modifying code, understand the architecture and documented decisions.
  Preserve existing functionality, configuration, dependencies, module path,
  release history and unrelated work.
- Never overwrite uncommitted changes or secrets, and never commit secrets.
  Use GitHub Actions secrets for credentials; do not print their values.
- Wait for an explicit development request; do not start unfinished tasks
  automatically.
- Create a feature branch from the intended base and open a pull request.
  Do not modify the default branch directly or merge without approval.
- Run relevant existing tests and report failures and tests that could not run,
  including environment, hardware, privilege or service limitations. Avoid
  changing the host's APT configuration during testing.
- After development tasks, update `docs/progress.md` with verified status and
  record important decisions and their rationale in `docs/decisions.md`. If
  either file is missing, note that and request authorization to create it.

## Changelog and releases

- Maintain `CHANGELOG.md` using Keep a Changelog conventions. Record notable
  user-visible changes under `Unreleased` using applicable Added, Changed,
  Deprecated, Removed, Fixed and Security categories. Preserve existing entries;
  do not invent history or create a release for each commit or pull request.
- Preserve existing version sources, tags, releases and history. Do not migrate
  the versioning scheme without a separate explicit approval. GoReleaser
  currently derives release versions from Git tags; `go.mod` specifies the Go
  toolchain requirement, not the aptui release version.
- Never bump a version, create or push a tag, or publish a release automatically
  as part of ordinary development. On a release request, review `Unreleased`,
  propose a version and wait for approval. Verify branch ancestry and existing
  tags and releases before choosing it. Move the relevant entries to a dated
  version section, update any authoritative version source only if applicable,
  run relevant tests and open a release PR without automatically merging.
- Only after the release commit is merged, obtain explicit approval before
  creating or pushing the approved tag and publishing a GitHub Release.
  **Currently pushing a `v*` tag triggers `.github/workflows/release.yml`:**
  GoReleaser is configured for `mexirica/aptui`, and the workflow also signs and
  deploys an APT repository. Approval must cover these automatic effects before
  the tag is pushed. Do not separately create a duplicate release. A separate
  release-approval mechanism requires an approved workflow change; do not
  assume the current workflow provides one.
