# Workflow: Visual Regeneration After a Bad Result

1. Treat latest output as a candidate, not baseline.
2. Compare it against the approved baseline and role-mapped references.
3. Extract concrete findings: observed vs expected, evidence, severity, allowed change, protected boundary.
4. Separate objective mismatch from subjective preference.
5. Attribute the failure only when evidence supports it.
6. Choose FULL by default; COMPONENT only if all isolation conditions pass.
7. Reconstruct a complete self-contained prompt from the full design spec and accepted decisions.
8. Explicitly state immutable properties, authorized changes, exclusions, technical constraints, and file boundaries.
9. Request a fresh complete output. Do not ask for an incremental patch unless component regeneration is justified.
10. Audit every criterion and check for new regressions.
11. Record the iteration.
12. If the same criterion failed twice, stop and reassess.
13. Request explicit user approval before updating baseline.
