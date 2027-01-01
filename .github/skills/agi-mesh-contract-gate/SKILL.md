---
name: agi-mesh-contract-gate
description: Validate Windows AGI Mesh contract fixtures against the source CLI without overstating runtime coverage. Use when checking contract fixtures or the source CLI contract gate in this consumer repository.
---

# Agi Mesh Contract Gate

## Contract gate

- Inspect the consumer README, contract fixtures, and source CLI invocation before changing expectations.
- Keep validation limited to the documented contracts and fixture set; distinguish schema/contract conformance from end-to-end runtime behavior.
- Do not broaden accepted inputs or weaken a failing contract without evidence and an explicit request.
- Report which fixtures and CLI checks were reviewed and identify any missing contract coverage.
