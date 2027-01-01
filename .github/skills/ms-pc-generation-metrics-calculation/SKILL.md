---
name: ms-pc-generation-metrics-calculation
description: Check generation-metric calculations, units, edge cases, and deterministic expectations. Use when reviewing the generation-metrics calculation validator or its fixtures.
---

# Ms Pc Generation Metrics Calculation

## Generation metrics

- Inspect the validator description and fixtures before asserting formulas, units, or expected values.
- Check denominator and zero-duration cases, numeric finiteness, and consistency between input samples and reported metrics.
- Prefer small deterministic fixtures; do not run performance workloads unless explicitly requested.
- Report formula evidence, boundary coverage, and unverified performance behavior separately.
