# Issue tracking

Standards version: 0.1.1

A lightweight convention for reporting, labeling and resolving issues in GitHub.

## 1. Issue forms

Projects use GitHub's native YAML issue forms. The canonical forms are in [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/):

| Form | File | Automatic label | Purpose |
|---|---|---|---|
| Bug report | `bug.yml` | `bug` | Incorrect, broken or unexpected behavior |
| Feature request | `feature.yml` | `enhancement` | New functionality or improvement |
| General issue | `general.yml` | none | Questions, tasks and anything else |

`config.yml` keeps blank issues enabled as an escape hatch. Forms keep required fields to a minimum.

### Bug report fields

- **Affected version or commit** (required; free text, `unknown` allowed).
- **Environment** (optional): only details relevant to the project. Agent CLI versions are included only when an agent was involved.
- **Expected behavior** and **Actual behavior** (required).
- **Steps to reproduce or context** (optional).
- **Approximate date and time** (optional), when timing matters.
- **Additional evidence** (optional), sanitized.

### Feature request fields

- **Desired functionality** and **Problem or purpose** (required).
- **Constraints or acceptance criteria** (optional).

### General issue fields

- **Description** (required) and **Context** (optional).

Projects may add fields that matter to them, such as a component selector. Do not impose irrelevant host or agent details on every project.

## 2. Sensitive information

Never paste credentials, tokens, private keys, personal or private records, or raw unredacted logs into an issue. Share only the sanitized excerpts needed to understand the problem. Deleting or editing an issue later does not reliably remove what was published.

## 3. Labels

The baseline label set is defined in [`templates/labels.json`](templates/labels.json):

| Label | Use |
|---|---|
| `bug` | Something isn't working (applied by the bug form) |
| `enhancement` | New feature or request (applied by the feature form) |
| `documentation` | Improvements or additions to documentation |
| `investigation` | Needs diagnosis or root-cause analysis |
| `regression` | Previously working behavior is broken |

`documentation`, `investigation` and `regression` are supplemental and applied by hand. `bug`, `enhancement` and `documentation` match GitHub's default labels and are reused where they already exist. There is no priority taxonomy in the baseline. Projects may add their own labels.

[PROJECT_INITIALIZATION.md](PROJECT_INITIALIZATION.md#5-create-missing-baseline-labels) shows how to create only the missing labels.

## 4. Filing through the CLI or API

A web form's validation does not apply to issues created through `gh issue create` or the API. When filing that way:

- follow the same Markdown structure as the matching form, with one `###` heading per field;
- set labels explicitly, for example `--label bug`;
- apply the same sanitization rules.

```sh
gh issue create --title "[Bug]: Export fails for empty input" --label bug --body-file issue.md
```

## 5. Writing issues

- Preserve the original reporter's intent. Edits by others clarify; they do not change what was reported.
- Describe the observed problem or need. In public issues, do not include agent implementation instructions or private host and operating details.
- Keep existing issue numbers and history intact. Do not delete issues to tidy up history.

## 6. Resolving issues

- Reference issues in genuinely related commits (for example `Refs #12`) and use closing keywords (`Fixes #12`, `Closes #12`) where a commit or pull request actually resolves the issue.
- Otherwise close the issue with a truthful comment that links the actual resolving commit and states how the fix was validated.
- Do not create commits only to close issues, claim a deployment that did not occur, or rewrite history to close issues.
- Separate root cause from mitigation. If a workaround or mitigation is in place but the root cause is not resolved, say so, and keep the issue open or open a follow-up issue for the root cause.
- Close an issue as "not planned" with a brief reason when it will not be addressed.
