# skills

维护个人开发中常用的 Agent skills，先服务真实工作，再逐步形成可供他人使用的开源技能库。

## 当前状态

阶段 1 的维护约定与阶段 2 的四个技能迁移已完成，维护者已确认原有四个技能均经实战使用并有效，详见[迁移与验证记录](docs/migration-checks.md)。阶段 3 进行中：已引入七个协作与技能编写技能，全部 11 个技能通过隔离装载与原生发现检查；`research` 与 `writing-for-agents` 已完成首轮审阅型应用，其他代表性行为试用仍待完成，详见[协作技能适配与验证记录](docs/collaboration-checks.md)。

当前没有已发布的版本标签、npm 包或插件。现有全局安装按维护者决定保持不变，待仓库后续建设维护完成且实际需要更新时再单独处理。仓库许可证为 MIT，第三方来源单独记录。

## 技能目录

| 分类 | 技能 | 职责 | 当前维护定位 |
| --- | --- | --- | --- |
| 通用工程 | [lean-code-edits](skills/lean-code-edits/SKILL.md) | 最小实现、精准修改和与风险相称的验证 | 核心主力，基本稳定定型 |
| 前端 | [frontend-design](skills/frontend-design/SKILL.md) | 视觉设计与产品级界面实现 | 长期在用，两批定点修订完成，待新版使用反馈 |
| 前端 | [precision-frontend-engineering](skills/precision-frontend-engineering/SKILL.md) | 契约预搭、mock 到真实接口的交付，以及克制实现与产品化表达 | 孵化探索，新定位修订与定向适配完成，待新版使用反馈 |
| 设计还原 | [lanhu-design-build](skills/lanhu-design-build/SKILL.md) | 基于蓝湖证据的设计还原与验收 | 已完成多轮日常实战 |
| 需求澄清 | [grilling](skills/grilling/SKILL.md) | 围绕关键决策树分轮访谈 | 首批适配，待行为试用 |
| 需求澄清 | [grill-me](skills/grill-me/SKILL.md) | 启动计划与设计访谈的显式入口 | 首批适配，待行为试用 |
| 领域建模 | [domain-modeling](skills/domain-modeling/SKILL.md) | 澄清领域术语，按需记录词汇表与 ADR | 首批适配，待行为试用 |
| 需求澄清 | [grill-with-docs](skills/grill-with-docs/SKILL.md) | 结合访谈、领域术语与决策文档 | 首批适配，待行为试用 |
| 会话交接 | [handoff](skills/handoff/SKILL.md) | 在系统临时目录生成脱敏交接文档 | 首批适配，待行为试用 |
| 资料调研 | [research](skills/research/SKILL.md) | 基于第一手来源形成可追溯的调研记录 | 已有首轮审阅型使用反馈 |
| 技能维护 | [writing-for-agents](skills/writing-for-agents/SKILL.md) | 编写技能与 Agent 文档，控制上下文及认知负担 | 已有审阅及定点编写使用反馈 |

前三个技能依赖目标项目中可用的读写、运行或浏览器能力，具体检查取决于任务。`precision-frontend-engineering` 可以配合其他技能使用，不要求强制安装整组技能。

