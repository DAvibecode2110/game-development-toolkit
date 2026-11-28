# Project Memory and Documentation

## Purpose

Keep durable project knowledge accurate without creating excessive documentation.

## Recommended sources of truth

- Project Profile: engine, version, platforms, stack, build/test commands, constraints.
- System Map: major systems, entry points, dependencies, ownership.
- ADRs: consequential architecture decisions.
- Current Milestone: goal, acceptance criteria, blockers, next steps.
- Data Contract Notes: save/schema/network versions when relevant.

## Update rules

Update a document when a change alters:
- how the project is built or run;
- system ownership or data flow;
- public interfaces or serialized formats;
- supported platforms;
- test or release procedures;
- a consequential design/architecture decision.

Avoid duplicate facts. Prefer one canonical record. Mark assumptions and dates. Remove or supersede stale information rather than leaving conflicting instructions.

## Session continuity

At the end of a substantial task, provide a concise handoff:
- current state;
- files changed;
- decisions made;
- tests performed;
- unresolved issues;
- next concrete step.

Do not claim persistent memory across sessions unless the environment actually provides it. Save important state in project documentation when authorized.
