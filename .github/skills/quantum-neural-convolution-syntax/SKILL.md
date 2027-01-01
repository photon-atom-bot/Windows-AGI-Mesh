---
name: quantum-neural-convolution-syntax
description: Work on this repository’s Q# neural-convolution syntax-validator consumer and workflow. Use for workflow, source-reference, documentation, or static syntax-validation changes.
---

# Quantum Neural Convolution Syntax Consumer

Use this skill only for `photon-atom-bot/quantum-neural-convolution-syntax`. The README describes it in Portuguese as an individual consumer of the owner's reusable `quantum-neural-convolution-syntax` validator for the Q# routines at `WINDOWS-AI-QUANTUM-AGENT/NEURAL/convolution/NeuralConvolution.qs`. The documented source pin is `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. The supplied npm package identity is `@alexandrepedrosaai/quantum-neural-convolution-syntax`; do not infer package APIs or repository implementation details from its name.

## Workflow

1. Read the current README and inspect only relevant files under `.github/workflows/` before changing anything. Confirm current workflow references and triggers from the checked-out files; the README says the caller is `workflow_dispatch`-only and describes `@main` as provisional pending the owner's updated suite release.
2. Identify whether the request concerns the consumer workflow, its documented upstream Q# source/pin, or prose. Keep the change within that scope. Preserve the pinned source commit unless the task explicitly requests changing it and supplies a verifiable replacement. Do not manufacture missing suite identifiers (the README refers to 15 IDs) or guess what an unpublished suite version contains.
3. For syntax-only consumers, validate statically: inspect the relevant workflow/configuration and, only if the repository's documented setup supports it, use QDK to load or compile the Q# file in an isolated project. Do not execute Q# operations. If setup or prerequisites are absent, report that limitation rather than inventing commands or claiming validation.
4. Treat benchmark or performance requests as opt-in. Do not launch costly, resource-intensive, quantum-simulation, cloud, or hardware-affecting workloads unless the user explicitly asks. First clarify the intended scope through the task context and prefer static inspection; never assume a benchmark is part of syntax validation.
5. Review the diff for scope and evidence. Report the files changed, exact static checks performed and their observed outcome, and any unavailable prerequisites or pending upstream/Actions status. Distinguish local checks from Actions results; do not claim a workflow passed unless its run was actually observed.

## Boundaries

- Syntax compilation, if supported, is not runtime validation. It does not prove quantum results and does not validate Azure Quantum, a QPU, or other hardware.
- The README says the modules still need to pass Actions after the reusable suite's updated version is published. Do not imply that future/pending CI has passed.
- Do not broaden this consumer into implementation changes to the upstream Q# routines or reusable suite unless explicitly requested and the relevant repository/context is available.
- Avoid deep audits and unrelated refactors; this repository's documented top-level scope is the workflow consumer and README.
