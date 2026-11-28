# Game Dev Copilot — Final Release

A cross-engine Claude Skill for the full game-development lifecycle. It is designed to work independently or alongside a separate Visual Director Skill.

## Scope
- Game design and gameplay systems
- Project discovery and architecture
- Implementation and code quality
- Debugging and root-cause analysis
- Save/load and data safety
- Multiplayer/networking/security
- Asset pipeline and technical integration
- Performance profiling and optimization
- Testing and QA
- Build, packaging, release, and maintenance
- Project documentation and continuity
- Visual Director handoff

## Package contents
- `SKILL.md`: main operating rules and lifecycle workflow.
- `references/`: change control, game design, architecture, data safety, networking/security, validation, repository safety, project memory, engine adaptation.
- `workflows/`: onboarding, feature development, debugging, performance, build/release, Visual Director handoff.
- `templates/`: project profile, change brief, ADR, bug report, test plan, release checklist.
- `examples/`: feature change, root-cause debugging, visual handoff.

## Install in Claude.ai
1. Open Claude settings and locate Skills/Capabilities (the exact label may vary).
2. Enable Skills if required.
3. Upload this ZIP as a Skill.
4. Start or reopen a conversation and ask Claude to use `game-dev-copilot`.
5. Confirm it can read the Skill before relying on it for project work.

## Install in Claude Code
1. Extract the ZIP.
2. Put the `game-dev-copilot` folder in the project's `.claude/skills/` directory, or the supported user-level skills directory for cross-project use.
3. Ensure `SKILL.md` is at the Skill folder root.
4. Reload/restart the Claude Code session if it is not detected.

Example:
```text
your-game/
└── .claude/
    └── skills/
        └── game-dev-copilot/
            ├── SKILL.md
            ├── references/
            ├── workflows/
            ├── templates/
            └── examples/
```

## Working with Visual Director
If `visual-director` is also installed, Game Dev Copilot owns gameplay/system requirements and technical integration; Visual Director owns art direction, reference management, visual regeneration prompts, and visual QA. Use `workflows/visual-director-handoff.md` for the explicit handoff contract.

The Skills do not automatically invoke one another or share private state. Include the handoff payload in the conversation or project documentation.

## Capability honesty
This Skill does not itself grant repository, editor, terminal, runtime, profiling, or Codex access. It adapts to the tools actually available. In chat-only environments, it can analyze supplied files and prepare implementation plans but must not claim to have modified or tested a local project.

## Versioning
This is the Game Dev Copilot Final Release package. Improve it when real use reveals a concrete gap or defect; do not add features merely to increase file count.
