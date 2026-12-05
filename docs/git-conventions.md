# Git 提交与版本约定

本规范参考 LeiVerse 的 `docs/git-conventions.md`，保留清晰提交、聚焦变更和可追溯发布的原则，按技能仓库调整范围与示例。

## 提交格式

采用 Conventional Commits：

```text
<type>(<scope>)!: <summary>
```

- `type` 必填，`scope` 可选，均使用小写英文。
- 摘要优先使用英文，简短说明结果，不以句号结尾。
- 一个提交围绕一个目的；需要解释原因、来源或影响时补充正文。
- `!` 或 `BREAKING CHANGE:` footer 用于明确不兼容变化。

| 类型 | 本仓库中的用途 |
| --- | --- |
| `feat` | 新增技能，或增加技能能力 |
| `fix` | 修复触发、指令、引用、依赖或输出问题 |
| `docs` | 仅改变面向人的说明，不改变技能行为 |
| `refactor` | 重组实现或资源，不改变预期行为 |
| `test` | 改变验证用例或验证辅助内容 |
| `build` | 修改依赖、安装或打包方式 |
| `ci` | 修改 CI 或发布工作流 |
| `chore` | 不属于上述类型的维护工作 |
| `revert` | 撤销既有变更 |

`SKILL.md` 是产品行为，不能因为文件是 Markdown 就一律使用 `docs`。仅修正不影响行为的文字错误可以使用 `docs`；改变触发范围、授权边界或产出约定应使用 `feat` 或 `fix`。

## Scope 与示例

影响单个技能时优先使用完整技能名；仓库级变更可使用 `repo`、`deps`、`release`，也可以省略 scope，不维护多余的 scope 注册表。

以下包含未来技能的用法示例，不表示它们已经入库：

```text
feat(lean-code-edits): add initial skill
fix(lean-code-edits): correct reference path
feat(handoff): add conversation handoff skill
docs: define repository maintenance conventions
build: configure package contents
ci: validate skill metadata
chore(release): prepare version 0.1.0
```

不兼容变化应解释影响和迁移方式，例如：

```text
feat(handoff)!: change the handoff output contract

BREAKING CHANGE: consumers must use the new output fields described in the migration notes.
```

## 分支与 PR

- 小型个人维护可以直接提交；技能行为、安装和发布方式等重要变更优先使用短期分支与 PR。
- PR 标题使用相同提交格式，保持一次变更集中解决一个问题。
- PR 描述至少说明：变化、验证及其边界、风险；引入第三方内容时补充来源和许可核对结果。
- 本仓库暂不强制 merge commit 或 squash 策略，也不要求每个文档修正都创建 PR。
- 不对他人依赖的共享分支擅自 rebase，不自动执行历史重写、强制推送或删除。
- Agent 未收到相应明确请求时，不自行提交、推送或创建 PR。

## 版本与发布

使用仓库级统一版本，不为每个技能单独发布一个包。Git 标签使用 `v0.1.0` 形式，包元数据使用 `0.1.0` 形式。

早期使用 `0.y.z`。路线图中的版本号是拟定里程碑，不代表已经存在版本或标签。

- `PATCH`：兼容性修复、说明修正等小型改进。
- `MINOR`：兼容的新能力；早期 `0.y.z` 中的不兼容调整也提升 MINOR，并写明迁移影响。
- `1.0.0`：名称、安装方式、依赖和输出约定具备稳定承诺后再考虑。
- `1.0.0` 之后，公开约定的不兼容变化提升 MAJOR。

技能的公开约定包括名称、明确承诺的触发范围、工具或服务前提、安装方式及输出约定；不只是文件路径。

发布前记录新增、修复、不兼容变化和第三方来源变化。规律发布后再评估 Changesets 等工具，不提前建设空的发布流水线。

目前这些是文档约定，尚未配置 commitlint、Git hooks、自动版本或发布工作流。

## 参考

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [Semantic Versioning 2.0.0](https://semver.org/)
