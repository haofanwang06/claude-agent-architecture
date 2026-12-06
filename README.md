# agent-architecture

A Claude skill for running agent projects with a 3-layer architecture:

1. **Directives** (`directives/`): SOPs in Markdown that say what to do
2. **Orchestration**: the agent reads directives, decides, routes and handles errors
3. **Execution** (`execution/`): deterministic Python scripts that do the work

It also includes a self-annealing loop. When something breaks, the agent fixes it, updates the tool, tests it and records the new flow in the directive.

## Install

- **Claude Code:** copy this folder to `~/.claude/skills/agent-architecture/` (personal) or `.claude/skills/agent-architecture/` (per project).
- **Claude app:** zip the folder and upload it as a skill.

The instructions themselves are in [`SKILL.md`](SKILL.md).
