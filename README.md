# Development standards

General-purpose development standards: a versioning policy, issue tracking conventions and reusable project initialization templates. They are a baseline for software projects, independent of any particular project, platform, operating system or tool.

**Current standards version: 0.1.1** (see [`VERSION`](VERSION) and [`CHANGELOG.md`](CHANGELOG.md)).

## Contents

| Document | Purpose |
|---|---|
| [VERSIONING.md](VERSIONING.md) | Semantic Versioning, one authoritative version, version reporting, provenance, tags and releases |
| [ISSUE_TRACKING.md](ISSUE_TRACKING.md) | Issue forms, labels, sensitive information, and resolving issues |
| [PROJECT_INITIALIZATION.md](PROJECT_INITIALIZATION.md) | Checklist for applying the baseline to a new or existing project |

### Reusable template assets

| Asset | Use |
|---|---|
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Bug report, feature request and general issue forms, plus `config.yml`. These are the forms this repository uses, and the canonical copy to place in a project's `.github/ISSUE_TEMPLATE/`. |
| [`templates/labels.json`](templates/labels.json) | Baseline label names, colors and descriptions |

Copy these assets into a project as described in [PROJECT_INITIALIZATION.md](PROJECT_INITIALIZATION.md). Projects do not depend on this repository at build or run time.

## Adoption and compatibility

- **New projects** adopt this baseline unless explicitly exempted.
- **Existing projects** keep their own versioning and issue conventions until their owner authorizes adoption or migration. A migration takes effect at an appropriate future release and never rewrites earlier history or releases.
- **Pinning:** an adopting project records the standards version (tag) or commit it adopted in its own documentation.
- **No automatic updates:** a later standards revision does not change a project's local policy or copied templates. A project updates when its owner chooses to and records the new pinned version.
- **Extensions:** projects may add their own rules, labels and form fields. Explain deviations from the baseline where useful.
- **Authority:** a project's own documented policy governs that project.

## Versioning of this repository

This repository follows [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). Its public contract is the baseline policy and the structure of the reusable templates. Each published revision is tagged `vMAJOR.MINOR.PATCH`. See [VERSIONING.md §7](VERSIONING.md#7-versioning-of-this-standards-repository).

## License

No license has been chosen yet. The repository is public so that it can be read and referenced, but public visibility alone does not grant permission to copy, modify or redistribute its contents.
