---
name: ms-pc-ps-deploy-script-syntax
description: Use when editing or reviewing this repository’s upstream validator workflow, pins, or syntax-validation results for the Zenith PowerShell deployment script.
---

# Zenith deployment script syntax consumer

Use this skill for changes to `photon-atom-bot/ms-pc-ps-deploy-script-syntax` and for interpreting its CI results. This repository delegates validator `ps-deploy-script-syntax` to a pinned reusable suite; it is not the validator implementation.

## Workflow

1. Read the repository `README.md` and `.github/workflows/validate-upstream.yml` before changing the consumer workflow. Confirm the configured validator ID, target branch/event behavior, and pinned upstream suite revision against the documented purpose.
2. Keep the consumer narrowly scoped to the upstream syntax validator. If intentionally upgrading the upstream suite/source revision, update both documented pins together and verify the workflow points at the intended revision. Do not invent additional checks or duplicate upstream implementation.
3. Review the diff for unintended workflow changes. Use the documented workflow/manual dispatch for CI verification where appropriate. The README’s parser command requires the upstream source checkout and `pwsh` 7; it performs a PowerShell parser check only. Do not claim that command ran successfully unless you ran it and observed its result.
4. Report the files/revision examined, the exact static check or workflow result observed, and any missing prerequisites or unverified items. Preserve and report failures rather than masking them.

## Boundaries and safe verification

- Validation is syntax/static only: successful parsing does not establish deploy correctness or runtime behavior.
- Do not run the deployment script, publish or modify a host, or imply checks of host readiness, health, or rollback.
- Avoid runtime, hardware-affecting, or expensive performance workloads; this consumer is not a benchmark.
- Do not infer undocumented APIs, implementation details, or test coverage. The README states there is no dedicated deploy test; report that limitation when relevant.
