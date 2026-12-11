# Siderust release convention

Commitizen 4.20.1 is the organization-wide standard for Conventional Commits,
release version selection and incremental changelogs. Package-specific
validation, build and publishing stay in their respective repositories.

For repositories with synchronized packages, the reference
`scripts/commitizen-sync.py` hook copies the version chosen by Commitizen into
explicitly registered fields and local Cargo.lock entries, preserves historical
changelog entries, and stages its changes. It never calculates a new version.
Each repository owns and tests its own copy and release-sync.json registration;
there is no runtime dependency on this repository's branch.

Use `cz bump --dry-run --check-consistency` to preview and
`cz bump --yes --check-consistency` to prepare a release locally. Review and
validate the generated commit before publishing its tag. Unversioned docs,
websites and infrastructure use the same commit convention without creating
artificial version numbers.
