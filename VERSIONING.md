# Versioning

Standards version: 0.1.1

This document defines how projects that adopt these standards version their software, and how this standards repository versions itself.

## 1. Semantic Versioning

Projects use [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) in the form `MAJOR.MINOR.PATCH`.

For stable releases (`1.0.0` and later):

- **PATCH** increments for backward-compatible bug fixes.
- **MINOR** increments for backward-compatible new functionality, including deprecations. Reset PATCH to 0.
- **MAJOR** increments for incompatible changes to the public interface. Reset MINOR and PATCH to 0.

### Initial development (0.x)

Versions below `1.0.0` indicate initial development. The public interface is not yet considered stable and may change in any release. Within 0.x, projects should still increment MINOR for notable or incompatible changes and PATCH for fixes, so that version numbers remain meaningful. Release `1.0.0` when the public interface is ready to be relied upon.

### Prereleases and build metadata

- A **prerelease** appends a hyphen and dot-separated identifiers, for example `1.2.0-rc.1` or `1.2.0-beta.3`. A prerelease has lower precedence than the release it precedes.
- **Build metadata** appends a plus sign and identifiers, for example `1.2.0+build.42`. Build metadata does not affect precedence and must not be used to distinguish different released payloads.

### Project choices

Each project:

- selects a sensible starting version (commonly `0.1.0` for new work, or `1.0.0` if the interface is already stable);
- defines its **public compatibility surface**: the interfaces whose incompatible change requires a MAJOR increment, such as command-line options, configuration formats, APIs, file formats, data schemas or network protocols;
- documents any project-specific rules. For example, an Android application keeps an integer `versionCode` that increases with every distributed build, separate from its SemVer `versionName`.

### History

Never rewrite published Git history, relabel earlier releases or invent historical versions to fit this policy. Existing projects keep their current scheme until an explicitly authorized migration, applied at an appropriate future release.

## 2. One authoritative version

Each project has exactly one authoritative, tracked product version (for example a `VERSION` file or the version field of the package manifest). Other places that show the version derive it from that source or are checked against it.

### When to increment

- Every distinct change to deployable software gets an appropriate version increment before it is deployed or released as a new version. Deployable software includes code, installer behavior, installed assets, hooks, services, migrations, default configuration and runtime requirements, as applicable.
- Two different released or installed payloads for the same target or variant must never carry the same version. See [Multiple artifacts in one release](#multiple-artifacts-in-one-release).
- Changes limited to non-deployed material, such as repository documentation or tests, do not by themselves require a product version increment.
- Use distinct prerelease identifiers for distinct builds installed for qualification or testing, where that is relevant.

### Version is not an install counter

Reinstalling or rolling back to an identical artifact reports that artifact's actual version. Do not increment the version because an artifact was installed again.

### Multiple artifacts in one release

One version may identify a single coherent release that contains several intentionally defined build variants, for example builds for different platforms, architectures or package formats. Each artifact in the release must have an unambiguous identity and traceable provenance: at least its target or variant, the source revision it was built from, and an integrity identifier such as a SHA-256 digest or an equivalent. A checksum file or release notes listing these is enough. No particular manifest format, packaging tool or reproducible build is required.

These variants are not "different payloads under the same version". The following are:

- changing the software delivered under an identity that has already been released or distributed (the same version and target or variant);
- silently replacing a published artifact with a different one;
- moving a tag to different source.

To deliver modified software for a target or variant, release a new version, or a new prerelease for qualification builds. Build metadata (`+...`) alone does not make a new version.

## 3. Reporting the version

- Software exposes its version through the interface native to its type: a package metadata field for a library, an endpoint or response header for a web service, the platform version fields for a mobile application.
- Command-line tools support `--version`.
- Installed software reports the **installed** version and the exact source commit it was built from, independently of any current source checkout, and offline where feasible. Record this at build or install time, for example in an installed metadata file.

### Provenance and integrity

- Never label a build from a modified ("dirty") working tree as a clean commit. Mark such builds as dirty or refuse to release them.
- When provenance cannot be verified (for example a build from an archive without Git metadata), report that truthfully rather than guessing a commit.
- A commit does not need to contain its own hash. Record the hash at build or install time.

## 4. Releases and tags

- Mark each immutable approved release with a `v`-prefixed SemVer Git tag, for example `v1.2.0`.
- Before tagging, verify that the version recorded in the tagged tree equals the tag.
- Keep each tag linked to its full commit. Never move or delete a published tag or rewrite published history.
- Keep a meaningful, version-aware history, for example a `CHANGELOG.md` with one entry per release.

## 5. Deployment records

After an authorized live deployment, record in the project's deployment documentation the deployed version and the source revision it came from. Treat these as three separate facts:

1. what is deployed;
2. the repository's current `HEAD`;
3. which releases are available.

None of them implies the others.

## 6. Enforcement

When initializing a project, choose a practical way to catch a missing version increment, such as a review checklist item, a release checklist or a lightweight automated check that compares the version with the previous release when deployable files change. These standards do not prescribe an implementation language or tool.

## 7. Versioning of this standards repository

This repository follows Semantic Versioning. Its public contract is the published baseline policy and the structure of its reusable templates (`.github/ISSUE_TEMPLATE/` and `templates/`).

- **MAJOR:** an incompatible change to a policy requirement or to template structure that adopting projects rely on, such as removing or renaming a required label or form field.
- **MINOR:** a compatible addition or change to policy or template behavior, such as a new optional form field, label or recommendation.
- **PATCH:** clarifications, corrections and wording changes that do not change what adopting projects must do.

The authoritative version is the `VERSION` file. Every published revision has a matching `vMAJOR.MINOR.PATCH` tag and a `CHANGELOG.md` entry. A GitHub Release object, installer or `--version` command is not required for this documentation-only repository.
