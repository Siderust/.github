---
name: siderust-rust-engineering
description: Design, refactor, or review Siderust Rust code for behavior, architecture, reuse, maintainability, and documentation impact.
---

# Siderust Rust engineering

Apply this workflow to Rust behavior changes, refactoring, architecture, and review. For a local change, focus on the affected contract and callers. Consult the current `SYS-003`, `SYS-008`, `SYS-009`, `SYS-010`, and `REL-003` when their architectural or public API requirements apply.

1. Find the owning crate, public entry points, sibling implementations, and downstream callers. Check existing feature gates and dependencies before adding a helper, crate, or dependency. Keep reusable foundations independent of scientific domain crates.
2. Share an implementation when the operations have the same semantics, validity domain, and failure contract. Preserve distinct scientific types, bounds, and errors at the callers where they carry meaning. Prefer local code when a shared abstraction would couple unrelated crates or hide meaningful differences.
3. Keep the public interface small and consistent with peer APIs. Check feature combinations and downstream consumers before changing public signatures or removing superseded APIs. Review unnecessary allocations, copies, and clones where ownership affects the design. Keep scientific algorithms in safe Rust and document the invariants of any necessary isolated unsafe boundary.
4. Verify behavior through normal entry points. Run focused tests and the affected checkout's formatting, lint, and feature checks as applicable. In review, tie each finding to a location, affected caller or configuration, and concrete consequence. Use the scientific API skill when types or errors express a scientific contract, and the performance skill when a decision depends on measured cost.

## Documentation completion

Apply the [documentation workflow](references/documentation.md) to feature work, fixes, refactors, architecture, and code review. Identify affected artifacts before editing and verify their agreement with the resulting implementation before accepting the change.
