---
name: siderust-marreq-traceability
description: Trace a Siderust code change, review, or verification result to Marreq requirements and assess requirement impact.
---

# Siderust requirement traceability

1. Use the connected Marreq tools with project ID 5. Find the requirement by reference code or relevant search terms, then read its current version by requirement ID. Capture the reference code, version ID, applicability, requirement status, and approval state. Use the release's identified baseline when assessing release qualification.
2. Read relevant parent and child relationships and linked verification definitions. Use version IDs when inspecting links, confirm their direction, and follow pagination within the assessment scope. Distinguish requirements directly affected by the change from those affected through dependencies.
3. Map each applicable requirement to the owning checkout and exact path, symbol, or test. Record the software revision or identify a working-tree change. For executed verification, record the command, configuration, and observed result. Label inferred mappings, planned checks, and gaps in coverage.

Use read operations by default. Write to Marreq only when the user has authorized the specific update. If the connector or a capability is unavailable, continue with local evidence and identify which requirement versions, links, or verification records remain unconfirmed.
