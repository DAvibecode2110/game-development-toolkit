# Codex Prompt — Isolated Component Regeneration

## Component and boundary
- Exact component/asset/file:
- Exact region or replacement boundary:
- Reason this is isolated:

## References
- REF-A: [role].
- REF-B: [role].

## Integration contract
- Dimensions:
- Anchor/pivot:
- Parent/container:
- Export/import format:
- Naming/path:
- States/variants:
- Dependencies:

## MUST PRESERVE
- Component interface and integration contract.
- Parent layout and neighboring elements.
- Global style/tokens unless explicitly authorized.

## MUST CHANGE
- [Exact component changes.]

## MUST NOT TOUCH
- Do not move, resize, restyle, or rewrite neighboring elements.
- Do not alter parent layout or global design tokens.
- Do not modify unrelated files, logic, scenes, or settings.

## Acceptance criteria
- Component matches the specification.
- Integration contract remains unchanged.
- No neighboring element shifts or changes.
- No unrelated files/systems are modified.

## Output
Return replacement component/asset, exact changed-file list, and evidence that surrounding layout and integration remain intact. If isolation proves false, stop and report rather than expanding scope.
