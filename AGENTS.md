# Maintenance and adoption instructions

These instructions apply to anyone, human or automated agent, who changes this repository or applies it to a project.

## Maintaining this repository

- `VERSION` is the single authoritative standards version. Keep the "Standards version" lines in `README.md`, `VERSIONING.md`, `ISSUE_TRACKING.md`, `PROJECT_INITIALIZATION.md` and the `standards_version` field in `templates/labels.json` equal to it.
- Every substantive change to policy or template behavior changes the version according to [VERSIONING.md §7](VERSIONING.md#7-versioning-of-this-standards-repository) and adds a `CHANGELOG.md` entry. Clarifications published as a new revision use a PATCH increment.
- `.github/ISSUE_TEMPLATE/` is both this repository's live configuration and the canonical reusable template. Do not create a duplicate copy elsewhere.
- Keep the content platform-neutral and public-safe: no personal information, private paths or links, internal operating details, credentials, or agent-specific configuration.
- Before publishing a revision, validate that YAML parses, issue forms have unique field IDs, supported types and labels that exist in `templates/labels.json`, and relative links resolve.
- Tag each published revision `vMAJOR.MINOR.PATCH` on the validated commit, after confirming that `VERSION` matches. Never move or delete a published tag, force-push, or rewrite published history.
- Adding or changing a license requires an explicit decision by the repository owner.

## Applying the standards to a project

- Follow [PROJECT_INITIALIZATION.md](PROJECT_INITIALIZATION.md).
- Existing projects adopt the standards only with explicit approval from their owner. A project's own documented policy and instructions take precedence over this baseline.
- These instructions grant no permission to change other repositories, create releases, deploy software, or change labels, settings or account-wide defaults. That authority comes only from the owner of the target project, for each task.
