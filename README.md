# Artist's Way Coach — Claude Skill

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
