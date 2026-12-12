---
name: siderust-space-science
description: Choose or review physical and mathematical models for Siderust astronomy, astrometry, astrodynamics, and satellite operations.
---

# Siderust space science

Begin with the decision or observable the computation supports. Identify the operating regime, required accuracy, inputs and outputs, reference systems, data coverage, and the consequences of using a model outside its validity domain. Consult current Marreq requirements for the affected families and use authoritative references for the chosen conventions and models.

- **Astronomy and astrometry.** Distinguish geometric and apparent quantities and document the observer, origin, frame, epoch, and time scale. For Earth orientation and frame transforms, check the adopted conventions, Earth-orientation inputs, and their coverage. For ephemerides, check provider, target and center, validity span, and applied corrections. Start with the Siderust documentation map (`siderust/doc/README.md` relative to the workspace root).
- **Astrodynamics and orbit determination.** Check state representation, reference frame, gravitational parameter, perturbations, and time conventions. Use keplerian (`keplerian/README.md` relative to the workspace root) for two-body models and principia (`principia/README.md` relative to the workspace root) for numerical dynamics when they match the regime. For orbit estimation, identify the observation model, measurement weighting, covariance frame and epoch, and residual units. Verify invariants that the actual dynamics preserve and distinguish model error from numerical error.
- **Satellite operations.** For tracking, visibility, and pass predictions, identify the orbit-data epoch, propagation model, observer location, horizon mask, and event definition. Check the state's frame before transforming to the observer's frame. Assess boundary accuracy and completeness for short or grazing passes and gaps in coverage. Include lighting, occultation, or refraction when the observable requires them.

Record the selected model, assumptions, effective data, applicability limits, and material uncertainty. Use the scientific API skill to express the contract and the scientific validation skill to establish independent evidence.

For `DOC-003`, explain significant scientific concepts where readers encounter them in libraries and modules. Make the physical and mathematical foundations, practical relevance, and relationships understandable to developers outside the specialty. Link to authoritative literature, standards, and learning resources for more depth. Apply the [documentation workflow](../siderust-rust-engineering/references/documentation.md) when model guidance changes.
