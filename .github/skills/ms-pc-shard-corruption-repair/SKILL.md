---
name: ms-pc-shard-corruption-repair
description: Review shard-corruption detection and repair expectations while protecting persistent data. Use when inspecting or changing the shard-corruption repair validator or its fixtures.
---

# Ms Pc Shard Corruption Repair

## Shard corruption repair

- Inspect the consumer README and test fixtures to determine whether the task concerns detection, repair planning, or actual repair.
- Use disposable fixtures for validation; never mutate real shard data or claim recoverability without evidence.
- Keep corruption scenarios and expected integrity outcomes explicit and deterministic.
- Separate a detected fault from a completed repair, and report the exact evidence and limitations.
