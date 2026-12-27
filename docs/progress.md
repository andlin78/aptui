# Development progress

## Current status

- APTUI is an existing Go project with an Ubuntu pull-request CI workflow.
- The development workflow documentation and Copilot session guidance are
  recorded in this repository. Existing feature documentation remains in
  `docs/`.
- The latest observed version tag is `v1.0.0` on `main`; at the assessed
  `develop` commit `f303cf1`, that tag and `v0.8.2` are not ancestors and
  `v0.8.1` is the latest reachable version tag. Recheck ancestry and tags before
  any release; do not treat these observations as a future version assignment.
- At assessment, the fork had no GitHub Releases. Upstream `mexirica/aptui`
  has published releases. GoReleaser is configured to publish there, and a
  pushed `v*` tag also triggers APT repository signing and deployment.
- On 2026-12-27, `go test ./... -race -coverprofile=coverage.out
  -covermode=atomic` passed with a fresh isolated `HOME` using Go 1.27.4 on
  linux/amd64. All package tests passed; aggregate statement coverage was
  63.5%. `go build ./...` also passed.
- The PR branch currently has no reported GitHub checks or workflow runs; this
  is not evidence of a CI pass. Local `golangci-lint` was not run because it is
  not installed.
- On 2026-12-27, package-detail scrolling state was reset for mouse wheel and
  mouse click package selection changes, detail wrapping was bounded to the
  pane width, and focused package UI rendering tests passed.

## Follow-up

- Any change to versioning or to provide a separately gated release requires
  explicit approval. Check release-target permissions and available GitHub
  environment protections before designing or enabling a gate.
- Verify Termux behavior and real APT operations only in suitable environments;
  release signing and deployment require appropriate credentials and approval.
