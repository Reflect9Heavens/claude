---
name: skill-discovery
description: Use when the user asks to find, compare, install, update, or adapt GitHub Skills, Agent Skills, Plugins, MCP servers, agents, or workflow templates. Also use when a task has a real capability gap that may be solved by an existing package.
---

# Skill Discovery and Safe Installation

## Goal

Find the smallest high-quality reusable capability for the user's actual task, verify it, and install only into a compatible target.

## Discovery

1. Search the exact task domain and likely package names.
2. Prefer official sources and projects with clear maintainers.
3. Inspect the repository README and the exact skill or plugin manifest.
4. Check:
   - Archived status and recent commits/releases
   - License and redistribution limits
   - Supported host (ChatGPT, Codex, Claude Code, Copilot, etc.)
   - Required tools, API keys, paid services and system dependencies
   - Scripts, hooks, shell commands, network access and file permissions
   - Documentation, examples, tests and issue activity
5. Compare candidates qualitatively: task fit, compatibility, maintenance, trust, licensing, and setup burden.

## Installation rules

- Prefer one or two targeted skills over a bulk repository install.
- If a matching plugin is already installed, use it rather than copying a second version.
- If the host offers an official installer, use it and verify installation.
- If only a GitHub file can be added, label it as committed to the repository, not installed in the runtime.
- Do not copy code without a compatible license.
- Respect non-commercial licenses. In particular, the user's academic-research-skills repository is CC BY-NC 4.0.
- Never run `curl | bash`, `irm | iex`, package install hooks or arbitrary scripts before inspection.
- Never expose API keys, tokens, private files or account data to a third-party skill.

## Platform notes

- ChatGPT web: standalone local Skill files in GitHub do not auto-load. Project Instructions apply inside the Project. Skills for Chat / Work must be distributed through a compatible plugin bundle and installed in the host.
- ChatGPT desktop / Codex: standalone Agent Skills can be discovered from supported skill directories.
- Codex repository skills: `.agents/skills/<skill-name>/SKILL.md`.
- Claude Code: `.claude/skills/<skill-name>/SKILL.md`.
- Copilot: use its supported agent / instruction / skill format; do not assume Codex paths work unchanged.

## Current official references

- Build Skills: https://learn.chatgpt.com/docs/build-skills
- OpenAI Plugins examples: https://github.com/openai/plugins
- Agent Skills standard: https://agentskills.io
- Anthropic skill examples: https://github.com/anthropics/skills

The old https://github.com/openai/skills repository is deprecated; do not recommend it as the current install source.
