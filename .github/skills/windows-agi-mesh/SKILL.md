---
name: windows-agi-mesh
description: Use when modifying, reviewing, or explaining this repository, especially its Q# conventions, benchmark scores, metrics, or security-policy documentation.
---

# Windows-AGI-Mesh repository guide

Use this skill for repository-specific changes and reviews. The repository describes itself as a framework for evaluating and integrating AGI architectures in the Windows ecosystem. Its README points to `docs/DSL.md` for `.qs` circuit conventions, repository layout, and interpretation of declared metrics and security policies.

## Workflow

1. Identify the requested area and read only the relevant documentation and files. For `.qs` circuits or metric/security interpretation, start with `docs/DSL.md`. For the documented Q# capability benchmark, consult `benchmarks/AGI_Mesh_Web.qs` and its README description.
2. Before changing benchmark logic or documentation, preserve the documented meaning and constraints. The README describes `ScoreFromTrials` as converting observed successes into percentages; the capability scores are on a 0–100 scale, with six nonnegative weights and at least one positive weight. It describes quantum consensus as correlated measurement pairs over simulator shots—not AI-agent consensus or evidence of Azure hardware execution.
3. Make the smallest relevant change. Do not infer behavior, supported targets, security guarantees, or project APIs from names alone; verify claims against repository documentation and the specific files involved.
4. Choose verification to fit the request. For syntax-only work, use applicable syntax/static checks only; do not imply runtime or hardware validation. For benchmark or performance work, prefer static review and small, documented checks. Avoid expensive or hardware-affecting workloads unless explicitly asked. Do not invent commands; use repository-documented commands when available.

## Boundaries and reporting

Keep changes within the requested surface. Do not broaden a benchmark into an Azure hardware run or claim simulator results establish hardware behavior. Report the files and evidence examined, the exact checks actually performed and their outcomes, and any checks not run. State limitations plainly—for example, that syntax/static validation does not establish runtime behavior, or that hardware execution was not configured or performed. Separate documented facts from conclusions based on your own checks.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
