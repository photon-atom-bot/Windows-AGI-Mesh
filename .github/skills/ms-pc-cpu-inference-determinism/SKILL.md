---
name: ms-pc-cpu-inference-determinism
description: Use when maintaining this repository’s pinned upstream CPU inference determinism validator, workflow wiring, documentation, or validation results.
---

# Microsoft PC Management CPU inference determinism consumer

Use this skill for changes to the consumer workflow, its upstream suite/source pins, validator selection, README, or the interpretation of reported results. This repository is an invocation layer; it does not own or duplicate the inference implementation.

## Workflow

1. Read the repository README and the specific workflow or documentation being changed. Treat the README’s pinned upstream suite revision and validator ID (`cpu-inference-determinism`) as the stated contract; do not guess at upstream interfaces or behavior.
2. Keep the consumer focused on invoking that one upstream validation. When intentionally upgrading the upstream suite/source revision, identify every related pin and update them consistently; explain the reason in the change. Do not silently broaden the validator or move implementation changes into this consumer.
3. Match verification to the request. For workflow/documentation-only edits, inspect the diff and use syntax/static checks for the edited YAML or Markdown where available. A syntax-only check establishes syntax/static validity only—not compilation, runtime correctness, determinism, or hardware behavior.
4. Run the upstream test command or workflow only when the user explicitly requests execution or it is necessary for the requested change and appropriate in the environment. The README documents a .NET test command and states that the cited upstream revision has a C# syntax error preventing compilation; confirm current evidence before presenting that as the current state. Do not report a test as passed unless it actually ran and passed.
5. Report the exact files and pins inspected or changed, the checks actually performed and their results, and any unverified upstream/runtime behavior. Distinguish this consumer’s wiring from evidence about the upstream implementation.

## Boundaries and safety

- Do not implement, patch, or claim ownership of the upstream CPU backend or its tests from this consumer repository.
- Do not invent workflow inputs, APIs, test semantics, or behavior beyond repository documentation and evidence you inspected. The README describes a check comparing identical inferences and expecting equal tokens and a length of six; attribute that description to the README unless independently verified.
- Do not run benchmarks, repeated inference loops, or other expensive or hardware-affecting workloads unless the user explicitly asks. Prefer static inspection for syntax-only requests; do not imply that static validation exercises runtime or hardware.
- Treat a referenced upstream test command as a documented command, not proof that the suite currently compiles or passes. State environment prerequisites or limitations when relevant.
