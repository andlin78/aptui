# Development decisions

## Adopt a project-specific Copilot workflow

- Use the existing Go module, test commands and CI rather than introducing
  Python tooling or a duplicate pull-request workflow. This preserves current
  project behavior and build configuration.
- Keep development on feature branches and use pull requests against the
  intended base. Document verified status and important decisions so later
  sessions can understand the project before editing.
- Keep existing tag-based release versioning and release automation unchanged
  until separately approved changes are made. This preserves compatibility
  with existing tags, GoReleaser and APT artifacts.
- Track the repository-wide Copilot instructions by removing their specific
  `.gitignore` entry, rather than force-adding an ignored file.

The rationale for earlier project architecture and historical release decisions
is unknown unless documented elsewhere; do not infer it from this record.
