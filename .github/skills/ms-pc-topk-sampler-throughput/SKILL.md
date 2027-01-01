---
name: ms-pc-topk-sampler-throughput
description: Use when changing or reviewing this repository’s pinned TopKSampler throughput-validator consumer, or when explicitly asked to run or interpret its validation.
---

# TopKSampler throughput consumer

This repository is a thin Microsoft PC Management validator consumer, not the TopKSampler implementation. Its README documents one upstream validator, `topk-sampler-throughput`, pinned to revision `797d19f43d102209b4a4409535e5d1bc229c5aec`. The validator warms up 20 times, measures 500 samples with a vocabulary of 32,768 items, and compares measured throughput with `OPENCLAW_MIN_SAMPLER_OPS`. The README says the microbenchmark is host-, load-, and JIT-sensitive; its default floor of 1 op/s is not a published Ryzen Halo performance result and it does not test sampling-distribution quality.

## Workflow

1. Read `README.md` first. For invocation or pin changes, inspect `.github/workflows/validate-upstream.yml` and compare it with the README; do not explore the upstream implementation unless the task explicitly requires that separate investigation.
2. Keep the validator ID and pinned revision consistent wherever this consumer invokes or documents them. If intentionally upgrading the suite/source revision, update both references together and state the chosen revision; do not guess a replacement SHA.
3. Keep changes within this consumer: its documentation and invocation wiring. Do not implement, alter, or claim to repair upstream sampler behavior here.
4. Choose verification based on the request. For syntax-only or documentation/workflow changes, use static checks only (for example, inspect the diff and parse changed YAML when a suitable parser is available). Do not imply runtime, hardware, or benchmark validation from static checks.
5. Run the benchmark only when explicitly asked. It is a performance workload and may affect the host; first confirm that the available environment and requested conditions are appropriate. The README’s documented command is:

   ```text
   cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && OPENCLAW_MIN_SAMPLER_OPS=1 dotnet test tests/OpenClaw.RyzenHalo.PerformanceTests/OpenClaw.RyzenHalo.PerformanceTests.csproj --filter 'FullyQualifiedName~TopKSamplerMeetsConfiguredThroughputFloor'
   ```

   Do not silently raise the throughput floor, present a result from a different host as a hardware guarantee, or claim execution succeeded without observing its output.

## Report evidence and limits

Summarize the files changed and the checks actually performed. For static-only work, label verification as static/syntax-only. For an explicitly run benchmark, report the command, configured floor, environment details that are known, and observed output; call out missing or incomparable host details. Distinguish README-documented behavior from facts verified by a run, and state clearly when no runtime or hardware test was performed.
