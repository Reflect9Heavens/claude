---
name: skill-builder
description: Use when a user wants to turn a repeatable task into a reusable Agent Skill, create or revise SKILL.md, improve skill triggering, or test a skill's quality.
---

# Skill Builder

## Goal

Convert a demonstrated, repeatable workflow into a small, testable Skill. Do not turn every one-off request into a Skill.

## Capture the workflow

Extract from conversation or examples:
- What task the Skill performs
- Exact trigger situations and explicit non-trigger situations
- Required inputs and optional inputs
- Output format and acceptance criteria
- Tools / connectors / dependencies
- User corrections and failure cases
- Safety and approval boundaries

Ask only for missing information that materially changes the workflow.

## Write the package

Use:
```text
skill-name/
├── SKILL.md
├── references/   # optional detailed guidance
├── scripts/      # optional deterministic helpers
└── assets/       # optional templates and static files
```

The SKILL.md must include YAML frontmatter with:
- `name`: lowercase unique identifier
- `description`: specific trigger scope and exclusions

Keep the main instructions focused. Move large references to references/ and link them from SKILL.md. Scripts are for deterministic operations, not for hiding important reasoning or bypassing approvals.

## Test and improve

1. Create 3-5 realistic prompts, including a near-miss prompt that should not trigger.
2. Define expected outputs and safety constraints.
3. Run the Skill in its target host when available.
4. Check triggering, task correctness, consistency, citations, and unnecessary tool calls.
5. Revise the description first if it triggers too often or too rarely.
6. Revise workflow instructions if execution is weak.
7. Keep a short changelog of tested changes.

## Quality bar

A good Skill has one job, clear triggers, explicit boundaries, a usable output contract, graceful handling of missing inputs, and verifiable completion criteria.
