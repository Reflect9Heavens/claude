# AI Workflow Assistant

一个跨平台的 AI 工具与工作流调度器。目标不是微调模型，而是让 ChatGPT、Codex、Claude Code 等 Agent 在每次收到可执行需求时，先识别任务，再选择合适的工具、Skills、Plugins、MCP 和工作流，随后实际执行并验收。

## 核心能力

1. **任务识别**：判断目标、交付物、时效性、数据来源、权限和风险。
2. **工具路由**：优先盘点当前已连接工具，再决定是否需要搜索新工具。
3. **Skill 发现**：检索 GitHub、官方目录和已有技能库，核对兼容性、维护情况、许可证和安全性。
4. **工作流设计**：选择最小可用工具组合，安排步骤、依赖和人工确认点。
5. **执行验收**：调用工具完成任务，核对结果，不把建议说成已安装或已完成。
6. **流程沉淀**：只有当某个工作流反复有效时，才把它封装成 Skill。

## 目录

- `AGENTS.md`：Codex 等 Agent 的常驻项目规则。
- `CLAUDE.md`：Claude Code 入口规则。
- `CHATGPT_PROJECT_INSTRUCTIONS.md`：ChatGPT Project 的常驻指令，适用于本项目内的聊天。
- `.agents/skills/`：Codex / 支持 Agent Skills 的环境可发现的技能。
- `.claude/skills/`：Claude Code 技能副本。
- `plugins/ai-workflow-assistant/`：可进一步发布/安装的 skills-only 插件包。
- `registry/tool-catalog.md`：已核验的工具与技能来源目录。
- `registry/workflow-recipes.md`：常见任务的工作流配方。
- `INSTALL.md`：各环境安装方法与边界。

## ChatGPT 网页版怎么使用

**重要：把 GitHub 仓库建好，不等于 ChatGPT 网页版已经自动加载了仓库里的 Skills。**

建议创建一个 ChatGPT Project，名称为 **AI Workflow Assistant**：

1. 打开 ChatGPT 左侧 Projects，创建项目。
2. 打开 Project settings，把 `CHATGPT_PROJECT_INSTRUCTIONS.md` 的内容粘贴到 Instructions。
3. 上传 `registry/tool-catalog.md` 和 `registry/workflow-recipes.md` 作为项目资料。
4. 将以后希望自动路由的任务放进这个 Project。

ChatGPT Project 的指令和文件会作用于该项目里的聊天。若要在 ChatGPT 网页版普通 Chat 中调用独立 Skills，需要通过支持 Chat 的插件包分发；本仓库已提供插件包骨架，仍需通过 Plugin Creator / 插件目录完成安装。独立本地 Skill 文件不会因为存在于 GitHub 就自动进入 ChatGPT 网页版。

## Codex / Claude Code

- Codex：在仓库内启动 Codex，读取根目录 `AGENTS.md`，并从 `.agents/skills/` 发现技能。
- Claude Code：读取根目录 `CLAUDE.md`，并从 `.claude/skills/` 发现技能。
- 其他 Agent：按其支持的 Agent Skills 标准配置对应目录。

## 原则

- 不做模型权重训练；用项目指令、Skills、Plugins、MCP 和可验证工作流实现能力扩展。
- 不盲目安装整个 Awesome 列表；只选任务确实需要的最小组合。
- 不运行未经检查的第三方脚本，不暴露密钥，不默认授予高权限。
- 每次执行前重新核对工具连接状态，目录只是候选来源，不是当前可用状态的保证。
- 区分「已找到」「已建议安装」「已安装」「已连接」「已成功执行」。
