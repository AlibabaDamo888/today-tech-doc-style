# today-tech-doc-style

```yaml
skill: tech-doc-style
repo: https://github.com/AlibabaDamo888/today-tech-doc-style
for: Today (todayai.cn) local skill
category: writing
what: "中文技术文档与产品文案规范（Fenng）：写/改/审中文技术文档、API 说明、操作手册、界面文案；去 AI 味、保留作者口吻与机器可读标识；附结构检查与排版体检脚本。"
use_when:
  - "写或改中文技术文档、API 文档、README、更新日志"
  - "审中文产品文案、界面文案，查模板化表达与 AI 腔"
not_for:
  - "英文写作（用 humanizer）"
  - "社媒短帖标题（用 jrtt-title）"
  - "营销落地页文案（用 marketing-copy）"
triggers:
  - "帮我按 Fenng 的规范改这段技术文档"
  - "审一下这份 API 文档的中文"
  - "这段产品文案去一下 AI 味"
skill_path: ~/.today/skills/user/tech-doc-style/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-tech-doc-style.git ~/.today/skills/user/tech-doc-style
commands:
  - "python3 ~/.today/skills/user/tech-doc-style/scripts/markdown_structure.py docs"
  - "python3 ~/.today/skills/user/tech-doc-style/scripts/lint_copy_rules.py --strict FILE.md"
  - "python3 ~/.today/skills/user/tech-doc-style/scripts/typography.py FILE.md"
input: "中文技术文档 / 产品文案（Markdown 或纯文本）"
output: "改写后的文字 + 规则命中清单（脚本可出结构/排版体检）"
runtime: "python3 标准库；纯本地不联网"
upstream: https://github.com/Fenng/Tech-Doc-Style-Chinese
upstream_stars: "1,920"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Fenng/Tech-Doc-Style-Chinese](https://github.com/Fenng/Tech-Doc-Style-Chinese)（2026-12-28：1,920 ★ · MIT）。

官方 SKILL 原文放 `references/upstream-skill.md`，规则参考 5 份在 `references/`：术语与排版、自然中文、受控技术中文、API 状态文案、项目覆盖示例。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-tech-doc-style.git ~/.today/skills/user/tech-doc-style
```

## 脚本（纯标准库，本地运行）

```bash
S=~/.today/skills/user/tech-doc-style
python3 $S/scripts/lint_copy_rules.py --strict --typography README.md   # 规则体检（可 --fix）
python3 $S/scripts/markdown_structure.py docs/                          # 目录结构检查
python3 $S/scripts/typography.py README.md                              # 中文排版体检
python3 $S/scripts/unwrap_md_paragraphs.py --check README.md            # 检查硬换行
```

## 实测（2026-12-28，Today Linux 沙箱）

- 4 个脚本 `--help` 均正常退出；对样例 Markdown 跑 `lint_copy_rules.py --strict`、`typography.py` 输出规则清单。

## 目录

```
├── SKILL.md
├── references/upstream-skill.md + 5 份规则参考
├── scripts/  lint_copy_rules.py / markdown_structure.py / typography.py / unwrap_md_paragraphs.py
├── NOTICE.md
└── LICENSE
```

## 安全自检（skillspector v2.14.0 静态扫描 + 人工读源码）

- skillspector `--no-llm` 扫描：风险分 23（MEDIUM），命中 3 条（MEDIUM 3）。**分数只是提示**。
- 人工结论：HIGH 全部是 `__pycache__/*.pyc` 命中「Supply Chain」（本地运行脚本生成的缓存，已删除并写进 .gitignore）。人工读 4 个脚本：纯本地文本检查，无网络、无 subprocess。
- 判定：可安装。文档中只写相对路径与公开链接，不含任何个人账号信息。

## 致谢

- 上游：[Fenng/Tech-Doc-Style-Chinese](https://github.com/Fenng/Tech-Doc-Style-Chinese)

## 许可证

MIT，见 `LICENSE`。
