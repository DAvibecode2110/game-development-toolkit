# Game Development Toolkit

A two-Skill toolkit for building games with Claude and coding agents.

This repository contains two independent Claude Skills that work together through an explicit handoff contract.

## Skills

| Skill | Responsibility | Best used for |
|---|---|---|
| [`game-dev-copilot`](./game-dev-copilot/) | General game-development copilot | Game design, project discovery, architecture, gameplay systems, code, debugging, save data, multiplayer, performance, testing, builds, and release |
| [`visual-director`](./visual-director/) | Visual direction specialist | Art direction, reference management, visual prompt reconstruction, Codex visual workflows, regeneration, visual QA, and regression control |

## How they work together

- Game Dev Copilot owns gameplay requirements, architecture, code, technical asset integration, runtime behavior, and engineering validation.
- Visual Director owns visual intent, art direction, reference roles, visual regeneration prompts, and visual QA.
- When a task spans both areas, use the handoff workflow in `game-dev-copilot/workflows/visual-director-handoff.md` and `visual-director/workflows/cross-skill-handoff.md`.
- The Skills are independent. They do not automatically invoke one another or share private state. Include the handoff information in the conversation or project documentation.

## Repository layout

```text
game-development-toolkit/
├── README.md
├── game-dev-copilot/
│   ├── SKILL.md
│   ├── README.md
│   ├── references/
│   ├── workflows/
│   ├── templates/
│   └── examples/
└── visual-director/
    ├── SKILL.md
    ├── README.md
    ├── references/
    ├── workflows/
    ├── templates/
    └── examples/
```

## Install in Claude.ai

Install each Skill separately:

1. Open Claude settings and locate the Skills/Capabilities area (labels may vary by product version).
2. Enable Skills if required.
3. Upload the Skill package for `game-dev-copilot`.
4. Repeat for `visual-director`.
5. Start a conversation and ask Claude to use the relevant Skill.
6. Confirm the Skill is available before relying on it for project work.

The repository root is not itself a Skill. Upload/install the two Skill folders separately, or use their individual ZIP packages.

## Install in Claude Code

Copy both Skill folders into the project's `.claude/skills/` directory:

```text
your-game/
└── .claude/
    └── skills/
        ├── game-dev-copilot/
        │   └── SKILL.md
        └── visual-director/
            └── SKILL.md
```

Keep each Skill's `references/`, `workflows/`, `templates/`, and `examples/` directories alongside its `SKILL.md`.

Reload the Claude Code session if the Skills are not detected. User-level installation may also be possible depending on the Claude Code version and supported configuration.

## Important capability note

These Skills provide instructions and workflows; they do not independently grant access to a local repository, game editor, runtime, profiler, Codex, or external service. Claude must use only capabilities actually available in the current environment.

If there is no direct Codex integration, Claude prepares a complete prompt for the user to copy into Codex. It must not claim that a handoff, edit, render, test, or deployment occurred unless it actually did.

## Development and maintenance

- Keep the two Skills independent and update their own folders.
- Preserve the role boundary: engineering vs. visual direction.
- Update documentation when real use reveals a concrete defect or missing workflow.
- Do not add features merely to increase file count.
- Test changes in a real project before claiming engine/tool compatibility.

## Status

Initial combined repository package. The Skills have complete documented workflows and examples, but broad real-world testing across all engines, platforms, and coding-agent configurations remains necessary.
