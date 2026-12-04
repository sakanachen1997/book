# Claude Skills：读书 → 可教学的 skill

本仓库收录逐章精读一本书后制作的 Claude skill，放在 `.claude/skills/` 下；在此仓库中使用 Claude Code 时会自动可用，也可把对应目录复制到 `~/.claude/skills/` 供全局使用。笔记为学习用的中文转述与摘要，非原书全文；请支持正版图书。阅读过程记录见 `handoff.md`。

| Skill | 来源 | 作用 |
|---|---|---|
| `vaganova-ballet-coach` | Agrippina Vaganova《Basic Principles of Classical Ballet》（Dover 版，含第四版俄文序、补遗、带音乐的示范课） | 讲解动作与原理、按书系统学习、技术纠错、设计组合/整堂课/练习计划、流派比较与灵活运用 |
| `artists-way-coach` | Julia Cameron《The Artist's Way》+ Workbook | 讲解、12 周陪跑、创作困扰诊断、带领小组、灵活运用 |

## vaganova-ballet-coach

基于瓦冈诺娃《古典芭蕾基本原理》逐章精读后制作，使 Claude 能够：

- 用瓦冈诺娃的方式讲解任何动作或概念：怎么做、为什么、常见错误、怎么学（A）
- 带人按章节系统学习全书，附自测问题与练习（B）
- 针对具体技术问题做"症状 → 原理 → 口令 → 练习"式纠错，并守住安全边界（C）
- 设计把杆/中间/allegro/足尖组合、整堂课与练习计划，写明拍号、逐拍动作与方向（D）
- 比较法/意/俄三派，把书中原则迁移到成人业余、居家练习、其他舞种等情境（E）

```
.claude/skills/vaganova-ballet-coach/
├── SKILL.md                                   # 立场、全书地图、五条路线与流程
└── references/
    ├── 00-background-and-lesson-construction.md  # 生平与流派综合、作者序（方位图）、课的构成
    ├── 01-basic-conceptions.md … 10-turns.md     # 各章：脚位/plié/épaulement、battements、环动、手臂、舞姿、连接动作、跳跃（07a/07b）、击打、足尖、旋转
    ├── 11-sample-lessons.md                      # 两份示范课（拍号已补全）+ 编课原则
    ├── glossary-index.md                         # 术语表、跳跃分类、三派对照表
    ├── corrections-map.md                        # 纠错表与安全边界
    └── progression-and-class-design.md           # 进阶阶梯、课的骨架、编组合规则、人群改编
```

## artists-way-coach

基于 Julia Cameron《The Artist's Way》（25 周年版）及《The Artist's Way Workbook》逐章精读后制作，使 Claude 能够：

- 讲解全书与每一周的概念、练习（A）
- 陪伴学员完整走 12 周课程：入门、每周自检、任务布置、关键节点提醒、结业契约（B）
- 针对具体创作困扰做"症状 → 命名 → 处方"式诊断（C）
- 指导组建与带领创意小组 / 神圣圈（D）
- 把书中工具灵活迁移到工作、生活与具体项目中（E）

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
