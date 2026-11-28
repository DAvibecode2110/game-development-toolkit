# Codex Prompt — Full Visual Regeneration

## 1. Deliverable and context
Create a complete new version of [exact visual/asset/scene/UI].
Purpose and in-game context: [context].
Engine/tool/version: [known value or UNKNOWN].
Output format, dimensions, aspect ratio, resolution: [specification].

## 2. Reference map
- REF-A: [role; exact properties it controls; features not to copy].
- REF-B: [role; exact properties it controls; features not to copy].
References are not interchangeable. Do not use one reference to override another outside its assigned role.

## 3. Complete visual specification
[Describe the intended whole result: composition, focal hierarchy, silhouette, layout, typography, palette, lighting, materials, detail density, states/motion, and required content.]

## 4. MUST PRESERVE
- [Concrete approved properties.]
- [Framing, identity, proportions, wording, palette, style, or layout as applicable.]
Do not reinterpret or improve these properties.

## 5. MUST CHANGE
- [Exact finding and desired result.]
- [Evidence/reference and allowed tolerance if known.]

## 6. SHOULD IMPROVE
- [Optional refinements consistent with the brief.]
Do not let these override MUST PRESERVE or add unrequested concepts.

## 7. MUST NOT TOUCH
- [Unrelated files, assets, systems, scenes, logic, and protected regions.]
- Do not perform a project-wide refactor.
- Do not delete or overwrite source assets unless explicitly authorized.

## 8. Technical and integration constraints
[Engine, import/export, resolution, anchors, pivots, sprite rules, performance, accessibility, responsive behavior, naming/path, etc. Only include confirmed or clearly labeled assumptions.]

## 9. Execution boundary
Recreate the complete requested visual deliverable from this specification. This does not authorize changes outside: [exact files/assets/scene/region]. If a broader change is necessary, stop and explain why before proceeding.

## 10. Acceptance criteria
- [Observable criterion 1.]
- [Observable criterion 2.]
- Every MUST PRESERVE item remains intact.
- No unauthorized file or system changes.
- No new unacceptable regression.

## 11. Output and verification
Return the complete deliverable, exact changed-file list, assumptions/limitations, and a criterion-by-criterion verification report. Provide a render/screenshot/export when supported. If a requirement cannot be met or verified, say so explicitly; do not silently substitute another design.
