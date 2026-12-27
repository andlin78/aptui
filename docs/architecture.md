# Architecture and development

APTUI is a Go terminal interface for managing packages on APT-based systems.
The Go module is `github.com/mexirica/aptui`; `go.mod` currently requires Go
1.26.7. `main.go` starts the Bubble Tea program.

## Structure

- `internal/app` coordinates application state, messages, commands and input.
- `internal/apt` reads package metadata and prepares APT operations.
- `internal/model`, `internal/filter`, `internal/fuzzy` and `internal/format`
  provide shared models, search and presentation helpers.
- `internal/ui` renders the interface; `internal/history`, `internal/pin`,
  `internal/errlog` and `internal/portpkg` support persistent user data.
- `internal/fetch` supports mirror selection, `internal/platform` resolves
  platform-specific paths and commands, and `internal/datadir` handles user
  data paths and JSON persistence.

APTUI uses APT tools and package indexes on Linux. Package-management operations
may require elevated privileges. Termux is detected through its environment,
uses `$PREFIX` for APT paths and does not use sudo. User data is normally kept
in `~/.local/share/aptui/`; see the README for details.

## Build and test

From the repository root, with the required Go toolchain and dependencies:

```sh
go build ./...
go test ./... -race -coverprofile=coverage.out -covermode=atomic
```

`.github/workflows/ci.yml` runs these checks and golangci-lint on Ubuntu for
pull requests to `main` and `develop`. `before_commit.sh` also runs formatting
and a Docker-based linter with sudo; inspect it before use because it can change
files and requires Docker and elevated privileges. Use an isolated `HOME` when
running tests: one import test writes a temporary named file in the home
directory.

Release packaging is configured in `.goreleaser.yaml` for Linux amd64 and arm64.
The tag-triggered release workflow requires GitHub and GPG secrets and deploys a
signed APT repository. Do not run package-changing or release operations on a
shared host merely to validate a change. Termux and real APT operations require
appropriate separate environments.
