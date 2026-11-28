# Regeneration Strategy

## Default: Full Regeneration

Choose full regeneration when:
- composition/layout/hierarchy/framing/style is involved;
- several elements interact;
- typography changes affect line wrapping or alignment;
- responsive behavior, anchors, or parent layout may change;
- the current output has drifted from baseline;
- previous patches created regressions;
- boundary or dependencies are uncertain.

Full regeneration means recreate the target visual from a complete specification. It does not mean rewrite the project.

## Exception: Component Regeneration

All conditions must be true:
1. target is an isolated component or asset;
2. boundary is explicit;
3. dimensions/interface/anchor/export contract are known;
4. surrounding layout is independent;
5. user authorizes the narrow scope;
6. executor can replace only that component.

If one condition is unknown, default to full regeneration.

## Do not confuse visual regeneration with code refactoring

The prompt must explicitly state which files/assets may change and which project areas are protected.

## After a failed attempt

Do not tell Codex merely to "fix" the last output. Diagnose the error, reconstruct the full prompt from the approved spec and current authorized changes, then request a fresh result.

## Stop condition

If the same requirement fails twice consecutively, stop paraphrasing. Re-evaluate:
- reference quality and roles;
- ambiguity or conflict;
- technical feasibility;
- Codex access/capability;
- whether the design requirement needs a user decision.
