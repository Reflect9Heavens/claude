# Claude Code Entry

Read and follow the root `AGENTS.md` for the task-routing policy.

For every actionable request:
- Load `.claude/skills/workflow-router/SKILL.md` when deciding how to route the task.
- Load `.claude/skills/skill-discovery/SKILL.md` when searching for external skills, tools, plugins, or MCP servers.
- Prefer existing skills in this repository and the user's linked repositories before adding dependencies.
- Do not install or run third-party code without inspecting its license, scripts, permissions, and compatibility.
- Use Chinese by default, preserve official English product and skill names.
