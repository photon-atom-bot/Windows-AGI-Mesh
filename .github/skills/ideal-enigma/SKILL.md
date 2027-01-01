---
name: ideal-enigma
description: Use when working in photon-atom-bot/ideal-enigma to orient, make requested changes, or verify them while avoiding assumptions beyond its sparse documentation.
---

# ideal-enigma repository workflow

## Known context

The public repository page identifies the default branch as `main` and lists only `README.md` at the top level. The README contains only the heading `ideal-enigma`; it does not explain the project’s purpose, APIs, implementation, or validation process. Treat these as limits of the inspected public sources, not claims about other local or private content. The package name associated with this task is `@alexandrepedrosaai/ideal-enigma`; do not infer package behavior from its name.

## Workflow

1. Before acting, inspect the relevant local README and top-level files, then the specific files needed for the requested task. Let repository evidence, not the repository or package name, establish intended behavior.
2. Make the smallest change that directly addresses the request. Preserve existing conventions found in the relevant files; if essential context is missing, state the uncertainty and avoid inventing APIs, architecture, or requirements.
3. Verify proportionately using available, documented project instructions. If none exist, do not invent a test command. For syntax-only requests, perform syntax/static checks only and clearly distinguish them from runtime or hardware validation.
4. For benchmark or performance requests, inspect the proposed measurement and scope first. Avoid expensive, long-running, or hardware-affecting workloads unless the user explicitly asks for them; prefer static review or a clearly bounded, low-impact check when appropriate.
5. Report the files changed, the exact checks run and their outcomes, and any limitations or assumptions. Do not claim tests, runtime behavior, hardware behavior, or performance results that were not verified.

## Scope boundaries

Do not broaden a task into a deep audit or infer the project’s purpose from its name. Do not introduce package manifests, scripts, APIs, or tests unless the user’s task calls for them. Keep claims tied to inspected files and actual verification evidence.
