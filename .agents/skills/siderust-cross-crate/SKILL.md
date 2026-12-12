---
name: siderust-cross-crate
description: Implement or review Siderust changes that cross crate boundaries or can reuse an API from another crate. Check ownership, dependency direction, and preservation of scientific types.
---

# Siderust cross-crate engineering

Use the crate map in the workspace-root `AGENTS.md` to identify the crate that owns the operation. Read its public API, relevant feature gates and dependencies, and representative downstream callers before adding a helper. Check the owning checkout's guidance and CI when changing its code.

- Reuse an existing operation when its semantics, validity domain, and failure behavior match the caller's needs. If a reusable primitive is missing, add it to the owning crate when it fits that crate's responsibilities and dependency direction. Keep domain-specific composition in the domain crate and keep foundations independent of it.
- Preserve typed quantities, epochs, time scales, frames, and centers through intermediate calculations and crate interfaces. Look for typed arithmetic, conversions, and geometry operations before using `.value()`, `.raw()`, or casts to do the same work with scalars.
- When a scalar interface is required, such as FFI, serialization, or a numerical kernel, use the typed API to establish the required unit and any applicable time scale, epoch origin, frame, and center before extraction. Keep the scalar computation local and reconstruct typed outputs at the boundary, validating any value-dependent constraints. For example, use `quantity.to::<TargetUnit>()` for a typed unit conversion and append `.value()` only where the scalar is consumed.
- In review, point to each avoidable loss of type information or duplicate implementation and name the existing typed operation that would replace it. If the operation is missing, identify its owner and explain the gap. Verify affected behavior through the normal entry point and check the owner and consumers when changing a shared API.

Use [scientific API](../siderust-scientific-api/SKILL.md) for scientific contract changes and [scientific validation](../siderust-scientific-validation/SKILL.md) when numerical behavior needs independent evidence. For FFI or binding changes, use [binding parity](../siderust-binding-parity/SKILL.md) and keep Rust as the authoritative implementation.

When a shared interface or dependency direction changes, follow the [documentation workflow](../siderust-rust-engineering/references/documentation.md) in the owner and affected consumers. Link consumer documentation to the authoritative contract and explain local differences.
