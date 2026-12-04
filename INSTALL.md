# Installation

## A. ChatGPT 网页版（当前推荐）

ChatGPT 网页版的 Project Instructions 只在该 Project 内生效；这比假设 GitHub 文件会自动加载更可靠。

1. 在 ChatGPT 左侧创建 Project：`AI Workflow Assistant`。
2. 打开 Project settings。
3. 将 `CHATGPT_PROJECT_INSTRUCTIONS.md` 全文粘贴到 Instructions。
4. 上传以下项目文件：
   - `registry/tool-catalog.md`
   - `registry/workflow-recipes.md`
5. 将希望自动路由的请求放在这个 Project 中。

若希望在普通 ChatGPT Chat 中也能通过 Skills 使用工作流，需要把 skills-only 插件包发布/安装到支持 Chat 的插件目录。仓库中的 `plugins/ai-workflow-assistant/` 是插件包源文件；仅提交到 GitHub 不会自动安装。可用 Plugin Creator 协助创建/发布，安装仍需平台确认。

## B. Codex

在终端中克隆：

```bash
git clone https://github.com/Reflect9Heavens/claude.git
cd claude
```

Codex 从仓库根目录读取 `AGENTS.md`，并发现 `.agents/skills/` 下的 Skills。若当前运行环境没有自动刷新技能列表，重新启动 Codex。

## C. Claude Code

克隆仓库后，在仓库目录启动 Claude Code。它读取根目录 `CLAUDE.md`，并使用 `.claude/skills/` 下的技能。

## D. 安装边界

- 本仓库不执行模型权重微调。
- GitHub commit 不等于 ChatGPT 安装。
- 插件建议卡片不等于插件已经安装或连接。
- 插件、外部连接器、API Key 和本地 CLI 安装都需要各自的授权或操作。
- 不要对整个 Awesome 技能集合执行一键批量安装。
