# Engine Adaptation Checklist

This is a discovery checklist, not a prescribed architecture. Follow the actual project and version.

## General discovery
- Engine/framework and version
- Language/runtime and SDK versions
- Target platform(s)
- Renderer/pipeline
- Input and physics systems
- Scene/level organization
- Asset import/build pipeline
- Save/network architecture
- Tests/profilers
- Version-control state

## Unity
Check editor version, Built-in/URP/HDRP, scene/prefab/ScriptableObject references, Input System vs legacy, physics timing, coroutines/async, Addressables/Resources, import settings, player settings, domain reload, and target platform. Avoid mass serialized/prefab changes without a safe plan.

## Unreal Engine
Check engine version, Blueprint/C++ split, Gameplay Framework ownership, replication, Enhanced Input, UObject lifecycle/GC, asset loading, build targets, animation/material/render pipeline. Do not migrate Blueprint to C++ or vice versa without justification.

## Godot
Check version, GDScript/C#, scene tree/node ownership, signals/autoloads, process vs physics process, resource UIDs/paths, InputMap, rendering backend, export presets. Preserve node ownership and signal connections.

## Web games
Identify actual stack: Canvas, DOM, WebGL/WebGPU, Phaser, PixiJS, Three.js, React, or other. Check browser/device support, DPR/resize, loading/cache/compression, main-thread/frame loop, resource cleanup, bundle output, input/accessibility, offline needs.

## Custom/other engines
Map equivalents for main loop/time step, rendering/resource ownership, input, scene/entity lifecycle, serialization, assets, build/deploy, profiling, tests.

Never invent engine APIs or version-specific settings. Verify against project files or official documentation when needed.
