# Design Specification and Requirement Classification

## Goal

Turn an informal creative request into a concise, complete design brief without flattening the user's taste or inventing details.

## Requirement buckets

### MUST PRESERVE
Approved properties that must not change. Examples:
- character identity, face, silhouette, costume details;
- composition, camera angle, framing, perspective;
- title wording, logo shape, typography hierarchy;
- palette, lighting direction, material identity;
- existing layout, anchors, spacing, or interaction states.

### MUST CHANGE
Explicit requested changes only. Phrase each as:
- target element;
- current observed state;
- desired state;
- evidence/reference;
- allowed range or tolerance, if known.

### SHOULD IMPROVE
Optional refinements that are consistent with the brief. They must never override MUST PRESERVE or add unrequested concepts. If the user has a strong preference, ask before applying a subjective improvement.

### MUST NOT TOUCH
Unrelated elements, code, files, scene structure, game logic, or approved regions outside the requested boundary.

### UNKNOWN / NEEDS DECISION
Only use when ambiguity materially changes the outcome. Do not fill gaps with confident invention.

## Design dimensions to consider

Select only relevant dimensions:
- composition and focal hierarchy;
- scale and proportions;
- silhouette and negative space;
- typography and text hierarchy;
- palette and contrast;
- lighting, shading, material;
- texture/detail density;
- style and rendering language;
- motion, timing, easing;
- UI states, readability, accessibility;
- engine integration and asset constraints.

## Good specification

Weak: "Make the title stronger and more premium."

Better: "Keep the title wording and centered two-line arrangement. Increase the visual weight of line two so it has comparable emphasis to line one. Preserve the current red scarf overlap and the title block's overall center. Do not add glow, bevel, or extra ornament."

## Conflict handling

When two requirements conflict:
1. quote or summarize the conflicting requirements;
2. explain the visual consequence;
3. ask one focused question;
4. do not generate until the conflict is resolved if it affects the core result.
