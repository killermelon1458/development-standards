# Project initialization

Standards version: 0.1.1

A checklist for establishing a new project with this baseline, or for applying it to an existing project.

- **New projects** adopt the baseline unless explicitly exempted.
- **Existing projects** keep their current versioning and issue conventions. Apply this checklist to them only with explicit approval from the project owner. Nothing here migrates projects automatically, and no setting is inherited account-wide.

In the commands below, replace `OWNER/REPO` with the target repository and `STANDARDS_DIR` with a local checkout of this standards repository at the pinned revision.

## 1. Verify authorization and identity

- [ ] Confirm that you are authorized to create or change the target repository.
- [ ] Confirm the account and the repository's identity and visibility:

  ```sh
  gh auth status
  gh repo view OWNER/REPO --json nameWithOwner,visibility,defaultBranchRef
  ```

- [ ] For an existing project, confirm that the owner approved adoption, and identify the release at which any versioning migration takes effect.

## 2. Pin the standards revision

- [ ] Choose a released standards tag (for example `v0.1.1`) and check it out:

  ```sh
  git -C STANDARDS_DIR fetch --tags
  git -C STANDARDS_DIR checkout v0.1.1
  ```

## 3. Initialize version and policy files

- [ ] Choose the project's starting version and create its single authoritative version source (for example a `VERSION` file or the package manifest's version field). See [VERSIONING.md](VERSIONING.md).
- [ ] Define the public compatibility surface and any project-specific version rules.
- [ ] Make the software report its version through its native interface (`--version` for command-line tools).
- [ ] For installable software, make the installed artifact report its version and exact source revision independently of the development checkout, and offline where feasible. Use the platform's native mechanism where one exists (package metadata, an installed metadata file or `--version` output). Builds from a modified or unverifiable source report that state, never a clean commit. See [VERSIONING.md §3](VERSIONING.md#3-reporting-the-version).
- [ ] Choose a version-bump check: a review or release checklist item, or a lightweight automated check.
- [ ] Create a `CHANGELOG.md` if the project does not already have one.

## 4. Copy the issue templates

- [ ] Copy the canonical forms into the project:

  ```sh
  mkdir -p .github/ISSUE_TEMPLATE
  cp STANDARDS_DIR/.github/ISSUE_TEMPLATE/*.yml .github/ISSUE_TEMPLATE/
  ```

  The copies belong to the project from then on. A later standards release does not change them.

- [ ] Before copying into an existing project, compare with any existing templates and do not overwrite project-specific forms without approval.

## 5. Create missing baseline labels

- [ ] Create the baseline labels that do not already exist. The Bash script below reads [`templates/labels.json`](templates/labels.json), skips every label that already exists, and never edits or deletes a label. It needs `bash`, an authenticated [GitHub CLI](https://cli.github.com/) (`gh`) and `jq`. Save it as, for example, `add-labels.sh`, then run `bash add-labels.sh OWNER/REPO STANDARDS_DIR/templates/labels.json`.

  ```bash
  #!/usr/bin/env bash
  # Create baseline labels that are missing. Never edits or deletes labels.
  set -euo pipefail
  repo=${1:?usage: add-labels.sh OWNER/REPO path/to/labels.json}
  manifest=${2:?usage: add-labels.sh OWNER/REPO path/to/labels.json}

  # Stops here if the manifest is unreadable or malformed.
  labels=$(jq -c '.labels[] |
    if (.name | type) == "string" and (.color | type) == "string"
    then {name, color, description: (.description // "")}
    else error("invalid label entry: \(.)") end' "$manifest")
  # Stops here, before creating anything, if the labels cannot be listed.
  existing=$(gh label list -R "$repo" --limit 1000 --json name --jq '.[].name')

  failed=0
  while IFS= read -r label; do
    [ -n "$label" ] || continue
    name=$(jq -r .name <<<"$label")
    if grep -Fxq -- "$name" <<<"$existing"; then
      echo "exists: $name"
    elif gh label create "$name" -R "$repo" \
        --color "$(jq -r .color <<<"$label")" \
        --description "$(jq -r .description <<<"$label")" </dev/null; then
      echo "created: $name"
    else
      echo "FAILED: $name" >&2
      failed=1
    fi
  done <<<"$labels"
  exit "$failed"
  ```

  The script exits with a nonzero status if anything fails. It is safe to run again. Do not use `gh label create --force` or `gh label clone --force`: they overwrite existing labels.

## 6. Record the adoption

- [ ] In the project's documentation (for example its README or contributing guide), record:
  - the adopted standards version and tag or commit, for example `Development standards v0.1.1`;
  - any project-specific extensions or deviations, with brief reasons where useful.

## 7. Validate

- [ ] Each issue form parses as YAML, has unique `id` values, uses supported field types, has the required attributes, and references only labels that exist in the repository.
- [ ] The version source holds the intended version, and the software reports it.
- [ ] For installable software, build and install the actual artifact, outside the development checkout where practical. Confirm that it reports the expected version and source revision, and that a build from a modified working tree is not reported as clean. Check in proportion to the project type. Documentation-only repositories need no installer or runtime version interface.
- [ ] Repository references (owner, name, links) are correct.
- [ ] After pushing, open the "New issue" page and confirm that the forms render. Avoid creating test issues in public repositories.

## 8. Publish

- [ ] Commit and push only as authorized, without force.
- [ ] If releasing, create a `v`-prefixed tag on the verified commit and push it.
- [ ] Verify the remote: the branch matches the local commit, and the tag resolves to the intended commit.

  ```sh
  git ls-remote origin refs/heads/main 'refs/tags/v*'
  ```
