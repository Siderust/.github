---
name: siderust-scientific-validation
description: Validate Siderust scientific calculations, models, tolerances, or reference fixtures using independent reproducible evidence.
---

# Siderust scientific validation

1. Consult `VAL-001`, `VAL-002`, and the applicable domain contract in Marreq. Define the operating domain and the acceptance tolerance, including units, before interpreting differences. Match scientific models, time scales, frames, datasets, and conventions on both sides.
2. Choose independent evidence such as an analytical solution, authoritative reference data, or an independent implementation. Start with the existing Rust validation notes (`siderust/scripts/validation/README.md` relative to the workspace root) and reference generators (`siderust-py/scripts/validation/README.md` relative to the workspace root) when applicable. They describe CSPICE, ERFA and jplephem, and Skyfield and SGP4 workflows. Confirm independence for the specific calculation being checked.
3. Cover representative cases and relevant coverage boundaries, degeneracies, near-singular inputs, invariants, and declared failures. Compare in consistent units and explain tolerances using the contract and reference accuracy. When refreshing expected values, run the independent generator and review fixture changes against the intended scientific contract.
4. Record reference and software versions, dataset identities, configuration, inputs, commands, tolerance, and observed results. Identify skipped cases and missing datasets. Treat tests using stubs or shared computational code as regression or integration evidence within their exercised scope.

Use the [documentation workflow](../siderust-rust-engineering/references/documentation.md) to reconcile affected documented claims, tolerances, and reproduction instructions with the evidence. Report which documentation checks ran and any remaining gaps alongside the scientific results.
