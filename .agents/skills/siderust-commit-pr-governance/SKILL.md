---
name: siderust-commit-pr-governance
description: Validate Siderust commit messages and pull requests against Commitizen, repository governance, and the workspace ban on AI attribution. Use before creating or updating commits or PRs, and when auditing a commit range or PR for compliance.
---

# Siderust commit and PR governance

Work from the affected checkout. Read its contribution guide, PR template, Commitizen configuration, and governance workflow. Identify the DevOps revision pinned by that workflow and use its validator and Commitizen version. The sibling DevOps guide (`DevOps/docs/governance.md` relative to the workspace root) explains the shared policy. If the checkout has no Commitizen configuration or governance workflow, use the workspace Conventional Commit policy in `DevOps/governance/commitizen.toml` for message and title checks.

## Check commits

1. Draft a complete English Conventional Commit message that describes the staged changes. Include the impact in a `BREAKING CHANGE:` footer when applicable.
2. Before committing, validate the exact message file with the applicable `check-commits.sh --message-file FILE`, or with `cz --config POLICY check --commit-msg-file FILE`. Pass the checked file to `git commit -F FILE` and inspect the resulting message with `git show -s --format=%B HEAD` to catch additions made by hooks or tooling.
3. Before pushing PR changes or reviewing a PR, resolve the actual base and head SHAs. Validate every newly reachable commit with `check-commits.sh --range BASE..HEAD` or `cz --config POLICY check --rev-range BASE..HEAD`. Inspect the full messages in that same range, including merge commits, with `git log --format='%H%n%B' BASE..HEAD`.

## Check pull requests

1. Validate the exact single-line English title with the applicable `check-commits.sh --title TITLE` or the title check used by the checkout's CI. For a checkout using the workspace fallback, use `cz --config POLICY check --message "$title"`.
2. Use the repository template or the inherited template at `<workspace>/.github/.github/pull_request_template.md`. Shared governance requires one substantive section each for Summary, Motivation, Validation, Breaking changes, and Migration. Record actual validation evidence. Describe breaking impact and migration where applicable. Use the pinned governance check when its inputs and prerequisites are available, including for protected version fields, changelogs, and release PRs.
3. Check the exact title and body before creating or editing the PR. For an existing PR, inspect the stored title, body, base, and head. Check the exact merge title and body before any authorized merge. Report the checked head and any checks still pending.

## Check attribution

Never add a `Co-authored-by:` line, alternate trailer, signature, or generated-by notice that credits an AI agent. Check complete messages and PR text after any templating, including generated release or merge text. As a first pass, inspect matches with `rg -ni 'co[- ]?authored[- ]?by[[:space:]]*:|generated[[:space:]]+by|written[[:space:]]+by'`, then read surrounding text and look for other AI attribution. Distinguish attribution from quoted examples or discussion of the policy. Preserve genuine human attribution already present. Treat Commitizen and attribution as separate checks.

Remove AI attribution from drafts you control and repeat the checks. If an existing commit fails either check, report its SHA and the issue. Obtain authorization before rewriting shared history. If the validator or Git objects are unavailable, report the missing prerequisite and which checks could be completed.

## Check documentation readiness

For PR preparation and review, apply the [documentation workflow](../siderust-rust-engineering/references/documentation.md) and confirm the Validation section records documentation impact, completed checks, and gaps. During release preparation, check guidance and examples against the candidate version, and place applicable release history and upgrade instructions in the changelog and migration guidance. Use the release baseline when assessing requirement qualification.
