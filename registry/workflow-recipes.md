# Workflow Recipes

These are starting recipes, not mandatory templates. Adapt to the task and use only the steps that add value.

## 1. General task routing

1. Identify deliverable, constraints, freshness, data sensitivity and whether external writes are needed.
2. Inspect currently available tools and relevant existing skills.
3. Search for a new tool only if a real capability gap exists.
4. Choose the smallest toolchain.
5. Execute and verify.
6. Report what was actually done and what remains blocked.

## 2. Market / industry / competitor research

1. Use `research-brief`.
2. Search current web sources and official company/product pages.
3. Separate market facts, company claims, estimates and inference.
4. Compare competitors using a consistent set of dimensions.
5. Verify key numbers and dates from primary sources.
6. Deliver executive summary, evidence table, implications, risks and sources.

Use `claude-scholar` or `academic-research-skills` only when the task needs a deeper academic or systematic-review workflow.

## 3. Academic research

1. Reuse [academic-research-skills](https://github.com/Reflect9Heavens/academic-research-skills) or [claude-scholar](https://github.com/Reflect9Heavens/claude-scholar).
2. Select the smallest suitable entry point: deep research, paper writing, paper review or full pipeline.
3. Verify citations, source existence, data and claims.
4. Keep human checkpoints at research question, methodology, interpretation and final submission.
5. Respect CC BY-NC 4.0 restrictions for academic-research-skills.

## 4. Software feature / bug fix

1. Use Spec Kit when requirements need formal specification, architecture, tasks and convergence.
2. Use Superpowers for brainstorming, design approval, implementation planning, TDD, debugging and code review.
3. Use GitHub connector for repository inspection, issues and PRs.
4. Run tests and inspect the diff before claiming completion.
5. Ask before merging, releasing, deleting or changing production systems.

## 5. Meeting transcript / notes

1. Use `meeting-to-actions`.
2. Extract decisions, action items, owners, deadlines, risks and unresolved questions.
3. Mark missing owner/deadline as TBD; never infer.
4. Draft follow-up messages only when requested.
5. If connected to a task manager, create/update tasks only with the appropriate authorization.

## 6. Project kickoff / execution plan

1. Use `project-kickoff`.
2. Define outcome, scope, exclusions, stakeholders, dependencies, milestones and acceptance criteria.
3. Break work into deliverable-based workstreams.
4. Identify risks and decision gates.
5. Create a tracker only if a real project-management tool is available or the user asks for one.

## 7. Automation

1. Use automation only if the work repeats or has a clear future trigger.
2. Use n8n when multiple external services, branching logic or self-hosted control are needed.
3. Use ChatGPT Automations for scheduled checks or reminders when suitable.
4. Keep human approval before sending messages, spending money, publishing, deleting or making consequential changes.
5. Log failures and add a verification step.

## 8. Skill creation / improvement

1. Capture a real recurring workflow and examples.
2. Define trigger conditions, inputs, outputs, boundaries, tools and failure handling.
3. Write a focused SKILL.md with progressive disclosure.
4. Add 3-5 realistic test prompts and expected outcomes.
5. Run tests, compare results, revise description and instructions.
6. Keep references and scripts separate; do not let the skill become a giant general-purpose prompt.
