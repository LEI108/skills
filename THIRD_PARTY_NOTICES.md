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

## 其他现有技能与后续引入

`frontend-design`、`precision-frontend-engineering`、`lanhu-design-build` 按维护者提供的个人实现迁入。本地文件未标记其他第三方技能来源；若后续核实存在复制或实质改编，应先补充对应来源与许可，不据此宣称已穷尽历史来源。

本阶段尚未复制 `mattpocock/skills` 中的技能。该仓库当前仅是结构和选型参考；实际引入时再新增逐项记录。
