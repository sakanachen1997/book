# Handoff / 进度记录

## 任务 2（当前）：Vaganova《Basic Principles of Classical Ballet》→ skill `vaganova-ballet-coach`

任务：精读瓦冈诺娃《古典芭蕾基本原理》（Dover 1969 版，含第四版俄文序、补遗、带音乐的示范课），逐章写学习笔记，做成可教授/指导/灵活运用本书内容的 skill。不使用 subagent。

- 原文文本（会话临时目录，可能被清理）：`$SCRATCH/txt/book.txt`（epub 解包后 `pandoc *.html -t plain --wrap=none` 拼接，正文到 2965 行，之后是索引与 Dover 书目）。插图在 `$SCRATCH/epub/images/`。
- 分段行号：俄文第四版序 139；英文第二版序 227；作者序 237；导论·课的构成 291；I 基本概念 385；II Battements 551；III 腿的环动 801；IV 手臂 857；V 身体舞姿 1031；VI 连接与辅助动作 1126；VII 跳跃 1304；VIII 击打 1900；IX 足尖 2024；X 旋转 2122；XI 其他旋转 2332；示范课 2406；带音乐的示范课 2537；补遗 2881；索引 2966。
- 笔记位置：`.claude/skills/vaganova-ballet-coach/references/`

### 进度
- [x] 序言/作者序/课的构成 → references/00-background-and-lesson-construction.md
- [x] I 基本概念（脚位、plié、épaulement、croisé/effacé、en dehors/dedans、外开解剖、aplomb）→ 01-basic-conceptions.md
- [x] II Battements → 02-battements.md
- [x] III 腿的环动 → 03-rotary-movements.md
- [x] IV 手臂、port de bras（六种）、temps lié → 04-arms-and-port-de-bras.md
- [x] V Attitude / Arabesque / Écarté → 05-poses.md
- [x] VI 连接与辅助动作 → 06-connecting-movements.md
- [x] VII 跳跃（拆两份）→ 07a-jumps-principles-changement-assemble-jete.md、07b-jumps-sissonne-to-cabriole.md
- [x] VIII 击打 → 08-beats.md
- [x] IX 足尖 → 09-pointe-work.md
- [x] X 旋转 + XI 其他旋转 → 10-turns.md
- [x] 两份示范课（拍号图片已逐一辨认补全）→ 11-sample-lessons.md
- 补遗（Supplement）注 1–21 与脚注已分散并入相应章节笔记；索引已核对覆盖。
- [x] SKILL.md、glossary-index.md（术语+跳跃分类+三派对照）、corrections-map.md（纠错+安全边界）、progression-and-class-design.md（进阶阶梯+编课）、README 完成

---


## 任务 1（已完成）：Artist's Way → skill `artists-way-coach`

任务：精读《The Artist's Way》(25周年版) 与《The Artist's Way Workbook》，为每章写学习笔记，最终做成一个可以教授/指导本书内容的 skill。不使用 subagent。

- 原文文本（会话临时目录，可能被清理）：`$SCRATCH/txt/book.txt`（6328 行）、`$SCRATCH/txt/wb.txt`（2698 行），由 `pandoc xxx.epub -t plain --wrap=none` 生成。
- 正书分段行号：引言/基础工具 200–858；W1 859；W2 1153；W3 1444；W4 1781；W5 2056；W6 2326；W7 2542；W8 2796；W9 3182；W10 3402；W11 3711；W12 3911；结语/Q&A/Creative Clusters 4150–4257；附录1/2 4258–4476；阅读书单 4477。
- 练习册分段行号：引言 166；Basic Tools 226；W1 746；W2 925；W3 1069；W4 1227；W5 1360；W6 1531；W7 1674；W8 1829；W9 1983；W10 2141；W11 2336；W12 2476；Creative Clusters 2626。
- 笔记位置：`.claude/skills/artists-way-coach/references/`

### 进度
- [x] 00 引言 + 基础工具（书 + 练习册 Basic Tools）→ references/00-intro-and-basic-tools.md
- [x] W1 Safety → week-01-safety.md
- [x] W2 Identity → week-02-identity.md
- [x] W3 Power → week-03-power.md
- [x] W4 Integrity → week-04-integrity.md
- 观察：练习册各周基本就是书中 Tasks + Check-in 的可填写版（有少量措辞增补，如"记录下来"），无新增长文；练习册价值主要在 Introduction/Basic Tools 和末尾 Creative Clusters Guide。
- [x] W5 Possibility → week-05-possibility.md
- [x] W6 Abundance → week-06-abundance.md
- [x] W7 Connection → week-07-connection.md
- [x] W8 Strength → week-08-strength.md
- [x] W9 Compassion → week-09-compassion.md
- [x] W10 Self-Protection → week-10-self-protection.md
- [x] W11 Autonomy → week-11-autonomy.md
- [x] W12 Faith + 结业契约 + Epilogue → week-12-faith.md
- [x] Q&A / Creative Clusters / Sacred Circle / Artist's Prayer / 十周年序 / 书单 → appendix-groups-qa.md
- [x] SKILL.md + exercise-index.md + diagnosis-map.md + README.md 完成
