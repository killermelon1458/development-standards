# Project initialization

Standards version: 0.1.0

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

- [ ] Choose a released standards tag (for example `v0.1.0`) and check it out:

  ```sh
  git -C STANDARDS_DIR fetch --tags
  git -C STANDARDS_DIR checkout v0.1.0
  ```

## 3. Initialize version and policy files

- [ ] Choose the project's starting version and create its single authoritative version source (for example a `VERSION` file or the package manifest's version field). See [VERSIONING.md](VERSIONING.md).
- [ ] Define the public compatibility surface and any project-specific version rules.
- [ ] Make the software report its version through its native interface (`--version` for command-line tools).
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

- [ ] Create the baseline labels that do not already exist. This snippet reads [`templates/labels.json`](templates/labels.json), skips every label that already exists, and never edits or deletes a label. It needs `gh` and `jq`.

  ```sh
  REPO=OWNER/REPO
  existing=$(gh label list -R "$REPO" --limit 1000 --json name --jq '.[].name')
  jq -c '.labels[]' STANDARDS_DIR/templates/labels.json | while read -r label; do
    name=$(jq -r .name <<<"$label")
    if grep -Fxq -- "$name" <<<"$existing"; then
      echo "exists: $name"
    else
      gh label create "$name" -R "$REPO" \
        --color "$(jq -r .color <<<"$label")" \
        --description "$(jq -r .description <<<"$label")"
    fi
  done
  ```

  Do not use `gh label create --force` or `gh label clone --force`: they overwrite existing labels.

## 6. Record the adoption

- [ ] In the project's documentation (for example its README or contributing guide), record:
  - the adopted standards version and tag or commit, for example `Development standards v0.1.0`;
  - any project-specific extensions or deviations, with brief reasons where useful.

## 7. Validate

- [ ] Each issue form parses as YAML, has unique `id` values, uses supported field types, has the required attributes, and references only labels that exist in the repository.
- [ ] The version source holds the intended version, and the software reports it.
- [ ] Repository references (owner, name, links) are correct.
- [ ] After pushing, open the "New issue" page and confirm that the forms render. Avoid creating test issues in public repositories.

## 8. Publish

- [ ] Commit and push only as authorized, without force.
- [ ] If releasing, create a `v`-prefixed tag on the verified commit and push it.
- [ ] Verify the remote: the branch matches the local commit, and the tag resolves to the intended commit.

  ```sh
  git ls-remote origin refs/heads/main 'refs/tags/v*'
  ```
