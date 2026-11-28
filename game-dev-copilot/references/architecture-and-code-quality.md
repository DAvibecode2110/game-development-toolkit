# Architecture and Code Quality

## Discovery first

Inspect current modules, entry points, dependencies, ownership, data flow, lifecycle, and project conventions before proposing architecture.

## Design a system

Define:
- responsibility and non-responsibilities;
- owner/lifecycle;
- inputs, outputs, events, and data contracts;
- dependencies and coupling;
- error/failure behavior;
- test seams;
- performance constraints;
- migration/integration path.

## Complexity test

Before adding an abstraction, ask:
- Does it solve a current problem?
- Is there more than one real use case?
- Does it reduce coupling or merely move it?
- Can the existing pattern handle the requirement?
- What is the maintenance cost?

Avoid pattern-first architecture, speculative plugin/framework adoption, and unnecessary global managers.

## Code quality

Prefer:
- clear names and cohesive responsibilities;
- explicit state transitions;
- bounded side effects;
- predictable lifecycle;
- error handling at system boundaries;
- tests for critical rules;
- comments explaining why, not restating code.

Do not refactor unrelated code during a feature fix.

## Architecture Decision Record

For consequential decisions record:
- Context/problem;
- Constraints;
- Options considered;
- Decision and rationale;
- Trade-offs/consequences;
- Revisit conditions.
