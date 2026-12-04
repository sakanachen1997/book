# Handoff / 进度记录

## 当前任务（2026-12）：Tae Kim《日语语法指南》（中译本，pizzamx 译，303 页 PDF）→ skill `japanese-grammar-tutor`
- 要求：充分阅读每一章，掌握练习与基本思想，做成可教授并灵活运用的 skill；不使用 subagent；每章写 md。
- 原文：`pdftotext -layout` 后清洗（去行首空白、空行、页码）得到 `$SCRATCH/txt/c.txt`（9979 行）。
  SCRATCH=/tmp/claude-0/s/956011688927/scratchpad（可能被清理；重建命令：
  `pdftotext -layout taekim_a4.pdf tk.txt; sed -E 's/^\s+//; s/\s+$//; s/ {2,}/  /g' tk.txt | grep -v -E '^\s*$|^[0-9]+$|^[ivx]+$' > c.txt`）
- c.txt 分段行号：Ch1 300；Ch2 359；3.1 670；3.8 1337；3.12 1997；4.1 2135；4.2 2373；4.3 2495；4.4 2691；4.5 3011；4.6 3273；4.7 3423；4.8 3539；4.9 3754；4.10 3920；4.11 4121；4.12 4247；4.13 4471；4.14 4569；4.15 4772；4.16 4975；4.17 5211；4.18 5490；5.1 5764；5.2 6067；5.3 6355；5.4 6453；5.5 6546；5.6 6682；5.7 7079；5.8 7351；5.9 7552；5.10 7638；5.11 7789；5.12 7915；5.13 8128；6.1 8212；6.2 8347；6.3 8564；6.4 8712；6.5 8905；6.6 9035；6.7 9194；6.8 9411；6.9 9524；6.10 9634；Ch7 目次(索引) ~9700–9979。
- 本书无独立习题（原网站练习另行发布），4.18 为复习对话；笔记中的"练习"为据各章例句设计。
- 笔记位置：`.claude/skills/japanese-grammar-tutor/references/`

### 进度
- [x] Ch1–2 → 01-intro-and-writing-system.md
- [x] 3.1–3.7 → 03a-basic-grammar-state-particles-adj-verbs.md
- [x] 3.8–3.12 → 03b-basic-grammar-verb-particles-clauses-no.md
- [x] 4.1–4.5 → 04a-politeness-questions-compound-te.md
- [x] 4.6–4.10 → 04b-potential-naru-conditionals-must-desire.md
- [x] 4.11–4.15 → 04c-quoting-iu-try-giving-requests.md
- [x] 4.16–4.18 → 04d-numbers-slang-sentence-endings.md
- [x] 5.1–5.6 → 05a-causative-passive-keigo-shimau-certainty-amount.md
- [x] 5.7–5.13 → 05b-similarity-comparison-negatives-time.md
- [x] 6.1–6.10 → 06-advanced-topics.md
- [x] Ch7 目次（译者加的按假名索引）已读 → 改做 grammar-index.md（句型→笔记文件）
- [x] SKILL.md、conjugation-cheatsheet.md、grammar-index.md、exercise-bank.md、common-errors.md、README 更新（全部完成）

---

## 已完成的上一个任务：Artist's Way（艺术家之路）→ skill `artists-way-coach`（全部完成，见 .claude/skills/artists-way-coach/）
