# Documentation workflow

## Assess and reconcile affected guidance

For implementation, design, review, verification, and release, identify affected documentation and comments by tracing changes to behavior, interfaces, scientific guarantees, architecture, and workflows. Follow references to affected examples and to downstream guidance where appropriate. Record the impact, including when none applies.

Before accepting the change, compare affected guidance with the corresponding software version. Update contracts, examples, architecture, developer guidance, and references as applicable. Remove obsolete, misleading, trivial, and redundant material. Remove superseded guidance from current documentation or clearly label its historical scope and link its replacement where available (`DOC-004`, `DOC-010`).

Review accuracy, relevance, usefulness, currency, duplication, and consistency against the implementation. Preserve scientific explanations, mathematical justification, safety invariants, and non-obvious constraints and rationale. Evaluate what a passage contributes beyond the code or signature. For historical wording, judge whether it explains a constraint that still applies. Move material useful solely for historical traceability to the appropriate historical record.

## Choose the authoritative location

Use the centrally maintained repository documentation standard where available. Keep applicable artifacts version-controlled. Match the structure to the repository's purpose and complexity, record justified exceptions, and omit empty or redundant artifacts (`DOC-005`).

| Artifact | Responsibility |
| --- | --- |
| README | Purpose, current capabilities, applicable limitations, usage and development entry points, and links to authoritative guidance |
| Technical documentation | Current behavior, scientific background, architecture, and design |
| ADR | Significant decisions and their rationale |
| Changelog | User-relevant changes between releases |
| Migration guide | Version-specific migration instructions |
| Rustdoc | Public API semantics, contracts, examples, and limitations |
| Source comments | Non-obvious implementation rationale, constraints, and invariants |
| Git history | Implementation evolution |

Give shared concepts and policies one identifiable authoritative location. Link from other documents, including across repositories. Contributor guidance should cover supported prerequisites, build and test commands, engineering conventions, and contribution and review expectations for that version. Link to shared tooling, policies, and workflows and explain repository-specific differences (`DOC-008`).

## Keep decisions and effective architecture traceable

Record architecturally significant decisions in version-controlled ADRs. Include status, context, decision, rationale, relevant alternatives, consequences and trade-offs, scope, and related requirements or decisions where applicable. Keep accepted decisions identifiable. Mark superseded or withdrawn decisions, link replacements when available, and preserve the original context with traceable corrections and status changes. Routine implementation changes need an ADR only if architecturally significant (`DOC-006`).

Describe the effective architecture directly and at a depth appropriate to its complexity. Cover relevant responsibilities, dependency directions, public boundaries, key abstractions, invariants, extension points, and design constraints. Link to ADRs for significant rationale. Include implementation detail when it explains an architectural property (`DOC-007`).

## Verify and record evidence

Use proportionate, reproducible checks for affected documentation in the owning checkout. Reuse its CI and shared DevOps tooling where practical. Check documentation generation and warnings, doctests and executable examples, and internal links or required artifacts as applicable. Use the documented versions and feature configurations. Required checks must surface failures and block acceptance. Keep routine CI free of costly or unreliable external checks unless justified (`DOC-009`).

Record commands, configurations, results, and gaps. Review accuracy, usefulness, currency, and architectural consistency separately through semantic review. Use the [scientific API skill](../../siderust-scientific-api/SKILL.md) for contract and example criteria and [space science](../../siderust-space-science/SKILL.md) for scientific learning material.
