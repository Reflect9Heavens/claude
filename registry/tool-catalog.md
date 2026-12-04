# Tool & Skill Catalog

Last manually verified: 2026-12-04. This catalog is a discovery shortlist, not a guarantee that every tool is currently installed or available. Re-check live status before each use.

## 1. Existing user-owned repositories

| Repository | Best use | Notes |
|---|---|---|
| [Reflect9Heavens/claude-scholar](https://github.com/Reflect9Heavens/claude-scholar) | Academic research + software development agent workflows | Existing repo describes ~47 skills, 15 agents, 50+ commands, hooks, MCP, Obsidian and Zotero workflows. Supports Claude Code, Codex CLI and OpenCode through branches. Prefer reusing this rather than copying its skills. |
| [Reflect9Heavens/academic-research-skills](https://github.com/Reflect9Heavens/academic-research-skills) | Deep research, academic writing, paper review, research-to-paper pipeline | Contains deep-research, academic-paper, academic-paper-reviewer and academic-pipeline skill sets. License is CC BY-NC 4.0; do not use commercially without separate permission. |
| [Reflect9Heavens/AutoResearchClaw](https://github.com/Reflect9Heavens/AutoResearchClaw) | Autonomous research application | A runnable app, not merely a skill. Inspect config, dependencies, permissions and API requirements before running. |
| [Reflect9Heavens/awesome-ai-tools](https://github.com/Reflect9Heavens/awesome-ai-tools) | Broad AI product discovery | Curated list; last repository update observed 2025-12-18. Treat individual entries as stale until re-verified. |
| [Reflect9Heavens/signal-thesis-ops-complete](https://github.com/Reflect9Heavens/signal-thesis-ops-complete) | Thesis / research operations | Inspect README and scripts before routing a task to it. |
| [Reflect9Heavens/zotero-ai-notes](https://github.com/Reflect9Heavens/zotero-ai-notes) | Zotero-related research notes | Inspect current README and integration requirements before use. |

## 2. Official and maintained external sources

| Repository | Best use | Compatibility / caution |
|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | Reference implementations for Agent Skills, including document skills | Official Anthropic examples. Some skills are Claude-specific; inspect each skill's license and dependencies. |
| [openai/plugins](https://github.com/openai/plugins) | Current OpenAI/Codex plugin package examples | Plugin bundles can include skills, apps, MCP configuration, agents and assets. Good reference for distribution format. |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Broad curated Agent Skills discovery | Lists 1,497+ skills and multiple agent hosts. Curated catalog, not an instruction to install everything; verify each source and license. |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | Copilot agents, instructions, skills, hooks and workflows | Copilot-oriented; reuse concepts and only install components compatible with the target host. |
| [wshobson/agents](https://github.com/wshobson/agents) | Multi-harness agents, skills and commands | Repository describes support for Codex, Claude Code, Cursor, OpenCode and Copilot; inspect capability matrix before installing. |
| [github/spec-kit](https://github.com/github/spec-kit) | Spec-driven software development | Use for software features, bug fixing and idea assessment; not for ordinary writing or research. MIT. |
| [obra/superpowers](https://github.com/obra/superpowers) | Coding agent methodology: design, planning, TDD, debugging and review | Supports several coding-agent hosts; use only for software work. MIT. |
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | Visual automation and multi-step workflows | Self-host or cloud; fair-code license, not MIT. Review hosting and license requirements. |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | Prompt / agent evaluation and red teaming | Developer-oriented; MIT. Use when building or comparing repeatable AI workflows. |
| [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) | Structured AI learning | 21-lesson course with Simplified Chinese translation. |
| [danielmiessler/Fabric](https://github.com/danielmiessler/Fabric) | Reusable prompt patterns | Useful for prompt libraries and task-specific patterns; MIT. |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | Convert office files and other formats to Markdown | Useful as a document-ingestion utility; not an agent router. |

## 3. Important deprecation

- [openai/skills](https://github.com/openai/skills) is explicitly marked deprecated in its README. Do not use it as the current install source.
- Use [openai/plugins](https://github.com/openai/plugins) and the current [Build Skills documentation](https://learn.chatgpt.com/docs/build-skills) instead.

## 4. Current ChatGPT plugin discovery state

The following plugins were surfaced for this setup on 2026-12-04. They were suggested, not confirmed installed:

- **Plugin Creator** — create and improve plugins from workflows.
- **Superpowers** — coding methodology: planning, TDD, debugging and collaboration.
- **OpenAI Developers** — official OpenAI developer and agent-building guidance.

The user must complete the platform's install/connect action. Re-check status before claiming they are available. The GitHub connector was already connected during initial setup.

## 5. Runtime rule

For each request, check the actual tools and connections available in the current conversation. A source in this catalog is only a candidate. Prefer already-connected native tools; search for new ones only when a capability gap exists.
