---
name: mixed-reality-link-local-job-simulation
description: Use when changing or reviewing this repository’s local-only Python Job simulator guard, its validation workflow, or its validation scope.
---

# Mixed-Reality-Link local job simulation guard

Use this skill for work in `photon-atom-bot/mixed-reality-link-local-job-simulation`. The README describes a narrow consumer guard for the local-only Python `Job` simulator: its local submission result, rejection of remote mode, and frozen dataclass behavior. It explicitly excludes inference, provider integrations, and real remote execution.

## Workflow

1. Read `README.md` first. Confirm the request still fits the documented guard; do not infer behavior from the upstream project name or repository description.
2. For workflow changes, inspect the relevant file under `.github/workflows/` and trace only the caller’s declared trigger, reference, and validation steps. The README says the caller is manual-only and targets the owner’s `main` because the reusable workflow has not yet been published; it also says to pin an exact owner commit before treating that reference as pinned. Preserve or explicitly address these caveats rather than claiming the workflow is already pinned or runnable.
3. Make the smallest change that maintains the consumer’s stated scope. Keep any added checks limited to the local simulator behaviors described above. Do not create package manifests, scripts, tests, or broader consumers unless specifically requested.
4. Verify conservatively. For a syntax-only request, use syntax/static validation only; do not imply runtime validation. Run only checks already defined and applicable in the repository, and do not invent commands or assert results you did not observe. A runtime smoke check is not evidence of remote execution, integration, inference, or hardware behavior.
5. Avoid expensive or hardware-affecting performance/benchmark workloads unless explicitly requested. This guard is not a benchmark or device-validation suite.

## Scope boundaries

Do not expand the guard into real remote execution, network/provider integration, inference, ASP.NET endpoint validation, or headset/device testing. Do not edit upstream source based on assumptions: the README identifies a reviewed upstream source SHA, but this repository’s purpose is the consumer guard. If a requested change requires upstream behavior or unpublished workflow details, state that dependency and ask for the relevant material rather than guessing.

## Report evidence and limitations

Summarize the files changed and the checks actually performed, naming the command or workflow and its observed result when available. Distinguish static/syntax evidence from runtime evidence. Call out unavailable or unpublished workflow dependencies, unpinned references, and any checks not run. Never describe a local smoke check as proof of real remote execution, provider behavior, or hardware compatibility.
