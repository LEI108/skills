# skills

维护个人开发中常用的 Agent skills，先服务真实工作，再逐步形成可供他人使用的开源技能库。

## 当前状态

当前收录 12 个技能，涵盖日常工程、前端交付、需求澄清、会话交接、调研和技能维护。技能能力与依赖见下表，安装方式见[安装与分发](#安装与分发)，按任务选择和请求写法见[使用示例](docs/usage-examples.md)。

分发优先复用现成工具，不自研安装管理；当前提供 Windows + Codex 的项目级固定版本安装示例，尚未发布版本标签、npm 包或插件。

## 技能目录

| 分类 | 技能 | 职责 |
| --- | --- | --- |
| 通用工程 | [lean-code-edits](skills/lean-code-edits/SKILL.md) | 最小实现、精准修改和与风险相称的验证 |
| 前端 | [frontend-design](skills/frontend-design/SKILL.md) | 视觉设计与产品级界面实现 |
| 前端 | [frontend-api-delivery](skills/frontend-api-delivery/SKILL.md) | 契约预搭、mock 到真实接口的交付，以及克制实现与产品化表达 |
| 设计还原 | [lanhu-design-build](skills/lanhu-design-build/SKILL.md) | 基于蓝湖证据的设计还原与验收 |
| 需求澄清 | [grilling](skills/grilling/SKILL.md) | 围绕关键决策树分轮访谈 |
| 需求澄清 | [grill-me](skills/grill-me/SKILL.md) | 启动计划与设计访谈的显式入口 |
| 领域建模 | [domain-modeling](skills/domain-modeling/SKILL.md) | 澄清领域术语，按需记录词汇表与 ADR |
| 需求澄清 | [grill-with-docs](skills/grill-with-docs/SKILL.md) | 结合访谈、领域术语与决策文档 |
| 会话交接 | [handoff](skills/handoff/SKILL.md) | 在系统临时目录生成脱敏交接文档 |
| 资料调研 | [research](skills/research/SKILL.md) | 基于第一手来源形成可追溯的调研记录 |
| 技能维护 | [writing-for-agents](skills/writing-for-agents/SKILL.md) | 编写技能与 Agent 文档，控制上下文及认知负担 |
| 规格整理 | [to-spec](skills/to-spec/SKILL.md) | 将已确认讨论整理为本地 Markdown 规格 |

前三个技能依赖目标项目中可用的读写、运行或浏览器能力，具体检查取决于任务。`frontend-api-delivery` 可以配合其他技能使用，不要求强制安装整组技能。

`lanhu-design-build` 的配套 MCP 项目为 [LEI108/lanhu-mcp-masterjson](https://github.com/LEI108/lanhu-mcp-masterjson)。使用时需要已配置、能访问指定设计的蓝湖 MCP，且须提供该技能约定的预览、图层和属性证据能力。安装技能不等于安装或授权 MCP；工具不可用时应报告缺失，不编造设计数值或验收结论。

### 协作技能的调用与依赖

- `grill-me`、`grill-with-docs`、`handoff`、`to-spec` 保留上游已有的显式调用策略，可在支持的客户端中使用对应的 `$技能名`。
- `grill-me` 需要同时携带 `grilling`；`grill-with-docs` 需要同时携带 `grilling` 和 `domain-modeling`（包括其格式参考文件）。读取依赖不等于安装依赖，缺失时应报告。
- `to-spec` 自包含，不依赖事项跟踪 setup 或其他技能；在目标仓库的授权范围内生成本地文档，不顺带实施或发布。
- `grilling`、`domain-modeling`、`research`、`writing-for-agents` 保留上游默认的自动选择策略；实际选择和执行由客户端与任务决定。
- 访谈只处理影响当前范围的关键未知决策，不强制普通小任务走完整访谈。`research` 与 `grilling` 仅在明确获准且具备能力时委派，否则本地完成；技能本身不授予委派或外部操作权限。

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
├── CONTRIBUTING.md            # 反馈、贡献与最小验证
├── .gitignore                 # 本地开发资料的排除规则
├── LICENSE                    # MIT 许可证
├── THIRD_PARTY_NOTICES.md      # 第三方来源与许可记录
├── skills/
│   ├── lean-code-edits/
│   ├── frontend-design/
│   ├── frontend-api-delivery/
│   ├── lanhu-design-build/
│   ├── grilling/
│   ├── grill-me/
│   ├── domain-modeling/
│   ├── grill-with-docs/
│   ├── handoff/
│   ├── research/
│   ├── writing-for-agents/
│   └── to-spec/
└── docs/
    ├── git-conventions.md     # 提交、协作和版本约定
    └── usage-examples.md      # 面向实际任务的请求示例
```

技能统一放在 `skills/<skill-name>/`，用 README 分类，暂不增加物理分组层级。每个技能以 `SKILL.md` 为入口，按实际需要携带 `agents/`、`references/`、`scripts/`、`assets/` 等资源，不创建空目录占位。

- `SKILL.md` 及其引用资源：供 Agent 执行技能。
- `docs/`：面向使用者和贡献者的公开说明。
- `AGENTS.md`：约束本仓库维护，不是要安装的技能。
- 每个技能携带 `LICENSE`，单独复制时保留；第三方出处以来源记录为准。

## 安装与分发

首轮面向 Windows + Codex，默认项目级、按需选择技能并携带必要依赖。安装、更新和卸载复用宿主或现成工具，本库负责技能内容、依赖说明与已验证用法，不提供安装副本的归属管理或修改合并功能。npm 包、专属同步及插件分发均按后续真实需求评估，不是首轮必交付。

### 安装前

- 准备 Git、Node.js `>=22.20.0` 及随附的 npm/npx，并能访问 GitHub 和 npm registry。Node 要求来自下述 Skills CLI `1.10.1`，不是技能正文的运行时要求。`npx` 获取的是第三方分发工具，不是本仓库的 npm 包。
- 以下命令固定使用 Skills CLI `1.10.1` 和 Git commit `b7983a7ea24d4cb90c6806e8ad1da445d04c86d6`，不跟随分支变化。该来源包含本页列出的 12 个技能，以下示例只装载所选技能及其必要依赖。
- 先切换到要使用技能的**目标项目根目录**。示例用于所选技能尚未安装的干净目标；已有同名项目或全局技能时，先确定保留哪份，避免覆盖或重复发现。不要为试用而直接在本技能库根目录安装。
- 命令中的两个 `--yes` 分别用于免交互获取工具与装载技能。**重复安装可能替换同名目录内的内容，包括本地修改和额外文件；省略 `--yes` 也不构成保护保证。** 更新前自行保留需要的内容，不直接对有修改的副本运行这些命令。

### 单技能安装

在目标项目根目录执行：

~~~powershell
npx --yes skills@1.10.1 add LEI108/skills@b7983a7ea24d4cb90c6806e8ad1da445d04c86d6 --skill lean-code-edits --agent codex --copy --yes
~~~

所选技能复制到 `.agents/skills/lean-code-edits/`，携带入口、`AGENTS.md`、元数据及许可；项目根目录生成 `skills-lock.json`，记录来源与 commit。不使用 `--global`，也不安装其他技能。

### 前端接口交付技能安装

`frontend-api-delivery` 自包含，不需要安装其他技能：

~~~powershell
npx --yes skills@1.10.1 add LEI108/skills@b7983a7ea24d4cb90c6806e8ad1da445d04c86d6 --skill frontend-api-delivery --agent codex --copy --yes
~~~

该技能原名为 `precision-frontend-engineering`。已有旧名副本时，先确定保留哪份，避免新旧两份重复发现。

### 组合技能安装

`grill-with-docs` 需要 `grilling` 和 `domain-modeling`，必须显式选择完整组合；工具不会根据技能正文自动补齐依赖：

~~~powershell
npx --yes skills@1.10.1 add LEI108/skills@b7983a7ea24d4cb90c6806e8ad1da445d04c86d6 --skill grill-with-docs grilling domain-modeling --agent codex --copy --yes
~~~

结果是 `.agents/skills/` 下的三个技能目录，包含 `domain-modeling` 的 `ADR-FORMAT.md` 和 `GLOSSARY-FORMAT.md`。其他组合的必要依赖见[调用与依赖](#协作技能的调用与依赖)，不将上述安装验证扩大到所有技能。

### 规格整理技能安装

`to-spec` 自包含，不需要安装其他技能或事项跟踪配置：

~~~powershell
npx --yes skills@1.10.1 add LEI108/skills@b7983a7ea24d4cb90c6806e8ad1da445d04c86d6 --skill to-spec --agent codex --copy --yes
~~~

安装后，可通过 `$to-spec` 将已确认的讨论整理为目标项目的本地 Markdown 规格；文档写入仍须处于当前任务的授权范围内。

### 发现、使用与更新

在目标项目中使用 Codex，通过 `/skills` 或输入 `$` 核对所选技能；如未出现，可重启 Codex。`grill-with-docs` 是显式入口，可用 `$grill-with-docs` 提出任务。发现方式见 [OpenAI 官方技能文档](https://learn.chatgpt.com/docs/build-skills.md)；安装技能不等于配置 MCP、授权外部操作或验证了实际任务效果。

`--copy` 安装的是独立副本，不自动跟随远端更新；重复执行同一固定 commit 仍是该版本。需要新版本时，应先处理自有修改，再将来源改为明确的目标 commit，按所选技能重新装载；这属于覆盖式重装，不承诺保留、合并或恢复本地内容。跨版本更新、移除及恢复尚未验收，本页不额外提供这些操作的命令。

已核对的范围为上述四个示例的安装、必要资源及 Codex CLI 0.160.1 的发现。安装与发现不等于实际任务效果；独立模型行为、其他技能的安装、跨版本更新、移除及恢复不在这组用法的验证范围内。

## 维护入口

- [反馈与贡献指南](CONTRIBUTING.md)
- [Agent 维护规则](AGENTS.md)
- [Git 提交与版本约定](docs/git-conventions.md)
- [第三方来源与许可](THIRD_PARTY_NOTICES.md)

仓库文档以简体中文为主，技能名称、配置键和提交类型保留英文；迁入已有技能时不强制翻译正文。

## 参考与许可

参考 [mattpocock/skills](https://github.com/mattpocock/skills) 的小型技能组合方式及仓库职责划分；已引入内容的固定来源、许可和适配范围见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

本仓库采用 [MIT 许可证](LICENSE)，版权署名为 LEI108。第三方内容及本地适配见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，不把第三方技能标为个人原创。
