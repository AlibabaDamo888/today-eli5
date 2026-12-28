# today-eli5

```yaml
skill: eli5
repo: https://github.com/AlibabaDamo888/today-eli5
for: Today (todayai.cn) local skill
category: learning
what: "把任何主题、代码、概念或报错按指定对象的水平讲明白：5 岁孩子、高中生、家长、面试官、高管都能听懂，并给类比、例子与下一步提问。"
use_when:
  - "要「讲给某个人听」：孩子、外行、同事、领导"
  - "要把复杂概念/代码/报错讲得通俗易懂"
not_for:
  - "要严谨学术定义或完整推导（直接讲并注出处）"
  - "要学习计划（用 teach）"
triggers:
  - "用大白话解释一下"
  - "讲给 5 岁小孩听"
  - "这个报错什么意思说人话"
skill_path: ~/.today/skills/user/eli5/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-eli5.git ~/.today/skills/user/eli5
commands:
  - "ls ~/.today/skills/user/eli5/references/"
input: "主题/代码/概念/报错 + 听的人是谁（再说年龄段或背景）"
output: "一段贴合听众的通俗解释（含类比、例子、可选追问）"
runtime: "纯文本指南；不联网"
upstream: https://github.com/DreambigOu/ELI5
upstream_stars: "2,386"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [DreambigOu/ELI5](https://github.com/DreambigOu/ELI5)（2026-12-28：2,386 ★ · MIT）。上游原文 `references/upstream-skill.md`。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-eli5.git ~/.today/skills/user/eli5
```

## 实测（2026-12-28，Today Linux 沙箱）

- 纯 Markdown 指南，无脚本。

## 目录

```
├── SKILL.md
├── references/upstream-skill.md
├── NOTICE.md
└── LICENSE
```

## 安全自检（skillspector v2.14.0 静态扫描 + 人工读源码）

- skillspector `--no-llm` 扫描：风险分 0（LOW），命中 0 条（无）。**分数只是提示**。
- 人工结论：0 条。纯 Markdown。
- 判定：可安装。文档中只写相对路径与公开链接，不含任何个人账号信息。

## 致谢

- 上游：[DreambigOu/ELI5](https://github.com/DreambigOu/ELI5)

## 许可证

MIT，见 `LICENSE`。
