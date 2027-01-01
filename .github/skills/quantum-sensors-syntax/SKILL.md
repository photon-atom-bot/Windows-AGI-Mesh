---
name: quantum-sensors-syntax
description: Use when editing or reviewing this repository’s manually dispatched QDK syntax-only consumer, README, or GitHub Actions workflow.
---

# Quantum Sensors Syntax Consumer

Use this repository only as a consumer of the reusable `quantum-sensors-syntax` validator. The README identifies the upstream Q# file as `WINDOWS-AI-QUANTUM-AGENT/AGENTS/sensors/QuantumSensors.qs`, pinned to commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. Its planned QDK check loads/compiles syntax in an isolated project; it does not run operations or validate quantum results, Azure Quantum, QPU, or hardware.

## Triggers

Apply these instructions when changing or reviewing the consumer workflow, its dispatch behavior or suite reference, or repository documentation about what the check validates. Do not treat this repository as the validator implementation or infer undocumented package APIs.

## Workflow

1. Read the README and the relevant workflow under `.github/workflows/` before editing. Keep investigation limited to those consumer-facing files unless the requested change requires more.
2. Preserve the manual `workflow_dispatch` boundary. Do not start or broaden automatic workflow triggers unless explicitly requested.
3. Keep claims aligned with syntax-only validation. Treat the README’s `@main` reference as provisional: do not silently change it or claim a published suite version/15-ID support; verify a release reference in authoritative repository documentation before asserting one.
4. Make the smallest targeted change. Do not invent options, APIs, validation behavior, or test outcomes absent from repository evidence.
5. Review the diff and perform safe static checks appropriate to the edit, such as checking workflow YAML/action syntax when suitable tooling is already available. A QDK syntax compilation may be reported only if it is actually run in an isolated syntax-check context; do not execute Q# operations. Do not dispatch workflows, publish, or deploy unless explicitly authorized.
6. Report the files changed and exact checks performed, distinguishing static inspection, syntax compilation, and workflow execution. State unavailable checks and limits plainly; never imply runtime, quantum-result, cloud, QPU, or hardware validation.

## Scope and safety

Do not modify upstream source or validator implementation as part of an ordinary consumer change. Do not claim the planned suite check has passed: the README says modules still need to pass Actions after an updated suite is published. For benchmark or performance requests, avoid expensive or hardware-affecting workloads unless explicitly asked; prefer static reasoning and bounded, non-invasive checks.