`lanhu-design-build` 的配套 MCP 项目为 [LEI108/lanhu-mcp-masterjson](https://github.com/LEI108/lanhu-mcp-masterjson)。使用时需要已配置、能访问指定设计的蓝湖 MCP，且须提供该技能约定的预览、图层和属性证据能力。安装技能不等于安装或授权 MCP；工具不可用时应报告缺失，不编造设计数值或验收结论。

维护定位不等同于效果验证结论；已有实战价值不代表内容无需维护。`frontend-design` 的[整体审阅报告](docs/frontend-design-review.md)已完成，并已按确认完成 F1–F6 两批定点修订，新版行为尚待实际使用反馈。`precision-frontend-engineering` 已按补充初衷完成[新定位修订](docs/precision-frontend-engineering-review.md#新定位修订记录)：支持契约未定时的正式页面预搭建与文档到位后的收敛接入，将直接实现及表达质量提为主线；逐项清理首轮冗余要求，并定向适配上游审阅、抽象与 mock 原则。名称、独立结构及调用策略保持不变，新版行为待实际使用反馈；不把静态检查视作行为验证。后续安排见[现有技能维护支线](docs/roadmap.md#现有技能维护支线)。

### 协作技能的调用与依赖

- `grill-me`、`grill-with-docs`、`handoff` 保留上游已有的显式调用策略，可在支持的客户端中使用 `$grill-me`、`$grill-with-docs`、`$handoff`。当前只验证隔离副本的发现，未将新增技能安装到你的日常环境。
- `grill-me` 需要同时携带 `grilling`；`grill-with-docs` 需要同时携带 `grilling` 和 `domain-modeling`（包括其格式参考文件）。读取依赖不等于安装依赖，缺失时应报告。
- `grilling`、`domain-modeling`、`research`、`writing-for-agents` 保留上游默认的自动选择策略；是否正确触发和执行仍需行为试用，不由装载检查推断。
- 访谈只处理影响当前范围的关键未知决策，不强制普通小任务走完整访谈。`research` 与 `grilling` 仅在明确获准且具备能力时委派，否则本地完成；技能本身不授予委派或外部操作权限。

后续规格整理与分发安排，以及当前技能的收录顺序和验收条件，见[路线图](docs/roadmap.md)。

## 组织原则

- 小而完整：每个技能解决明确问题，不建设包办一切的流程。
- 按需组合：明确技能依赖，不要求日常小任务走完所有环节。
- 来源可追溯：区分个人内容、第三方内容和本地适配。
- 验证范围明确：能被发现、能被安装和行为正确是不同层次。
- 仓库是源码：全局或项目级安装目录不作为第二份维护源。

## 仓库结构

```text
.
├── README.md                  # 定位、技能目录和当前状态
├── AGENTS.md                  # 维护本仓库时的 Agent 规则
├── LICENSE                    # MIT 许可证
├── THIRD_PARTY_NOTICES.md      # 第三方来源与许可记录
├── skills/
│   ├── lean-code-edits/
│   ├── frontend-design/
│   ├── precision-frontend-engineering/
│   ├── lanhu-design-build/
│   ├── grilling/
│   ├── grill-me/
│   ├── domain-modeling/
│   ├── grill-with-docs/
│   ├── handoff/
│   ├── research/
│   └── writing-for-agents/
└── docs/
    ├── git-conventions.md     # 提交、协作和版本约定
    ├── migration-checks.md    # 阶段 2 的迁移与验证边界
    ├── collaboration-checks.md # 阶段 3 的适配、依赖与验证边界
    └── roadmap.md             # 范围、阶段和验收条件
```

技能统一放在 `skills/<skill-name>/`，用 README 分类，暂不增加物理分组层级。每个技能以 `SKILL.md` 为入口，按实际需要携带 `agents/`、`references/`、`scripts/`、`assets/` 等资源，不创建空目录占位。

- `SKILL.md` 及其引用资源：供 Agent 执行技能。
- `docs/`：供维护者和使用者理解仓库及复杂工作流。
- `AGENTS.md`：约束本仓库维护，不是要安装的技能。
- 每个技能携带 `LICENSE`，单独复制时保留；第三方出处以来源记录为准。

## 安装与分发

目前完成了本机 Codex CLI 0.160.1 对全部 11 个技能的临时目录复制式装载与原生技能发现验证，未修改真实用户的安装目录，未验证 Git 安装器、npm 同步或插件分发。

暂不提供未验证的远程安装命令。后续先验证 Git 仓库按需安装，再支持 npm 项目依赖与技能同步；Agent 插件按实际客户端需求增加。

正式公布安装方式前，需要在隔离目录验证资源完整性、升级及移除。支持哪些客户端、版本及更新方式，以实际验证记录为准。

## 维护入口

- [Agent 维护规则](AGENTS.md)
- [Git 提交与版本约定](docs/git-conventions.md)
- [范围与阶段路线图](docs/roadmap.md)
- [迁移与验证记录](docs/migration-checks.md)
- [协作技能适配与验证记录](docs/collaboration-checks.md)
- [第三方来源与许可](THIRD_PARTY_NOTICES.md)

仓库文档以简体中文为主，技能名称、配置键和提交类型保留英文；迁入已有技能时不强制翻译正文。

## 参考与许可

参考 [mattpocock/skills](https://github.com/mattpocock/skills) 的小型技能组合方式及仓库职责划分；调研快照和选型记录见[路线图](docs/roadmap.md#调研基线)。

本仓库采用 [MIT 许可证](LICENSE)，版权署名为 LEI108。第三方内容及本地适配见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，不把第三方技能标为个人原创。
