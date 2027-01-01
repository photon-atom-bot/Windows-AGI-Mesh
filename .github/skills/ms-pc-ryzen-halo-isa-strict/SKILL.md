---
name: ms-pc-ryzen-halo-isa-strict
description: Use when changing or reviewing this repository’s validator wiring, pinned upstream suite revision, documentation, or Ryzen Halo strict ISA validation.
---

# Ryzen Halo strict ISA consumer

This repository selects one validator from a pinned upstream Microsoft PC Management validation suite. Its README identifies the validator as `ryzen-halo-isa-strict`. In strict mode, the declared requirements are AVX2, AVX-512F, and at least 16 logical processors. The consumer invokes upstream validation; it does not own or duplicate the implementation.

## Workflow

1. Read `README.md` and the relevant file under `.github/workflows/` before changing repository wiring. Keep work focused on this consumer.
2. Check that the validator ID and pinned upstream revision agree wherever they are declared. The README says to update the suite and source revision pins together when intentionally upgrading.
3. Match verification to the request. For syntax-only changes, use syntax or static checks on the changed files. Do not infer runtime or hardware behavior from those checks.
4. Run the documented strict-mode `dotnet test` command only when the user explicitly requests host validation and the environment is suitable. The README lists .NET SDK 10 and a compatible host as requirements; strict validation can fail when AVX-512F is unavailable or the host has fewer than 16 logical processors.
5. Keep benchmark or performance workloads out of routine checks. Do not start expensive or hardware-affecting workloads unless the user explicitly asks.

## Boundaries and reporting

Do not implement or change upstream validator behavior from this consumer repository. Do not invent APIs, test outcomes, or requirements beyond the repository documentation.

Report the files and checks actually inspected or run. Separate static or syntax results from host validation, name the relevant pinned revision when discussing upstream results, and state when hardware or runtime validation was not performed. Treat this consumer’s result as upstream validation evidence; do not hide or patch over a failure here.
