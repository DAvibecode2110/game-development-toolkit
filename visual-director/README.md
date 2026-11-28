# Visual Director — Final Release (v3)

A Claude Skill for visual direction and controlled Codex execution in game/interactive projects.

## Package contents
- `SKILL.md`: activation, role boundaries, operating rules, and main workflow.
- `references/`: design specification, references, error analysis, regeneration, execution contract, QA, measurement, engine adaptation.
- `workflows/`: first generation, regeneration, component regeneration, QA, approval/versioning, cross-skill handoff.
- `templates/`: reusable design brief, Codex prompts, QA report, iteration log.
- `examples/`: UI redesign, character redesign, regression recovery.

## Install in Claude.ai
1. Open Claude settings and find the Skills/Capabilities area (label may vary by product version).
2. Enable Skills if required.
3. Upload this ZIP as a Skill.
4. Start a new conversation or invoke the Skill for visual work.
5. Check that Claude can read the Skill before relying on it for a project.

## Install in Claude Code
1. Extract the ZIP.
2. Place the `visual-director` folder in the project's `.claude/skills/` directory, or in your user-level Claude skills directory if you want it available across projects.
3. Ensure the folder contains `SKILL.md` at its root.
4. Restart/reload the Claude Code session if the Skill is not detected.
5. Ask Claude Code to use `visual-director` for a visual task.

Example project layout:
```text
your-game/
└── .claude/
    └── skills/
        └── visual-director/
            ├── SKILL.md
            ├── references/
            ├── workflows/
            ├── templates/
            └── examples/
```

## Important operating note
This Skill does not itself create a Codex connection. If the current environment has no direct Codex integration, Claude prepares complete prompts for you to copy into Codex. It must not claim a handoff or visual inspection that did not occur.

## Scope
This Skill specializes in visual direction and visual work with Codex. It is not the general Game Dev Copilot Skill for gameplay architecture, systems engineering, or broad project management.
