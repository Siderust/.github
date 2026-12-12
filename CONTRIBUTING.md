# Contributing to Siderust

Use English [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commits and PR titles. Fill in the organization PR template with your motivation, validation evidence, and any breaking changes or migration steps. Projects can document additional requirements in their own contribution guides.

This repository maintains the organization profile and GitHub community defaults. It is unversioned. See the [shared governance policy](https://github.com/Siderust/DevOps/blob/main/docs/governance.md) for contribution checks and the [DevOps release guide](https://github.com/Siderust/DevOps#local-development-and-releases) for projects that publish releases.

## Shared agent skills

The [Siderust agent skills](.agents/skills/) are maintained here for use across
the ecosystem. In a workspace with sibling Siderust checkouts, make these skills
available at the workspace's `.agents/skills/` discovery path. Point that path
at this directory if the agent supports linked skills. Otherwise install a
copy and refresh it from this checkout when updating the skills. Maintain the
source here and use checkout-specific instructions for local differences.

Use the [documentation workflow](.agents/skills/siderust-rust-engineering/references/documentation.md)
when assessing documentation impact during development, review, verification,
and release.
