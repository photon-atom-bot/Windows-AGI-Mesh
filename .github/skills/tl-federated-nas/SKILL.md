---
name: tl-federated-nas
description: Use when modifying or reviewing this repository’s manual caller, GitHub Actions configuration, or README for the `tl-federated-nas` validator and its reusable Transfer-Learning validation suite.
---

# tl-federated-nas consumer repository

Use this skill for changes in `photon-atom-bot/tl-federated-nas`, a consumer repository that the README describes as calling one validator from a reusable Transfer-Learning suite. The README identifies the validator as `tl-federated-nas`, its upstream source as `Transfer-Learning/python/autodl/federated_nas.py`, and the reviewed source revision as `400dfc0533c7026a6927762a875cdf8aa2b67516`. Treat these as documented references, not proof of the current upstream state.

## Workflow

1. Read the repository README and inspect only the relevant top-level workflow/configuration files before editing. Keep the change aligned with the consumer role; do not assume this repository contains or owns the validator implementation.
2. For caller or workflow changes, check the current README statements before changing invocation behavior. It documents a manual caller to avoid running before the reusable workflow is published in the owner's repository, and says `@main` is provisional. Do not dispatch validation or replace the reference based on guesswork. Before dispatch, the README says to pin to the immutable SHA of the owner's commit that contains the suite; verify that prerequisite from authoritative repository evidence if the task explicitly requires dispatch.
3. Make the smallest focused change. Preserve distinctions between this consumer, the upstream validator source, and the reusable workflow owned elsewhere. Do not invent validator inputs, outputs, interfaces, execution guarantees, or test results.
4. Verify proportionately. Review the diff and changed YAML/Markdown for syntax and consistency. Only run syntax/static checks when the relevant source is available and the task calls for them; report exactly what was checked. The README's `python -m py_compile` example is static syntax/bytecode validation, not a runtime or federated-workload test.
5. Report changed files, checks performed and their outcomes, plus any assumptions, missing upstream evidence, or unverified behavior. Explicitly state when runtime, distributed communication, or hardware behavior was not tested.

## Boundaries and safety

- Do not perform a deep audit of the upstream Transfer-Learning project unless explicitly asked; this consumer repository's README and top-level files are the initial scope.
- Do not dispatch workflows, trigger remote validation, or claim the reusable suite is published unless the user asks and the owner's immutable commit reference is verifiable.
- For syntax-only consumers, keep validation syntax/static; do not imply runtime, federated execution, distributed communication, or hardware validation.
- For benchmark or performance requests, avoid expensive or hardware-affecting workloads unless explicitly asked. Prefer explaining the static evidence available and the additional authorization or setup needed for a real benchmark.
- Distinguish documented facts from inference. If required upstream details cannot be verified, preserve that limitation rather than filling gaps with assumptions.
