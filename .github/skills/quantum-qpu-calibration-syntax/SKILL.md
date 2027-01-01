---
name: quantum-qpu-calibration-syntax
description: Guidance for the manual QDK syntax-only consumer of quantum-qpu-calibration-syntax. Use when changing or reviewing its Q# calibration input, pinned upstream reference, or GitHub Actions caller workflow.
---

# Quantum QPU calibration syntax consumer

This repository is a consumer of the reusable `quantum-qpu-calibration-syntax` validator (`@alexandrepedrosaai/quantum-qpu-calibration-syntax`). Its README identifies the upstream Q# input as `WINDOWS-AI-QUANTUM-AGENT/HARDWERE/CALIBRATION/QPUCalibration.qs`, pinned to commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. Treat the README and current workflow configuration as the authority; do not infer validator APIs or capabilities beyond what those files establish.

## Workflow

1. Read the README and inspect only the relevant files under `.github/workflows/` and any changed Q# input. Preserve the repository’s manual `workflow_dispatch` invocation boundary unless the request explicitly changes it.
2. For upstream-reference changes, verify the requested file path and commit against the user’s instruction or documented upstream source. Do not silently replace a pinned reference with a moving branch.
3. Keep the validation purpose narrow: load/compile Q# syntax in an isolated project using the configured QDK-based check. Make syntax/static edits only when that is the requested consumer behavior; do not add execution or hardware-facing steps.
4. Verify with the repository’s documented/configured static or syntax check only when it is available and safe to run. If the Actions check depends on a reusable-suite release or unpublished change, report that prerequisite instead of claiming success.
5. Review the diff for unintended workflow triggers, changed upstream pins, unrelated edits, or newly introduced execution behavior.

## Boundaries and safety

- Syntax compilation is not evidence that operations execute correctly, produce quantum results, or work on Azure Quantum, a QPU, or physical hardware. Never describe it as runtime or hardware validation.
- The README notes that the caller is restricted to `workflow_dispatch` and that its `@main` suite reference is provisional pending the owner’s updated release. Check current repository configuration before relying on those details; do not imply a suite update has been published or the workflow has passed without evidence.
- For benchmark or performance requests, do not run expensive workloads or anything that could affect hardware unless the user explicitly asks and the target, authorization, and cost/safety implications are clear. Prefer static inspection and report the limitation.
- Do not invent commands, APIs, expected outputs, passing tests, or guarantees. If no suitable check is documented or safely available, say what was inspected and what remains unverified.

## Report evidence

Summarize the files and references actually inspected or changed, the exact static/syntax check run and its result (if any), and relevant limitations or prerequisites. Clearly distinguish a successful syntax check from any unperformed runtime, quantum-result, cloud, or hardware validation.
