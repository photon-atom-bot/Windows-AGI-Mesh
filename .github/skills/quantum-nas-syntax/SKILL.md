---
name: quantum-nas-syntax
description: Use when editing or reviewing photon-atom-bot/quantum-nas-syntax, its Q# NAS syntax-validation workflow, or documentation about the validator’s upstream reference and validation scope.
---

# quantum-nas-syntax

This repository is a consumer of the reusable `quantum-nas-syntax` validator for a Q# neural architecture search (NAS) routine. The README identifies the upstream file as `WINDOWS-AI-QUANTUM-AGENT/AutoML/nas/QuantumNAS.qs` at commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a`. Treat those as documented references, not proof that the current workflow still uses them.

## Workflow

1. Read the README and the relevant workflow file before changing behavior. Keep inspection focused on this consumer repository; do not audit upstream implementation unless asked.
2. Confirm the intended upstream file, commit or suite/package version, and any workflow inputs from repository documentation and the actual workflow configuration. Do not guess package APIs, action inputs, or unpublished behavior.
3. Make the smallest change that serves the requested consumer-side purpose. Preserve the documented `workflow_dispatch` restriction unless the user explicitly requests a trigger change. Treat `@main` as a moving reference; use an immutable published version or commit only when confirmed from project documentation or the user.
4. Verify statically first: inspect the diff, check YAML/Markdown syntax with available local tools if present, and confirm references and dispatch settings. Run only the narrow, syntax-only validation when dependencies and safe setup are available. Do not claim a check passed unless it was actually run and its result observed.

## Boundaries and reporting

- Syntax validation may check whether Q# source loads or compiles syntactically in an isolated project. It does not execute operations, establish quantum results, or validate Azure Quantum, a QPU, or other hardware. Do not describe it as runtime, hardware, or scientific validation.
- For syntax-only consumers, keep validation syntax/static. For benchmark or performance requests, avoid expensive workloads and anything that can affect hardware unless the user explicitly asks for it; clarify scope before expanding beyond the static check.
- Report the files changed, the exact verification performed and observed result, and any unverified dependency, version, or upstream assumption. Separate planned checks from completed checks. If Actions or a published suite version is unavailable, state that limit rather than implying successful validation.
