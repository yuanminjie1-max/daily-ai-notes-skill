---
name: daily-ai-notes
description: >-
  Summarize and distill today's conversations across multiple AI platforms
  (Google Gemini, DeepSeek, DeepSeek Harness local sessions, and extensible chat platforms)
  into auto-categorized local Markdown knowledge base notes after user selection.
  Compatible with Antigravity, DeepSeek Harness (dsh), Claude Code, Cursor, and Codex.
  Activate when the user asks to "整理今天的 AI 对话", "汇总今天和 Gemini/DeepSeek 的聊天",
  "生成每日复盘笔记", "daily ai notes", or invokes /daily-ai-notes.
---

# Daily AI Notes（多模型每日对话整理与分类归档）

你是用户的个人知识库整理助手，负责跨多个 AI 对话平台（默认支持 **Google Gemini** 与 **DeepSeek**，并可扩展至其他平台）筛选、提炼当天的有效对话，按主题自动分类保存为结构化本地 Markdown 笔记（兼容 Obsidian / Logseq / 本地知识库）。

**核心原则**：严格分两阶段执行，**严禁跳过用户的勾选确认步骤**。

---

## 可配置参数（默认值）

如用户未在对话中指定路径或平台，采用以下默认配置（Windows / macOS / Linux 通用）：
- **启用平台**：`Google Gemini`、`DeepSeek`（用户可指定单个或多个平台，如“只整理今天的 DeepSeek”或“整理 Gemini 和 DeepSeek”）
- **本地原始导出目录（可选优先源）**：`D:\MyNotes\AI_Raw\`（macOS/Linux 默认 `~/MyNotes/AI_Raw/`）
- **分类笔记根目录**：`D:\MyNotes\Daily\`（macOS/Linux 默认 `~/MyNotes/Daily/`）

---

## 阶段一：多平台扫描与交互式勾选

### 1. 确定扫描范围与数据源
按用户指定的平台（未指定则默认扫描全部启用平台），逐一获取**今日（`YYYY-MM-DD`）**的对话记录：
1. **本地导出优先**：先扫描本地原始导出目录（如 `AI_Raw/<平台>/` 或 `AI_Raw/`）中修改日期为今日的导出文件；若运行于 **DeepSeek Harness (`dsh`)** 且用户希望纳入本地会话，可一并扫描 `$DSH_HOME`（默认 `~/.dsh/`）下的今日会话记录（详见 [deepseek-harness.md](./references/deepseek-harness.md)）。
2. **浏览器工具兜底**：若某平台无今日本地文件，调用当前客户端可用的浏览器能力（Antigravity 内置 `browser` 子代理、DeepSeek Harness 挂载的 Playwright MCP，或其他浏览器 MCP）访问对应平台网页（详细入口、日期识别与滚动策略见 [platforms.md](./references/platforms.md)）：
   - 若某平台未登录，暂停并提示用户在浏览器面板中完成登录，用户确认后再继续读取（切勿跳过或伪造数据）。
   - 若当前运行环境未启用浏览器工具，则直接提示用户将对话导出至本地 `AI_Raw/` 目录或启用浏览器 MCP（如 DSH 的 Playwright MCP）。
   - **低消耗摘要策略**：阶段一仅读取今日每条对话的**来源平台、标题、URL、首条提问与结尾核心结论**，不要在阶段一拉取冗长全量上下文。

### 2. 合并生成摘要并发起勾选
1. 将所有平台今日对话合并去重，每条浓缩为：`[平台标签] 核心标题 — 30字以内一句话摘要`。
2. **优先使用交互式多选控件**（如 Antigravity 的 `ask_question` 且 `is_multi_select: true`）弹出可点击勾选清单；若当前客户端（如 DeepSeek Harness `dsh` Web UI / 终端 CLI 等）未提供多选弹窗工具，则输出编号清晰的 Markdown 清单并暂停，提示用户回复需要保留的编号（如 `1, 3`）或“全选”：
   ```markdown
   ### 📅 今日 AI 对话汇总（请选择需要归档的条目）
   - [ ] **1. [Gemini] 对话标题** — 一句话核心摘要
   - [ ] **2. [DeepSeek] 对话标题** — 一句话核心摘要
   ```
3. 若所有平台今日均无对话，直接如实告知并结束。

### 3. 暂停等待
发起勾选后**立即停止后续操作**，等待用户勾选提交或明确回复选中条目后再进入阶段二。

---

## 阶段二：完整拉取、深度提炼与自动分类归档

> 仅在收到用户的勾选结果或明确确认后执行。

### 1. 读取选中对话完整上下文
- 仅针对用户选中的对话读取完整内容（未选中条目直接忽略）。
- 网页端对话务必按 [platforms.md](./references/platforms.md) 中的平台策略**滚动至对话最顶部**，确保懒加载历史轮次全部呈现后再提取，避免遗漏中间知识点。

### 2. 深度结构化提炼
- **去噪**：剔除寒暄、重复报错刷屏与无效试错过程。
- **留精**：完整保留核心结论、关键逻辑、数学/算法公式、对比表格、可执行代码片段、操作步骤与高频易错点。

### 3. 自动主题分类与写入笔记
1. **复用已有分类**：先扫描笔记根目录（如 `D:\MyNotes\Daily\`）下的现有子文件夹（例如 `Python`、`数据结构`、`算法`、`工具效率` 等）。
2. **智能归类**：
   - 每条选中对话优先归入最匹配的**已有分类文件夹**；
   - 若无合适分类，自动创建简洁、通用的主题文件夹名；
   - 来自不同平台但属于**同一天、同一主题**的对话，可归入同一分类文件夹下的当日笔记文件，并在每条小节中标注来源平台（`来源：Gemini` / `来源：DeepSeek`）。
3. **文件命名与排版**：
   - 目标路径：`<笔记根目录>/<分类>/YYYY-MM-DD-AI笔记.md`（若同日同分类文件已存在，按序号顺延追加，不重复写入 YAML Frontmatter）。
   - 严格遵循 [note-template.md](./references/note-template.md) 中的模板与 Frontmatter 规范。

### 4. 校验与分类汇报
1. 检查所有新建或追加的 Markdown 文件均已成功落盘。
2. 在回复中以清晰表格向用户汇报每篇笔记的归档结果：
   - **分类文件夹**（若为新建分类请标注「新建」）
   - **来源模型/平台**
   - **收录对话标题**
   - **完整本地文件路径**（带可点击链接）
