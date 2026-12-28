---
name: tech-doc-style
description: "中文技术文档与产品文案规范（Fenng）：写、改、校对中文技术文档、API 说明、操作手册、界面文案，去 AI 味并保留事实与机器可读内容；带结构检查、排版体检与文案 lint 三个纯本地脚本。用户说「改改这份中文技术文档 / 审一下 API 文档 / 产品文案去 AI 味」时用。不用于：英文改写（humanizer）、社媒标题（jrtt-title）、营销文案（marketing-copy）。"
metadata:
  version: "today.1"
  today:
    category: writing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Edit, Bash"
---

# tech-doc-style（中文技术文档与产品文案规范 · Today 改造版）

改自 Fenng/Tech-Doc-Style-Chinese（MIT，1,920★，2026-12-28）。完整规则读 `references/upstream-skill.md`，细节参考按需读 `references/` 下 5 份文件。

## 何时用 / 何时不用

- **用**：中文技术文档、README、API 说明、操作手册、故障排查、界面文案的撰写/改写/校对/审阅。
- **用**：给中文技术内容去 AI 味、减模板化表达，同时保留作者口吻。
- **不用**：英文改写（`humanizer`）；社媒标题（`jrtt-title`）；营销落地页（`marketing-copy`）。

## 规则优先级（冲突时自上而下）

1. 保留事实、逻辑、限制、安全与法律含义；
2. 服从用户明确要求与项目既有约定；
3. 技术术语与机器可读内容（代码、JSON 键、URL、命令、配置项）一字不改；
4. 再改结构、语义、语气、可扫读性；
5. 最后动标点、留白、大小写。

## 流程

1. 先跑脚本拿体检结果（可选）：
   - `python3 scripts/lint_copy_rules.py --strict --typography FILE.md`
   - `python3 scripts/markdown_structure.py <目录或文件>`
2. 读 `references/upstream-skill.md`，按规则改写；涉及某类文档再读对应参考（术语排版 / 自然中文 / 受控技术中文 / API 状态文案）。
3. 交付时列出：改了哪些段、命中哪条规则、哪些字面量按规则没动。

## 明确不做

- 不改代码字面量、JSON 键名、URL、API 路径、字段名、命令、配置项。
- 不无依据地改事实；拿不准的事实保留原文并标「待核实」。
