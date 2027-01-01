---
name: ms-pc-ps-ryzen-benchmark-wrapper-syntax
description: Maintain this repository’s pinned upstream PowerShell syntax-validation consumer. Use when changing its validation workflow, revision pins, or documentation, or when checking wrapper syntax; do not run hardware benchmarks unless explicitly asked.
---

# Ryzen benchmark wrapper syntax consumer

This repository delegates one validator, `ps-ryzen-benchmark-wrapper-syntax`, to an upstream reusable suite. Its documented purpose is to parse the upstream `Invoke-RyzenHaloBenchmarks.ps1` script. It is not the implementation repository and does not provide a dedicated wrapper test or evidence of benchmark behavior.

## Use this skill when

- Editing or reviewing `.github/workflows/validate-upstream.yml` or documentation about the validation consumer.
- Updating the upstream reusable-suite or source revision pins.
- Checking PowerShell syntax for the upstream wrapper.
- Asked to run or interpret Ryzen benchmark performance work; first apply the safety boundary below.

## Workflow

1. Read this repository’s README and the specific consumer workflow or documentation involved. Keep investigation shallow unless the task explicitly expands scope. Treat the README’s validator ID, pinned revision, upstream workflow, and source-script path as the documented contract; do not infer undocumented APIs or runtime behavior.
2. For a requested pin upgrade, verify the intended upstream revision and update the suite/source pins together wherever this repository documents or uses them. Report the exact revision and files checked. Do not silently change the validator ID or claim that changing a pin proves compatibility.
3. For syntax-only work, use only static/syntax validation. The README documents PowerShell’s parser as the upstream check. Run that parser check only when the pinned source is available and the task/environment calls for it; do not execute the benchmark script. If PowerShell or the pinned source is unavailable, report that limitation rather than substituting a runtime test.
4. Keep changes to this consumer focused on delegation and accurate documentation. Do not duplicate upstream implementation, suppress or disguise upstream failures, or claim this repository validates benchmark results, hardware identity, or performance.
5. Before finishing, review the diff for unintended changes and state what was changed, the exact validation performed (including revision where relevant), its result, and anything not verified.

## Workload and hardware boundary

Do not launch a benchmark or other expensive, sustained, or hardware-affecting workload unless the user explicitly asks. A parser success establishes syntax acceptance only; it is not runtime, .NET/project, Ryzen hardware, stability, or performance validation. If performance measurement is explicitly requested, confirm that the task truly requires running the workload and clearly separate any such evidence from this consumer’s syntax check.

## Evidence and limitations

The README says the consumer invokes the upstream suite with `validator_id: ps-ryzen-benchmark-wrapper-syntax` on pushes to `main`, pull requests to `main`, and manual dispatch, and that there is no dedicated test file. Report the observed check or CI result rather than assuming it ran. Distinguish locally performed parser/static checks from upstream CI evidence, cite the relevant revision, and explicitly say when runtime behavior or hardware performance was not tested.
