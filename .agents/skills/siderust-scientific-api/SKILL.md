---
name: siderust-scientific-api
description: Design or review Siderust Rust APIs that change scientific types, conversions, models, validity domains, or failure behavior.
---

# Siderust scientific APIs

Start with `SYS-002` through `SYS-008` and the current requirements for the affected domain. Identify the owning crate and inspect its existing types, public entry points, and consumers. Keep reusable quantities, time, geometry, and numerical primitives in the foundational layer.

- Express dimensions, quantity kinds, durations versus epochs, time scales, frames, centers, and affine operations in types wherever the API can enforce them. Check value-dependent constraints at runtime and use the owning crate's error conventions. Use `Result<T, E>` for recoverable public scientific failures.
- Identify required scientific context, model and dataset coverage, default choices, accuracy, and any representation loss. Require explicit documented selection for scientifically significant loss or alternate models and extrapolation. Keep the effective context identifiable.
- Preserve supported callers' semantics when extending an API. Check relevant feature combinations, documented examples, and downstream bindings where the public contract changes.
- Use existing compile-pass and compile-fail patterns where static guarantees change. Verify that invalid cases fail for the intended reason and exercise applicable runtime boundaries with focused tests. Use the scientific validation skill when numerical behavior changes.

## Scientific contracts and examples

- For `DOC-001`, update public Rustdoc with semantics, models, conventions, assumptions, units and required context, preconditions, validity, accuracy and numerical limitations, defaults, and failures as applicable. Link scientific and numerical claims to relevant references and validation evidence.
- For `DOC-002`, use executable examples that progress from individual capabilities through composition to complete workflows where applicable. Use idiomatic typed public APIs and existing operations. Give the objective, prerequisites, assumptions, execution conditions, and interpretation. Run affected examples against the supported versions and feature configurations they document.
- Review affected Rustdoc, examples, and downstream guidance using the [documentation workflow](../siderust-rust-engineering/references/documentation.md).
