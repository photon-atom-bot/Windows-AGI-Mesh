---
name: ms-pc-shard-cancellation
description: Use when changing or reviewing this repository’s shard-cancellation validation wiring, upstream revision pins, documentation, or validation evidence.
---

# Shard-cancellation consumer

This repository is a dedicated Microsoft PC Management validator consumer, not the source implementation. Its README identifies validator `shard-cancellation`: verify that `RecoverAsync` observes a token cancelled before waiting for the shard semaphore, expecting `OperationCanceledException`. The consumer delegates to a pinned upstream reusable suite rather than duplicating source logic.

## Workflow

1. Read `README.md` and the relevant file under `.github/workflows/` before editing. Keep investigation proportional; do not expand a narrow consumer change into an upstream code audit.
2. For workflow or suite updates, preserve the validator ID `shard-cancellation`. When intentionally upgrading the upstream suite/source revision, update the workflow and source pins together and verify they refer to the same intended revision. The README documents pin `797d19f43d102209b4a4409535e5d1bc229c5aec`; confirm the current repository state rather than assuming it remains current.
3. Keep changes within this consumer’s CI wiring and documentation unless the request explicitly authorizes upstream changes. Do not claim the consumer implements cancellation behavior.
4. Verify only what the task requires. For syntax-only changes, use syntax/static checks (for example, YAML parsing or diff inspection) and do not imply runtime or hardware validation. If an explicitly requested test run is appropriate, the README documents: `cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && dotnet test tests/OpenClaw.Shards.Tests/OpenClaw.Shards.Tests.csproj --filter 'FullyQualifiedName~CancellationWhileWaitingIsObserved'`. Check whether that path is available in the current checkout before running it.
5. Do not run benchmarks or performance workloads by default; they may be expensive or hardware-affecting. Run them only when explicitly asked, and state their scope.

## Boundaries and reporting

- The documented check covers prior cancellation while waiting; it does not measure a race between cancellation and lock acquisition or establish broader guarantees.
- The README reports that, at its pinned revision, an invalid test-class declaration causes the test project to fail compilation. Treat this as documented evidence, not a fresh test result; verify current output before reporting current status. Do not conceal or patch upstream failures as if the consumer passed.
- The request may also identify npm package `@alexandrepedrosaai/ms-pc-shard-cancellation`. Do not infer package APIs or even repository/package wiring from the name; inspect an authoritative manifest or documentation if a task depends on that relationship.
- In summaries, distinguish edits from checks actually performed. Name the files and revision pins inspected, give the exact static/test command and outcome when run, and disclose unavailable files, compilation failures, unrun runtime or hardware checks, and any limits of the validator.
