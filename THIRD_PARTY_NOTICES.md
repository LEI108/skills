# 第三方来源与许可

个人编写及本地适配部分采用根目录 [MIT 许可证](LICENSE)。第三方内容保留原许可和来源，不因入库而改称个人原创。

## lean-code-edits

- 原仓库：[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)。
- 核对快照：[2c606141936f1eeef17fa3043a72095b4765b9c2](https://github.com/forrestchang/andrej-karpathy-skills/tree/2c606141936f1eeef17fa3043a72095b4765b9c2)。
- 核对日期：2026-12-05。
- 原始路径：`CLAUDE.md`、`skills/karpathy-guidelines/SKILL.md`；许可依据同时包括 `README.md` 和 `.claude-plugin/plugin.json`。
- 原作者标识：插件清单声明为 `forrestchang`。这不是 Andrej Karpathy 本人发布的技能仓库，不将思想来源等同于该仓库作者。
- 原许可：上述 README、技能 frontmatter 和插件清单均声明 MIT。此快照没有单独的 LICENSE 文件或版权声明，不虚构原始版权年份和署名。
- 涉及本地文件：[AGENTS.md](skills/lean-code-edits/AGENTS.md) 为四项原则的适配；[SKILL.md](skills/lean-code-edits/SKILL.md)、README 与 Agent 元数据来自维护者已有的本地技能。
- 既有适配：将澄清限制在重要不确定事项，强调任务尺度的最小验证，增加 Codex 入口与元数据。这些适配在本次迁移前已经存在，不是本轮重写。
- 本次迁移：将入口、规则和元数据统一到技能根目录，移除不存在的中文 README 链接，保留其余已有内容。
- 随技能提供 [LICENSE](skills/lean-code-edits/LICENSE)，含 MIT 条款、来源标识与本地适配署名，确保单独复制技能时不会丢失许可说明。

此 commit 是本轮核对来源的固定快照，不宣称它就是最初编写本地技能时采用的精确上游版本；原本地目录没有可追溯的 Git 版本信息。

## 其他现有技能

`frontend-design`、`precision-frontend-engineering`、`lanhu-design-build` 按维护者提供的个人实现迁入，迁入时本地文件未标记其他第三方技能来源；不据此宣称已穷尽历史来源。后续复制或实质改编另行登记，其中 precision 的本次定向适配见下一节。

## precision-frontend-engineering：定向适配

- 原仓库：[mattpocock/skills](https://github.com/mattpocock/skills)。
- 固定来源：[f72828b1963140a33111a18bb3c4c64ebac305bc](https://github.com/mattpocock/skills/tree/f72828b1963140a33111a18bb3c4c64ebac305bc)，沿用补充评估时读取的快照，不追随浮动分支。
- 核对与适配日期：2026-12-05。
- 原许可：[上游 LICENSE](https://github.com/mattpocock/skills/blob/f72828b1963140a33111a18bb3c4c64ebac305bc/LICENSE)，MIT，Copyright (c) 2026 Matt Pocock。
- 原有技能与本次本地编写部分继续按 MIT 许可提供；[随技能 LICENSE](skills/precision-frontend-engineering/LICENSE) 保留 LEI108 署名，并增加 Matt Pocock 版权通知，完整 MIT 条款保留，单独复制技能时仍可携带。

| 上游原始路径 | 本地涉及文件 | 定向适配 |
| --- | --- | --- |
| [skills/engineering/code-review/SKILL.md](https://github.com/mattpocock/skills/blob/f72828b1963140a33111a18bb3c4c64ebac305bc/skills/engineering/code-review/SKILL.md) | [入口](skills/precision-frontend-engineering/SKILL.md)、[抽象参考](skills/precision-frontend-engineering/references/component-reuse-and-boundaries.md)、[验证参考](skills/precision-frontend-engineering/references/focused-verification.md) | 当前规格与项目约定两条审阅轴；针对推测性泛化、无实质收益转交层的判断，保留启发式而非硬性重构命令 |
| [skills/engineering/codebase-design/SKILL.md](https://github.com/mattpocock/skills/blob/f72828b1963140a33111a18bb3c4c64ebac305bc/skills/engineering/codebase-design/SKILL.md) | 抽象参考 | 将 deletion test 与小接口原则应用于 API/helper：移除包装后，必要复杂度是否回到调用方；保留项目既有边界的合理例外 |
| [skills/engineering/tdd/SKILL.md](https://github.com/mattpocock/skills/blob/f72828b1963140a33111a18bb3c4c64ebac305bc/skills/engineering/tdd/SKILL.md) | 验证参考 | 验证公开行为而非私有实现形状，不引入完整 TDD 流程 |
| [skills/engineering/tdd/mocking.md](https://github.com/mattpocock/skills/blob/f72828b1963140a33111a18bb3c4c64ebac305bc/skills/engineering/tdd/mocking.md) | [API 与 mock 参考](skills/precision-frontend-engineering/references/api-contracts-and-mocks.md) | 将边界 mock、明确操作对应明确形状用于页面预开发；不把测试替身等同于开发 mock，不强加新框架或依赖注入 |

这些是选取后的本地改写，不是整套技能迁入；不依赖上游技能安装、事项跟踪、并行委派、自动提交或完整架构流程。两阶段交付与表达质量仍按维护者需求编写，不把整个本地技能归称上游作品。此次记录不升级下述七个首批技能的原始来源版本。

## mattpocock/skills：阶段 3 首批技能

- 原仓库：[mattpocock/skills](https://github.com/mattpocock/skills)。
- 固定来源：[72188b29f453b07d5759c56e303e1542cb1cea92](https://github.com/mattpocock/skills/tree/72188b29f453b07d5759c56e303e1542cb1cea92)。继续采用调研基线，不宣称这是最新版本。
- 核对日期：2026-12-05；已通过原仓库 API 核对该 commit，并从干净的该版本工作树复制。
- 原许可：[上游 LICENSE](https://github.com/mattpocock/skills/blob/72188b29f453b07d5759c56e303e1542cb1cea92/LICENSE)，MIT，`Copyright (c) 2026 Matt Pocock`。
- 共复制 17 个入口、元数据和参考文件；每个技能另携带一份未经改写的上游 LICENSE，共新增 24 个技能文件。个人适配部分按根 MIT 许可提供，不把上游内容改称个人原创。

| 本地技能 | 上游原始目录 | 本地适配 |
| --- | --- | --- |
| [grilling](skills/grilling/SKILL.md) | `skills/productivity/grilling/` | 限定关键决策与当前范围，遵循宿主提问限制，事实查询允许本地完成，委派须获授权；澄清确认不扩展实施权限 |
| [grill-me](skills/grill-me/SKILL.md) | `skills/productivity/grill-me/` | 用技能加载能力或相对文件读取替代固定 `Skill` 工具，声明共享依赖及缺失处理 |
| [domain-modeling](skills/domain-modeling/SKILL.md) | `skills/engineering/domain-modeling/` | 区分讨论与授权落盘；ADR 变更遵循目标仓库约定，默认保留被替代的旧记录而非自动删除 |
| [grill-with-docs](skills/grill-with-docs/SKILL.md) | `skills/engineering/grill-with-docs/` | 以可用加载方式组合两个共享技能，明确文档编辑授权及完整依赖 |
| [handoff](skills/handoff/SKILL.md) | `skills/productivity/handoff/` | 不假设 `Skill` 工具，补充交接状态与待授权事项、唯一临时文件及返回路径；保留引用已有产物与脱敏要求 |
| [research](skills/research/SKILL.md) | `skills/engineering/research/` | 委派仅在获准时执行，否则本地调研；区分事实、推断与证据缺口，尊重落盘范围，禁止调研顺带安装或发布 |
| [writing-for-agents](skills/writing-for-agents/SKILL.md) | `skills/productivity/writing-for-agents/` | 保留写作正文；将 `SKILL-MECHANICS.md` 中其他宿主特定的调用论述适配为 Codex 元数据、策略及依赖读取边界 |

七个 `agents/openai.yaml` 均逐字节保留。`grill-me`、`grill-with-docs`、`handoff` 的入口移除其他宿主使用的 `disable-model-invocation` 字段，保留其已有的 `policy.allow_implicit_invocation: false`；`handoff` 的 `argument-hint` 移除，关注点参数的正文处理保留。修改过的文本统一使用 LF 行尾并清理末尾空行，不重排其余原始资源。

没有复制上游安装器、发布脚本、插件清单或整仓 Agent 指令。

## mattpocock/skills：阶段 4 to-spec

- 原仓库：[mattpocock/skills](https://github.com/mattpocock/skills)；固定来源继续采用 [72188b29f453b07d5759c56e303e1542cb1cea92](https://github.com/mattpocock/skills/tree/72188b29f453b07d5759c56e303e1542cb1cea92)，核对日期为 2026-12-05。不更新阶段 3 七个技能的来源版本。
- 原始路径：[skills/engineering/to-spec/SKILL.md](https://github.com/mattpocock/skills/blob/72188b29f453b07d5759c56e303e1542cb1cea92/skills/engineering/to-spec/SKILL.md) 与 [agents/openai.yaml](https://github.com/mattpocock/skills/blob/72188b29f453b07d5759c56e303e1542cb1cea92/skills/engineering/to-spec/agents/openai.yaml)。
- 原许可：[上游 LICENSE](https://github.com/mattpocock/skills/blob/72188b29f453b07d5759c56e303e1542cb1cea92/LICENSE)，MIT，`Copyright (c) 2026 Matt Pocock`；[本地随技能许可证](skills/to-spec/LICENSE)逐字节保留。个人适配按根 MIT 许可提供。

| 本地文件 | 适配或保留内容 |
| --- | --- |
| [SKILL.md](skills/to-spec/SKILL.md) | 保留从会话与仓库事实整理目标、设计取舍、验证及非目标的能力；改为目标仓库本地 Markdown，支持授权落盘或仅返回草稿，复用已定决定并标明缺口。移除其他宿主的 `disable-model-invocation` 字段、强制 setup、事项跟踪与发布步骤；将一般性的路径和代码限制调整为避免逐文件实施脚本，不强制长用户故事或单一测试接缝。明确规格不授予实施或外部操作权限 |
| [agents/openai.yaml](skills/to-spec/agents/openai.yaml) | 逐字节保留显示名称、简述及 `policy.allow_implicit_invocation: false`，不新增工具或其他技能依赖 |
| [LICENSE](skills/to-spec/LICENSE) | 从该固定 commit 的根许可证复制，不改写上游版权通知 |

该技能包含上述三个文件，不复制上游 setup、安装器、发布脚本或事项跟踪配置。
