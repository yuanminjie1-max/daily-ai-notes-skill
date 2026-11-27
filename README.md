# Daily AI Notes Skill（多模型每日对话整理与自动分类技能）

一个遵循通用 **Agent Skills (`SKILL.md`)** 规范的个人知识库整理技能。每天自动汇总你在 **Google Gemini**、**DeepSeek**（及可扩展的其他主流 AI 平台）上的今日对话，经由你**勾选确认**后，深度去噪提炼并按主题**自动分类**保存为本地 Markdown 笔记（完美兼容 Obsidian / Logseq / 本地知识库）。

## 核心特性

- **多模型平台支持**：开箱即用深度适配 **Google Gemini** 与 **DeepSeek**，并在 [`references/platforms.md`](./skills/daily-ai-notes/references/platforms.md) 中内置 ChatGPT、Claude、Kimi、通义千问、豆包等平台扩展指引。
- **严格两阶段确认**：
  - **阶段一**：优先读取本地导出目录，无文件时自动调用浏览器扫描各平台今日对话（仅读首尾摘要，极省 Token），弹出**可点击多选框**供你勾选。
  - **阶段二**：仅拉取你勾选条目的完整上下文，深度提炼核心结论、公式、表格、代码片段与易错点。
- **自动主题分类归档**：自动扫描笔记根目录已有文件夹，优先复用已有分类（如 `Python`、`数据结构`），新主题自动创建简洁目录，并在完成后逐条汇报归入的**分类文件夹**与**完整路径**。
- **跨客户端兼容**：标准 `SKILL.md`（kebab-case 单层目录 + 渐进式披露），原生适配 **DeepSeek Harness (`dsh`)**、**Antigravity**、**Claude Code**、**Cursor**、**Codex**、**Gemini CLI** 等支持 Agent Skills 的客户端。

## 目录结构

```text
daily-ai-notes-skill/
├── README.md
├── LICENSE
└── skills/
    └── daily-ai-notes/
        ├── SKILL.md                        # 主技能指令（渐进式披露入口）
        ├── references/
        │   ├── platforms.md                # 多模型平台入口、今日定位与滚动拉取策略
        │   ├── deepseek-harness.md         # DeepSeek Harness (dsh) 专属适配与 MCP 指南
        │   └── note-template.md            # 自动分类规则、Markdown 模板与汇报格式
        └── examples/
            └── sample-daily-note.md        # 实际生成的分类笔记示例
```

## 快速安装

先克隆仓库到本地：

```bash
git clone https://github.com/yuanminjie1-max/daily-ai-notes-skill.git
```

然后按你使用的 Agent 客户端，将 `skills/daily-ai-notes` 文件夹复制到对应的全局技能目录即可：

### 1. DeepSeek Harness (`dsh`)

DeepSeek Harness 仅扫描 `skills/` 下的第一级直接子目录（kebab-case），支持全局 `~/.agents/skills/`、`$DSH_HOME/skills/`（默认 `~/.dsh/skills/`）或项目内 `.dsh/skills/`：

- **Windows (PowerShell，全局推荐)**：
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
  Copy-Item -Recurse -Force ".\daily-ai-notes-skill\skills\daily-ai-notes" "$HOME\.agents\skills\"
  ```
- **macOS / Linux（全局推荐）**：
  ```bash
  mkdir -p ~/.agents/skills
  cp -r ./daily-ai-notes-skill/skills/daily-ai-notes ~/.agents/skills/
  ```
- **生效与调用**：复制后请**重启 `dsh` 或新开 Session**，在命令面板输入 `/daily-ai-notes` 或直接对话触发。
- **网页/本地适配**：在 DSH 中挂载 Playwright MCP（如 `@deepseek-ai/dsh-experimental-browser-use-playwright-mcp`，推荐 `attach` 模式复用已登录浏览器）即可读取网页历史；也可直接汇总 `$DSH_HOME` 下的今日 DSH 本地会话。详见 [`references/deepseek-harness.md`](./skills/daily-ai-notes/references/deepseek-harness.md)。

### 2. Antigravity

- **Windows (PowerShell)**：
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null
  Copy-Item -Recurse -Force ".\daily-ai-notes-skill\skills\daily-ai-notes" "$HOME\.gemini\config\skills\"
  ```
