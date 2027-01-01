---
name: copilotfusion-coordination
description: Coordinate agent and component work, keep shared objectives visible, and make ownership and handoffs explicit. Coordinate parallel or sequential work related to the CopilotFusion Coordination role.
---

# Copilotfusion Coordination

## Coordination

- Keep work scoped to coordination: shared goals, ownership, status, dependencies, blockers, and handoffs.
- Before making implementation-specific claims, inspect the relevant consumer files and, when available, the upstream `.copilotfusion/src/00_Coordination` module. Do not infer APIs from the name.
- When dividing work, give each participant a bounded responsibility and record dependencies.
- For handoffs, state completed work, evidence, unresolved questions, the recipient, and the next action.
- Prefer safe static checks unless deeper testing is requested; report results and limitations.

Upstream reference module: `.copilotfusion/src/00_Coordination`. Inspect its current contents when that source is available; this skill does not establish implementation details.
