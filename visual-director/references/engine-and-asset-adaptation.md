# Engine and Asset Adaptation

## Engine-agnostic first

The visual specification should remain understandable without engine-specific jargon. Add implementation details only when the target engine and version are known.

## Engine adaptation

### Unity
Consider Canvas/RectTransform, anchors, pivots, Canvas Scaler, sprite import settings, pixels per unit, sorting layers, animation clips, prefab boundaries, and render pipeline only when relevant and confirmed.

### Unreal Engine
Consider UMG/Widget Blueprints, anchors, DPI scaling, materials, texture settings, Paper2D/sprite workflows, animation systems, and asset references only when relevant and confirmed.

### Godot
Consider Control containers, anchors/offsets, themes, texture import, Sprite2D/AnimatedSprite2D, CanvasItem, scene/resource boundaries, and project version only when relevant and confirmed.

### Web-based games
Consider viewport scaling, CSS layout, canvas/WebGL dimensions, responsive breakpoints, asset loading, and browser rendering only when relevant and confirmed.

For other engines, inspect project conventions or ask for the engine/version. Do not fabricate settings.

## Asset-type checklist

- **UI/HUD:** hierarchy, readability, safe area, responsive behavior, state variants.
- **Icons:** silhouette, optical balance, grid, stroke weight, legibility at target size.
- **Character:** identity, proportions, silhouette, pose, costume, expression, turnarounds.
- **Environment:** scale cues, navigation/readability, lighting, composition, modularity.
- **Sprite sheet:** frame count/order, cell dimensions, padding, pivot, transparency, loop continuity.
- **Texture/material:** tiling, scale, seams, roughness/normal conventions where supported.
- **VFX:** timing, readability, blend behavior, screen clutter, performance constraints.
- **Animation:** frame consistency, timing, arcs, anticipation, follow-through, loop.
- **Key art/illustration:** focal point, hierarchy, framing, typography, export dimensions.

Do not require every checklist item for every task.
