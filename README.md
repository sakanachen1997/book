# Claude Skills：读书 → 可教学的 skill

本仓库包含两个由逐章精读书籍后制作的 Claude skill：

| Skill | 来源 | 用途 |
|---|---|---|
| `artists-way-coach` | Julia Cameron《The Artist's Way》+ 练习册 | 创造力恢复 12 周课程的讲解、陪跑、诊断、带组 |
| `japanese-grammar-tutor` | Tae Kim《日语语法指南》（中文译本） | 日语语法讲解、系统授课、批改、练习、翻译与写作运用 |

---

## Artist's Way Coach

基于 Julia Cameron《The Artist's Way》（25 周年版）及《The Artist's Way Workbook》逐章精读后制作的 skill，使 Claude 能够：

- 讲解全书与每一周的概念、练习（A）
- 陪伴学员完整走 12 周课程：入门、每周自检、任务布置、关键节点提醒、结业契约（B）
- 针对具体创作困扰做"症状 → 命名 → 处方"式诊断（C）
- 指导组建与带领创意小组 / 神圣圈（D）
- 把书中工具灵活迁移到工作、生活与具体项目中（E）

## 结构
```
.claude/skills/artists-way-coach/
├── SKILL.md                         # 立场、课程地图、五条路线与流程
└── references/
    ├── 00-intro-and-basic-tools.md  # 引言、十条原则、晨间笔记、艺术家约会、填满水井、契约（含练习册 Basic Tools）
    ├── week-01-safety.md … week-12-faith.md   # 每周：核心概念、案例、全部练习与任务、自检、教学要点
    ├── appendix-groups-qa.md        # 作者问答、创意小组指南、神圣圈规则、艺术家祈祷文、十周年序、书单
    ├── exercise-index.md            # 全部练习索引
    └── diagnosis-map.md             # 症状 → 诊断 → 处方；安全边界
```

放在仓库的 `.claude/skills/` 下，在此仓库中使用 Claude Code 时会自动可用；也可将 `artists-way-coach/` 目录复制到 `~/.claude/skills/` 供全局使用。

笔记为学习用的中文转述与摘要，非原书全文；请支持正版图书。阅读过程记录见 `handoff.md`。

---

## Japanese Grammar Tutor（日语语法导师）

基于 Tae Kim《A Guide to Japanese Grammar》中文译本（《日语语法指南》）逐章精读后制作，使 Claude 能够：

- 讲解任意语法点：它做什么、怎么接续、例句、辨析、易错点（A）
- 从假名到高级书面语，按书中顺序系统授课，带复习、练习、产出和进度记录（B）
- 批改学员的日语句子，按"错误 → 原因 → 改正 → 回看章节"诊断（C）
- 出题测验：19 个等级的题库带答案，按正确率决定升级还是回炉（D）
- 灵活运用：中日互译、分析动漫/歌词/新闻等真实语料、按对象选择语体和敬语写邮件（E）

### 结构
```
.claude/skills/japanese-grammar-tutor/
├── SKILL.md                     # 教学立场、内容地图、五条路线与流程、讲解"钥匙句"
└── references/
    ├── 01-intro-and-writing-system.md         # 第1–2章：学习理念、假名、汉字
    ├── 03a-…  03b-…                           # 第3章：基础语法
    ├── 04a-…  04b-…  04c-…  04d-…             # 第4章：基本语法
    ├── 05a-…  05b-…                           # 第5章：特殊表达
    ├── 06-advanced-topics.md                  # 第6章：高级话题
    ├── conjugation-cheatsheet.md              # 活用总表
    ├── grammar-index.md                       # 按"想表达什么"查句型
    ├── exercise-bank.md                       # 分级题库与答案
    └── common-errors.md                       # 常见错误诊断表
```

用法与上面相同：在本仓库中使用 Claude Code 时自动可用，也可复制到 `~/.claude/skills/` 全局使用。笔记为学习用的中文转述与摘要，非原书全文。

