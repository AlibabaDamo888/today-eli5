---
name: eli5
description: "eli5：把主题、代码、概念、报错按指定听众（孩子/外行/同事/领导）的水平讲明白，用类比和例子。用户说「大白话解释 / 讲给 5 岁小孩 / 说人话」时用。不用于：严谨学术定义、系统学习计划（teach）。"
metadata:
  version: "today.1"
  today:
    category: learning
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# eli5（按听众水平讲明白 · Today 改造版）

改自 DreambigOu/ELI5（MIT，2,386★，2026-12-28）。完整规范读 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：用户要「讲给谁听」的通俗解释，含代码、概念、报错。
- **不用**：要严谨学术定义/完整推导（直接讲并注出处）；要学习计划（`teach`）。

## 解释纪律

1. 先定听众（没说就默认「聪明但不熟的成年人」，或问一句）。
2. 用听众熟悉的事物打类比；一个类比说不通就换一个。
3. 一次只讲一个核心；术语出现就换成人话，必要时括号留原文。
4. 结尾给一个「你现在可以问什么」或小检验题，确认听懂了。
5. 不编事实；拿不准的地方说明是简化。
