---
name: ms-pc-ps-ryzen-performance-script-syntax
description: Use when changing or reviewing this repository’s Ryzen Halo PowerShell syntax-validator wiring, pinned upstream suite/source revision, or validation evidence; keep checks static unless explicitly asked otherwise.
---

# Ryzen Halo script syntax consumer

This repository is a consumer of the upstream reusable validation suite. Its documented validator ID is `ps-ryzen-performance-script-syntax`; it checks PowerShell parser syntax for `Test-RyzenHaloPerformance.ps1`. The source implementation is upstream, not duplicated here. The README identifies the suite/source revision as `797d19f43d102209b4a4409535e5d1bc229c5aec`.

## Workflow

1. Read this repository’s README and inspect the relevant workflow/configuration before changing validator wiring. Keep changes limited to the consumer unless the task explicitly targets upstream code.
2. For pin changes, update the reusable-suite and source revision references together, and only when intentionally upgrading. Do not guess a new revision or claim compatibility without evidence.
3. For syntax-only requests, use the documented validation workflow or PowerShell parser check against the upstream script. The README documents `.github/workflows/validate-upstream.yml` as running on pushes to `main`, pull requests to `main`, and manual dispatch. If checking the parser locally, use PowerShell 7 and the parser-only approach documented in the README; do not invoke the script.
4. Review the diff for accidental changes to pins, validator ID, workflow triggers, or unrelated files. Report the exact check performed and its result.

## Scope and safety

- Treat this repository as validation wiring, not the home of the Ryzen Halo script implementation. Do not invent validator behavior, APIs, test coverage, thresholds, or upstream changes.
- There is no dedicated test file for this consumer, per the README. A parser success establishes syntax only; it does not establish runtime correctness, performance, or hardware compatibility.
- Do not execute the performance script, run benchmarks, or start other expensive or hardware-affecting workloads unless the user explicitly requests them. Even with that request, state the environment and risks before running anything consequential.
- Do not imply runtime or hardware validation from a workflow result or static parser check.

## Report evidence and limitations

State the files/revision examined, the exact static check or workflow evidence available, and whether it was actually run. Separate observed results from inference; note missing PowerShell 7, upstream source, or workflow evidence as a limitation. Explicitly say when no runtime, benchmark, or hardware test was performed.