- **macOS / Linux**：
  ```bash
  mkdir -p ~/.gemini/config/skills
  cp -r ./daily-ai-notes-skill/skills/daily-ai-notes ~/.gemini/config/skills/
  ```

### 3. Claude Code

- **Windows (PowerShell)**：
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
  Copy-Item -Recurse -Force ".\daily-ai-notes-skill\skills\daily-ai-notes" "$HOME\.claude\skills\"
  ```
- **macOS / Linux**：
  ```bash
  mkdir -p ~/.claude/skills
  cp -r ./daily-ai-notes-skill/skills/daily-ai-notes ~/.claude/skills/
  ```

### 4. Cursor / Codex / Gemini CLI（项目级或全局）

- **Cursor**：复制到 `~/.cursor/skills/daily-ai-notes` 或项目内 `.cursor/skills/daily-ai-notes`。
- **Codex**：复制到 `~/.codex/skills/daily-ai-notes` 或项目内 `.agents/skills/daily-ai-notes`。
- **Gemini CLI**：复制到 `~/.gemini/skills/daily-ai-notes` 或项目内 `.gemini/skills/daily-ai-notes`。

> **提示**：网页自动扫描功能需要当前客户端具备浏览器操作能力（例如 Antigravity 内置 Browser 子代理，或已接入 Chrome DevTools / Playwright MCP）。若客户端无浏览器工具，可将每日对话导出至本地 `AI_Raw/` 目录，本 Skill 会自动优先从本地文件读取。

## 使用方式

安装完成后，在任意新对话中直接发送类似指令即可触发：

- `整理今天的 AI 对话`
- `汇总今天和 Gemini、DeepSeek 的聊天记录`
- `只整理今天的 DeepSeek 对话并分类存成笔记`
- `生成今日复盘笔记，保存到 E:\Obsidian\Daily\`

### 典型交互流程

1. **阶段一**：Agent 扫描今日对话并弹出可点击多选清单（如 `[Gemini] 二叉树的遍历方式详解`、`[DeepSeek] asyncio 并发原理解析`）。
2. **你来勾选**：勾选值得沉淀的知识条目并提交。
3. **阶段二**：Agent 拉取选中对话的完整上下文、提炼结构化笔记、自动归类到对应主题目录，并汇报分类表格：

| 分类文件夹 | 来源平台 | 收录对话 | 保存路径 |
| :--- | :--- | :--- | :--- |
| **`Python`** | DeepSeek | asyncio 任务并发与异常处理 | `D:\MyNotes\Daily\Python\2026-11-27-AI笔记.md` |
| **`数据结构`** | Gemini | 二叉树的遍历方式详解 | `D:\MyNotes\Daily\数据结构\2026-11-27-AI笔记.md` |

完整笔记效果可查看示例文件：[`examples/sample-daily-note.md`](./skills/daily-ai-notes/examples/sample-daily-note.md)。

## 自定义配置

你可以直接编辑 `skills/daily-ai-notes/SKILL.md` 顶部的「可配置参数」，或在触发对话时口头覆盖：

- 修改默认启用平台（如增加 ChatGPT、Claude、Kimi 等）
- 修改本地原始导出目录（默认 Windows `D:\MyNotes\AI_Raw\` / macOS & Linux `~/MyNotes/AI_Raw/`）
- 修改分类笔记根目录（默认 Windows `D:\MyNotes\Daily\` / macOS & Linux `~/MyNotes/Daily/`）

## 许可证

[MIT License](./LICENSE)
