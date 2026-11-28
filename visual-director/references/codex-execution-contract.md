# Codex Execution Contract

## Purpose

Protect the project while Codex creates or regenerates visuals.

## Every task must state

### Authorized scope
- allowed files, assets, scene, component, or folder;
- allowed operations: create / edit / replace / export;
- whether overwriting is permitted;
- expected output paths and names.

### Protected scope
- unrelated code and systems;
- gameplay logic and data;
- scene hierarchy not involved;
- project settings and import configuration;
- approved assets outside the target.

### Required report
Codex should return:
- exact files created/modified/deleted;
- concise summary of changes;
- assumptions and unresolved questions;
- output/render/screenshot if available;
- acceptance criteria verification;
- anything it could not perform or verify.

## Prohibited by default

Unless explicitly authorized:
- delete or overwrite source assets;
- rename or move unrelated files;
- refactor project architecture;
- change gameplay/input/save systems;
- alter global design tokens or project-wide settings;
- silently substitute an asset or format;
- claim successful testing without evidence.

## If Codex proposes broader changes

Ask it to stop and explain why the broader change is necessary. Obtain user approval before expanding scope.

## Tool capability honesty

The prompt must not assume Codex can inspect a running game, view an image, generate a render, or manipulate a particular editor unless the current environment supports it. If not supported, request the closest feasible artifact and disclose the limitation.
