---
name: quantum-algorithms-core-syntax
description: Repository-specific guidance for the QDK syntax-only consumer and its manual validation workflow. Use when editing or reviewing this repository’s suite reference, syntax-check configuration, or validation evidence; not for runtime, quantum-result, or hardware validation.
---

# Quantum algorithms core syntax consumer

Use this skill only for work in `photon-atom-bot/quantum-algorithms-core-syntax`, the individual consumer of the reusable `quantum-algorithms-core-syntax` validator. The repository’s README identifies the upstream source as `WINDOWS-AI-QUANTUM-AGENT/ALGORITHMS/core/QuantumAlgorithmsCore.qs`, pinned at commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. Treat these details as documented baseline, not as proof that upstream or the workflow has not changed.

## Workflow

1. Read the repository README and inspect only the workflow/config files relevant to the requested change. Confirm current upstream source, commit pin, suite reference, and dispatch mode from the files before editing; do not infer details from the package name.
2. Keep changes limited to this consumer’s syntax-validation wiring, its documented pin/reference, or explanation of its evidence. Do not modify or claim ownership of upstream algorithm implementation or the reusable validator.
3. Preserve manual-only operation unless the user explicitly requests a workflow change. Do not dispatch Actions or trigger remote validation without explicit authorization.
4. Verify statically: review the diff and workflow/config syntax with available repository checks. Use only checks actually documented or present in the repository; do not invent commands or report unrun checks as passing.
5. Report the files reviewed/changed and checks actually performed. Separate configuration/static evidence from a successful hosted workflow run, and state unresolved dependencies or limitations.

## Validation boundaries

The documented purpose is QDK loading or syntactic compilation of the pinned Q# file in an isolated project. This is syntax/static validation only: it does not execute quantum operations, establish algorithm correctness or quantum results, or validate Azure Quantum, a QPU, or other hardware. The README says the modules still require Actions validation after the suite owner publishes the updated suite; verify current repository state before repeating that as current status.

For syntax-only requests, keep validation syntax/static and make no runtime or hardware claims. For benchmark or performance requests, avoid expensive runs and any workload that could affect hardware unless the user explicitly asks; clarify that such work is outside the syntax-only consumer’s established validation scope.
