---
name: siderust-binding-parity
description: Change or verify Siderust C++, Python, Node, or WASM bindings and FFI for parity with authoritative Rust behavior.
---

# Siderust binding parity

Use the current `SYS-004`, `INT-001`, and `INT-002` requirements. Trace the public binding entry point through its adapter or FFI to the authoritative Rust API. Keep scientific models and calculations in Rust.

- Match the Rust input and output contracts, including dimensions, units, quantity kinds, frames, centers, time scales, epochs, and scientific context. Use the target language's type system where possible and validate the remaining constraints at the boundary.
- Check conversion precision, failure mapping, and ownership and lifetime handling where applicable. Document target-language representation limitations and make scientifically significant conversions explicit.
- Compare the affected binding against Rust using equivalent inputs, model, configuration, and datasets. Exercise a successful computation and a representative failure. For FFI changes, inspect affected consumers and exercise the applicable ABI or installed-package tests from their CI.
- Select checks from the owning checkout's CI and package scripts. Test the affected Python wheel, C++ consumer, Node native package, or WASM package as appropriate. Record target, Rust revision, configuration, and parity results within the capability exposed by that binding.

Apply the [documentation workflow](../siderust-rust-engineering/references/documentation.md) to affected binding API docs and examples. Link to the authoritative scientific contract and describe target-specific representation, failures, and usage where they differ.
