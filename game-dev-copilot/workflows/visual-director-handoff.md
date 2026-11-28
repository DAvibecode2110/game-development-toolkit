# Workflow: Handoff to Visual Director

Use when the separate `visual-director` Skill is available and the task requires art direction or visual regeneration.

## Responsibility split

Game Dev Copilot owns:
- gameplay/system requirements that constrain the visual;
- scene/UI integration and runtime behavior;
- technical asset specs and import settings;
- file boundaries, dependencies, build/performance implications;
- technical validation.

Visual Director owns:
- art direction and visual design specification;
- reference roles and approved visual baseline;
- visual error diagnosis;
- full/component visual regeneration strategy;
- complete visual prompts for Codex;
- visual QA and visual regression findings.

## Handoff payload

Provide:
- project/engine/version;
- visual deliverable and in-game context;
- gameplay/UX constraints;
- technical dimensions, format, pivot/anchor, atlas/import requirements;
- authorized asset/files scope;
- protected systems and assets;
- runtime states/variants needed;
- technical acceptance criteria;
- any dependencies or unresolved decisions.

## Return integration

When Visual Director returns a candidate:
1. Do not alter its approved visual intent casually.
2. Check technical format, dimensions, references, import settings, runtime loading, and platform constraints.
3. Integrate within the authorized scope.
4. Test scene/UI behavior and asset lifecycle.
5. Report technical integration separately from visual QA.
6. Do not mark the visual baseline approved; that remains the user's decision.

If Visual Director is unavailable, ask for an explicit visual spec or reference. Do not pretend the handoff occurred.
