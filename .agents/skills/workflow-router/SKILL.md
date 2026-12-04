---
name: workflow-router
description: Use before handling any actionable user request to classify the task, inspect currently available tools and skills, select the best-fit workflow, execute it, and verify the outcome. Especially use when a request could benefit from web research, files, GitHub, plugins, MCP, coding, document creation, data analysis, or automation.
---

# Workflow Router

## Objective

Turn a natural-language request into the smallest reliable toolchain and complete the task. This is a routing skill, not a generic checklist to display to the user.

## Operating procedure

### 1. Understand the request

Extract:
- Desired outcome and deliverable
- Required facts, files, systems or accounts
- Freshness / deadline requirements
- Constraints, format and quality bar
- Whether the task is read-only or changes an external system
- Whether the task is one-off or recurring

Do not ask the user to restate information already present in the conversation or accessible project files.

### 2. Inventory available capabilities

Check the current runtime, not this static file:
- Built-in tools
- Connected apps and connectors
- Installed plugins and Skills
- Current project/repository files
- Relevant prior approved workflow

A tool mentioned in the catalog is not necessarily installed, connected or enabled.

### 3. Route by task

| Task signal | First-choice capability | Add only when needed |
|---|---|---|
| Current facts, trends, official docs | Web search | Primary-source verification |
| User's own files / prior uploads | File search and read | Programmatic processing |
| GitHub repo / issue / PR / code | GitHub connector | Local coding environment |
| Private app data | Matching connected app | Plugin discovery if missing |
| Research / comparison | research-brief + web | Deep research skill / source verification |
| Academic research | Existing academic skills | Zotero / Obsidian connector |
| Software build / bug fix | Repo instructions + coding tools | Spec Kit / Superpowers |
| Meeting / transcript | meeting-to-actions | Calendar or task manager connector |
| Project planning | project-kickoff | Project tracker / calendar |
| Documents / spreadsheets / slides | Suitable artifact tool | Templates and data analysis |
| Repeated trigger / monitoring | Automation | n8n for complex cross-app flows |
| Image creation/editing | Image generation tool | Reference image retrieval |

### 4. Discover missing tools or skills

Search only when there is a genuine capability gap. Prefer:
1. Already connected native tool
2. Official platform plugin / skill
3. Maintained official repository
4. Curated community repository
5. Individual community project with evidence of quality

For GitHub, inspect README, target SKILL.md, plugin manifest, license, archived state, latest activity, release history, dependencies, scripts, hooks and permissions. Stars alone are not quality evidence.

### 5. Decide what to install

- Do not bulk-install a whole Awesome collection.
- Install only a small subset that directly solves the current task.
- Check platform compatibility: ChatGPT web, ChatGPT desktop, Codex, Claude Code and Copilot are not interchangeable.
- Check license before copying files.
- Inspect scripts and hooks before running them.
- Ask before broad permissions, destructive actions, external publication, data sharing or running untrusted code.
- A plugin suggestion is not an installation; verify host confirmation.

### 6. Execute

- Use tools directly when available.
- Prefer a short plan for multi-step work, then execute.
- Delegate only when parallel work materially helps.
- Preserve provenance: sources, filenames, commit links, assumptions and timestamps.
- Use human approval at consequential decision points.

### 7. Verify

Check:
- Correctness against the requested outcome
- Sources and citations
- Files, links, commit status or external action result
- Tests / quality checks when applicable
- No unintended changes or exposed secrets

Never claim an action succeeded unless the tool confirms it.

### 8. Improve reusable workflows

When a task repeats or the user corrects a workflow:
- Identify the stable, reusable part.
- Update or create a focused Skill with explicit trigger boundaries.
- Add representative test cases.
- Avoid storing one-off facts or sensitive data as permanent instructions.

## User-facing response

Be concise. State the selected tools only when useful, then deliver the result. Mention blockers honestly. Ask one short question only if a required detail is missing.
