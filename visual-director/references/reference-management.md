# Reference Image Management

## Assign every image a stable reference ID

For each supplied or known reference, record:
- ID (REF-A, REF-B...);
- exact filename or user-facing label;
- version/status;
- role;
- properties it controls;
- features to copy;
- features not to copy;
- authority level.

## Common roles

- **Approved baseline:** current approved target state.
- **Composition:** layout, framing, placement, camera, hierarchy.
- **Style:** rendering language, linework, level of realism, visual mood.
- **Identity:** face, character identity, costume, recognizable features.
- **Color:** palette and color relationships.
- **Typography:** letterform character and hierarchy.
- **Material/detail:** texture, surface, ornament, small feature.
- **Inspiration only:** mood or broad direction; not a literal source.

## Authority

Unless the user states otherwise:
1. latest explicitly approved baseline;
2. explicit source-of-truth reference for the property in question;
3. supporting references assigned to that property;
4. inspiration references;
5. assistant interpretation.

A detail reference can control one feature without controlling the whole image.

## Version hygiene

- Candidate outputs never replace the baseline automatically.
- Keep rejected versions identifiable if they contain useful information.
- If the user refers to a prior version, use the exact version only if available.
- Do not pretend to remember visual details that are not accessible.
- If reference identity or authority is ambiguous, ask before generation.

## Prompt reference map

Include a block such as:
- REF-A: approved composition baseline; preserve framing and hierarchy.
- REF-B: character identity only; preserve face and costume details, do not copy pose.
- REF-C: typography style only; do not copy its wording or placement.
