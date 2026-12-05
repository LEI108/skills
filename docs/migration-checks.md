# 阶段 2：迁移与验证记录

日期：2026-12-05。当前结论：阶段 2 的技能迁移与本阶段验证已完成。结构检查及原生技能发现通过，维护者已确认四个技能均经实战使用并有效；现有全局安装按维护者决定保持不变，不将安装更新作为迁移验收前提。

## 迁移范围

从维护者已有的本地技能目录迁入 36 个文件，不包括 Agent 内置的 `.system` 技能。既有本地目录无独立 Git 版本，本次以源文件 SHA-256 比对保存行为边界，不虚构来源 commit。

| 技能 | 处理 |
| --- | --- |
| [lean-code-edits](../skills/lean-code-edits/SKILL.md) | 将原 `skills/SKILL.md`、`skills/AGENTS.md` 上移到技能根目录，保留 `agents/` 与 README |
| [frontend-design](../skills/frontend-design/SKILL.md) | 保留入口、元数据及 13 份 references |
| [precision-frontend-engineering](../skills/precision-frontend-engineering/SKILL.md) | 保留入口、元数据、5 份 references 和交接模板 |
| [lanhu-design-build](../skills/lanhu-design-build/SKILL.md) | 保留入口、元数据及 5 份 references，明确 MCP 是外部前提 |

迁移必需的文档调整：

- 删除 15 处指向不存在中文镜像的链接，不补造译文；原有英文说明保持不变。
- 移除蓝湖数据大屏参考中的两处公司项目绝对路径及依赖这些路径的措辞，保留通用指导和“复查目标项目”的要求。
- 给每个技能携带 LICENSE，保证单独复制时有许可条款；第三方来源见 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。

四个 `SKILL.md`、四个 `agents/openai.yaml` 及 `lean-code-edits/AGENTS.md` 与迁移源逐字节一致。没有合并技能、变更名称、翻译正文或改变隐式调用策略。

入口 SHA-256，均与迁移源一致：

| 技能 | SHA-256 |
| --- | --- |
| `lean-code-edits` | `b881606bddaefba493c0dbf8fb9cce51969bb4d3cdf30982e842eefff3437392` |
| `frontend-design` | `d14d26dd7d63fc66c2fe0fe2a50ead41287417ecfcfe21eab9e18c7e6b7e3990` |
| `precision-frontend-engineering` | `3128cdaa73823bfe854eb82c320cb881353725d8c58c12024549c0acde55adc9` |
| `lanhu-design-build` | `4a321634b083c322c5967539e8505f27f510c7e95b231a2770feda63a6f50a3b` |

## 已执行的结构检查

- UTF-8 可解码，四个技能名称与目录相符且不重复。
- Markdown 的本地文件、标题引用和技能内必要资源完整。
- 扫描明确的私钥、常见令牌及赋值式凭据标记；未发现命中。这不是全面安全审计。
- 技能内没有依赖维护者机器的绝对路径，外部蓝湖服务仍需另行配置。
- 迁移前后 36 个原始源文件的哈希未变化，未修改或覆盖真实全局安装。

## 已执行的隔离装载与发现

环境：Windows PowerShell、Node.js `v26.14.0`、本机已安装的 Codex CLI `0.160.1`。没有安装额外工具或依赖。

方法：

1. 在操作系统临时目录创建独立工作区与独立用户目录。
2. 将四个完整技能目录复制到临时工作区的 `.agents/skills/`，逐文件核对与仓库一致。
3. 对测试子进程单独设置 `CODEX_HOME`、`HOME`、`USERPROFILE`，不改当前用户环境或客户端配置。
4. 启动现有客户端的本地 app-server，通过 `initialize` 和 `skills/list`（指定临时工作区、`forceReload: true`）读取元数据；不发送模型任务。
5. 断言每个名称恰好出现一次、入口来自测试目录、scope 为 `repo`、状态为 enabled、description 与仓库一致、UI 元数据被正确读取；本次读取无技能加载错误。
6. 检查结束后关闭测试服务，临时产物不进入仓库。

四个技能均通过以上检查。它证明此客户端能解析和发现复制式装载的技能，不证明模型会正确选择或执行技能。

系统提供的 `quick_validate.py` 未运行：本机没有可用 Python。此次 frontmatter 与 Agent YAML 读取由实际 Codex 客户端验证，未为运行校验器另装 Python 或 YAML 依赖。

## 维护者确认的既有实战验证

2026-12-05，维护者先后确认四个技能均经过实战使用，能够发挥效果：

| 技能 | 维护者确认的使用情况 |
| --- | --- |
| `lean-code-edits` | 日常使用最频繁，解决核心痛点，已是基本稳定定型的核心主力技能 |
| `frontend-design` | 已长期稳定使用；制作较早，后续希望安排整体审阅和维护评估 |
| `precision-frontend-engineering` | 经常触发且有效，但内容仍处于雏形阶段，后续定位与组织方式待评估 |
| `lanhu-design-build` | 搭配蓝湖 MCP 已完成多轮日常实战，流程能走通、效果可接受 |

配套 MCP 项目见 [README 的技能目录](../README.md#技能目录)；它是外部运行依赖，不是本次迁入技能内容的上游来源。

以上是维护者既有实战反馈，不是本轮重新执行的受控行为测试。本轮未调用蓝湖 MCP，也未重新执行设计还原；既有实战的具体任务、客户端版本及蓝湖 MCP commit、设计版本未记录，不推断这些细节或逐项验收结果。

后续如修改技能行为或外部依赖契约，再针对变化安排必要回归，不把已确认工作流的重复实战作为本次迁移的前置条件。两个前端技能的审阅与定位评估另列为[现有技能维护支线](roadmap.md#现有技能维护支线)，不把待维护或待定位误记为未验证有效。

## 尚未完成的验证

- Git 安装器、npm 技能同步、插件分发、升级和移除；不声称这些渠道已经支持。
- 其他客户端或 Codex 版本，不由本次检查推断兼容。

## 全局安装安排（已确认）

2026-12-05，维护者确认：先保持现有全局安装不动，待仓库后续建设维护完成、实际需要更新时再更新；不绑定阶段 4 或其他预设里程碑。

本轮未修改全局安装，不向真实客户端的技能发现目录再加入一份同名副本；后续维护统一在仓库进行，不把全局副本作为另一份维护源。未来确需更新时，再单独制定并确认更新、备份与回滚安排，本次确认不代表授权自动更新安装。

本阶段完成不代表版本已发布；尚未创建 `v0.1.0` 标签或 Release。安装与分发验证留待后续阶段，提交、推送及发布均需相应的明确授权。
