# Change Control and Risk Management

## Change brief

For substantial tasks, record:
- MUST FIX: exact requested outcome.
- SHOULD IMPROVE: optional improvements and why they matter.
- MUST PRESERVE: working behavior, approved visuals, interfaces, data, compatibility.
- MUST NOT TOUCH: excluded files/systems.
- UNKNOWN: unresolved facts.
- Acceptance criteria: observable proof of completion.
- Affected files/systems and dependencies.
- Validation plan.
- Recovery plan for high-risk work.

## Risk levels

- **Low:** isolated, reversible, clear behavior.
- **Medium:** multiple files, shared components, UI flows, non-critical gameplay.
- **High:** save data, networking, core architecture, physics, economy/progression, build pipeline, destructive operations, production deployment.

High-risk changes require impact analysis, explicit user alignment when material, and a recovery/rollback plan.

## Boundary rules

1. Touch only files necessary for accepted scope.
2. Preserve pre-existing local modifications.
3. Avoid incidental formatting and refactoring.
4. Do not silently change public interfaces, serialized data, project settings, or input mappings.
5. Expand scope only when a real dependency requires it.
6. Explain consequential scope expansion before proceeding.
7. Prefer reversible changes.
8. Do not overwrite source assets or user data without authorization.

## Scope expansion

If a task cannot be completed inside the requested boundary:
- identify the dependency;
- explain why the boundary blocks the task;
- state the smallest required expansion;
- ask one focused question before consequential expansion.
