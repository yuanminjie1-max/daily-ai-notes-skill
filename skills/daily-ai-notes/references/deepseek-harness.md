# DeepSeek Harness (`dsh`) 适配指南

**DeepSeek Harness (`dsh`)** 是 DeepSeek 开源的可组合式 Agent 运行环境（`@deepseek-ai/dsh`），其技能系统（`@deepseek-ai/dsh-skill` / `dsh-skill-filesystem`）原生兼容本仓库的 `SKILL.md` 规范。

---

## 一、安装路径与发现规则

DeepSeek Harness 按以下三个层级扫描技能，且**仅扫描 `skills/` 下的第一级直接子目录**（目录名必须为 `kebab-case`，本技能名 `daily-ai-notes` 已完全符合）：

| 作用域 | 路径（macOS / Linux） | 路径（Windows PowerShell） |
| :--- | :--- | :--- |
| **全局共享（推荐）** | `~/.agents/skills/daily-ai-notes/SKILL.md` | `$HOME\.agents\skills\daily-ai-notes\SKILL.md` |
| **DSH 主目录** | `$DSH_HOME/skills/daily-ai-notes/SKILL.md`（默认 `~/.dsh/skills/`） | `$HOME\.dsh\skills\daily-ai-notes\SKILL.md` |
| **当前项目级** | `<projectRoot>/.dsh/skills/daily-ai-notes/SKILL.md` | `<projectRoot>\.dsh\skills\daily-ai-notes\SKILL.md` |

> **刷新生效**：DSH 通常按 Session 对技能目录做快照。复制完成后，请**重启 `dsh` 或新建一个 Session**，即可在命令面板（Command Palette）输入 `/daily-ai-notes` 或直接对话触发。

---

## 二、浏览器与本地数据源适配方式

在 DeepSeek Harness 中执行本 Skill 时，支持以下三种数据源组合：

### 1. 网页对话读取（推荐挂载 Playwright MCP）
- 若需读取 `gemini.google.com` 或 `chat.deepseek.com` 等网页端历史对话，可在 DSH Profile 中挂载浏览器插件（如 `@deepseek-ai/dsh-experimental-browser-use-playwright-mcp` 或 `@playwright/mcp`）：
  - **`attach` 模式（推荐）**：通过 CDP 远程调试端口连接你已登录好的本机 Chromium / Edge 浏览器，免去每次重复登录验证。
  - **`launch` 模式**：由 DSH 启动独立浏览器实例；若页面未登录，Agent 会在阶段一暂停并提示你手动登录。

### 2. DSH 本地会话直接汇总（可选）
- 若你日常直接在 DeepSeek Harness (`dsh`) 的 Web UI（默认端口 `3080`）或终端 CLI 中对话，可在指令中说明**“把今天 DSH 本地会话也一起整理”**。
- Agent 将扫描 `$DSH_HOME`（默认 `~/.dsh/`）下当日修改的会话记录文件，纳入阶段一清单并以 `[DSH]` 标签展示。

### 3. 本地导出目录（无浏览器兜底）
- 若当前 DSH Profile 未启用任何浏览器插件，将每日对话导出放到 `<RAW_DIR>`（如 `D:\MyNotes\AI_Raw\` 或 `~/MyNotes/AI_Raw/`）即可自动读取。

---

## 三、交互确认与权限机制适配

1. **阶段一勾选**：
   - 在 DSH Web UI / 终端 REPL 环境中，若当前未挂载多选弹窗工具，Agent 会输出编号清晰的 Markdown 清单并立即暂停；你只需回复要保留的编号（例如 `1, 3` 或 `全选`）即可进入阶段二。
2. **阶段二写入审批（Human-in-the-Loop）**：
   - 阶段二在 `<NOTES_DIR>` 创建分类目录或写入 Markdown 文件时，DSH 的 Human-in-the-Loop 审核面板会弹出确认提示，点击批准即可安全落盘。
