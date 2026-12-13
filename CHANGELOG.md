# Changelog

All notable changes to these standards are recorded here. This repository follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-12-12

### Fixed

- Bug report form: the "Additional evidence" field no longer sets `render`, so it again accepts Markdown and file attachments.
- Project initialization: the label setup example is now an explicit Bash script that needs `gh` and `jq`. It aborts before creating anything if the manifest cannot be read or parsed or if the existing labels cannot be listed, and it exits with a nonzero status if any label creation fails.

### Clarified

- Versioning: one version may cover a coherent release made of several platform, architecture or packaging variants, provided each artifact has an unambiguous identity and traceable provenance. Changing the software delivered under an already released version and variant still requires a new version.
- Project initialization: for installable software, set up and validate version and source-revision reporting on the actual installed artifact, independently of the development checkout.

## [0.1.0] - 2026-12-12

### Added

- Initial baseline: versioning policy (`VERSIONING.md`), issue tracking conventions (`ISSUE_TRACKING.md`) and project initialization checklist (`PROJECT_INITIALIZATION.md`).
- Reusable GitHub issue forms for bug reports, feature requests and general issues (`.github/ISSUE_TEMPLATE/`).
- Baseline label manifest (`templates/labels.json`): `bug`, `enhancement`, `documentation`, `investigation`, `regression`.
- Adoption and compatibility policy (`README.md`) and maintenance instructions (`AGENTS.md`).
