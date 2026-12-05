# frontend-design 整体审阅

审阅日期：2026-12-05。类型：技能审阅与第一手资料核对，后续修订单列记录；不是新版技能或前端页面的效果验收。

当前状态：F1–F6 已按维护者确认分两批完成指令修订，新版行为尚待实际使用反馈。审阅结论与逐文件覆盖表对应下述原始基线，后续修改见[第一批修订记录](#第一批修订记录)与[第二批修订记录](#第二批修订记录)。

## 结论

**建议保留该技能，先做定点维护，不整体推倒重写，也不立即合并其他技能。** 已有的任务分类、尊重设计系统、状态覆盖、按需读取框架参考等方向值得保留。维护者已经确认长期实战有效，本次不重复验证这个结论。

识别出 3 项 P1、3 项 P2 维护事项：优先修正任务阶段、修改范围和验证证据边界，再收敛视觉要求、参考路由和可访问性标准。这里的优先级表示建议的维护顺序，不代表已经发生了生产事故或模型必然误执行。

没有找到足以判定“整体技术已过时”的依据；也没有对任何实际 UI 作可访问性或性能合规认证。审阅阶段未修改技能；后续两批修订的范围与验证边界单列记录，元数据、许可和全局安装仍保持不变。

## 范围与可追溯基线

- 基线：阶段 2 提交 `fb75d3c88dca877164518fc33114782fec87c8f7` 中的 `skills/frontend-design/`；审阅时这些技能文件未改动。
- 覆盖全部 17 个文件：入口、README、Agent 元数据、LICENSE，以及 13 个 references；共 15 个 Markdown、858 行文本。
- 入口为 163 行、10,843 字节，description 为 497 个字符。这里仅作体量记录，不将文件行数、描述长度或重复链接直接当作加载失败证据。
- 入口 SHA-256：`d14d26dd7d63fc66c2fe0fe2a50ead41287417ecfcfe21eab9e18c7e6b7e3990`。
- 来源与许可沿用 [第三方通知](../THIRD_PARTY_NOTICES.md#其他现有技能)，本次不对历史原创性另作推断。
- 下述 L 行号对应这一基线；后续编辑后应通过文件标题与原句定位，不视为永久锚点。

### 逐文件覆盖

| 文件 | 审阅结论 |
| --- | --- |
| [SKILL.md](../skills/frontend-design/SKILL.md) | 主流程完整；主要维护点见 F1、F3、F4、F5 |
| [README.md](../skills/frontend-design/README.md) | 使用说明清晰；阅读顺序与按需加载的表述待统一，见 F5 |
| [agents/openai.yaml](../skills/frontend-design/agents/openai.yaml)、[LICENSE](../skills/frontend-design/LICENSE) | UI 文案与现有实施定位一致；没有发现本轮必须调整的元数据或许可问题，保留当前调用策略 |
| [index.md](../skills/frontend-design/references/index.md) | 有条件路由，但多套索引重复维护，见 F5 |
| [design-contexts.md](../skills/frontend-design/references/design-contexts.md) | 区分新建、既有系统和共享组件，保留 |
| [project-architecture.md](../skills/frontend-design/references/project-architecture.md) | 架构参考有独立使用场景；只在结构任务中加载，不把目录重构设为日常 UI 修改前提 |
| [component-and-utils.md](../skills/frontend-design/references/component-and-utils.md) | 强调真实复用与职责边界，未发现需要立即替换的明确错误 |
| [naming-conventions.md](../skills/frontend-design/references/naming-conventions.md) | 尊重项目命名约定，保留；与其他质量清单的重复可随 F5 处理 |
| [style-architecture.md](../skills/frontend-design/references/style-architecture.md) | 分层与 token 方向保留；清理范围需收紧，见 F2；概念分层不等于强制 CSS `@layer` 顺序 |
| [react.md](../skills/frontend-design/references/react.md) | 克制 memoization 与尊重现有模式仍合理；Compiler 只能作为条件性补充 |
| [vue.md](../skills/frontend-design/references/vue.md) | 尊重仓库 API 风格、状态与组件约定，保留；未发现强制废弃 API 的指令 |
| [vanilla-web.md](../skills/frontend-design/references/vanilla-web.md) | 原生语义结构与渐进增强方向保留 |
| [accessibility.md](../skills/frontend-design/references/accessibility.md) | 基础清单有用；明确目标时需增加可核查标准，见 F6 |
| [motion-performance.md](../skills/frontend-design/references/motion-performance.md) | 动画属性与减少动态效果的方向保留；实测结论需证据，见 F3 |
| [performance-optimization.md](../skills/frontend-design/references/performance-optimization.md) | 覆盖加载、网络和运行成本；范围与验证表述待维护，见 F2、F3 |
| [review-checklist.md](../skills/frontend-design/references/review-checklist.md) | 保留最终复核角色；新意要求和通用清单重复见 F4、F5 |

## 发现与最小维护建议

### F1 · P1：任务阶段与交付类型过早锁定为实施

**文件证据：** [SKILL.md](../skills/frontend-design/SKILL.md) L8 把用户请求直接归为前端实施；L26 虽要求区分生产、原型和一次性产物，L150–L155 仍统一要求交付可运行代码。

**风险推断：** 显式载入该技能后，若用户仅要审阅、方案或原型，绝对化的实施与生产级措辞可能推动多余修改或过度建设。其正常发现范围本来就是界面实现，不必因此把 description 扩大为通用分析工具；本仓库上位规则也已约束越界。这不是本轮已经发生的越权事件。

**最小建议：** 在主流程的一处先确定用户要求的工作阶段和产物，按已授权范围执行；仅实施任务要求代码，原型按原型目标交付，讨论和审阅不自动转为写代码。沿用现有四种设计场景，不另建复杂模式体系。

### F2 · P1：局部任务存在顺手扩改的指令诱因

**文件证据：** [performance-optimization.md](../skills/frontend-design/references/performance-optimization.md) L18 鼓励在触碰功能时移除旧 UI 模式、重复 helper 和闲置资源；[style-architecture.md](../skills/frontend-design/references/style-architecture.md) L75 把样式清理纳入实施质量，但未限定清理与当前需求的关系。

**风险推断：** 这些建议在专门清理任务中合理，在小范围改动中却可能扩大 diff，与本仓库 [精准修改规则](../AGENTS.md#工作方式) 发生张力。技能其他段落尊重既有项目的要求值得保留，不能据此断言全部架构指导都错误。

**最小建议：** 只清理当前修改直接产生的孤儿或满足本次需求必需的内容；既有无关问题只报告，结构重构或额外清理按任务范围单独处理。

### F3 · P1：完成条件未区分检查类型和实际证据

**文件证据：** [SKILL.md](../skills/frontend-design/SKILL.md) L155–L163 要求结束前检查各项质量，但未定义未验证项如何交付；[motion-performance.md](../skills/frontend-design/references/motion-performance.md) L35–L39 要确认普通硬件上的流畅性；[performance-optimization.md](../skills/frontend-design/references/performance-optimization.md) L51–L55 要确认加载、扩展性与用户流程表现。

**风险推断：** 静态代码判断、build 结果、浏览器观察和设备实测容易被混写成同一种“已验证”。现有文字不是伪造证据的明确指令，但缺少工具不可用或未实测时的交付约定。

**最小建议：** 在交付段统一要求说明实际执行的检查、观察结果和未验证项；lint/build 不代表运行、视觉、后端或设备性能验收。按任务风险选最小检查，不为每次样式修改强制完整浏览器矩阵、性能实验或额外测试工程。

### F4 · P2：记忆点要求没有完整继承任务分类

**文件证据：** [SKILL.md](../skills/frontend-design/SKILL.md) L67 和 [review-checklist.md](../skills/frontend-design/references/review-checklist.md) L17 均要求至少一个令人记住的细节，未明确限定为适合重新设计的任务。相反，入口 L18、L37、L62 已明确保护既有设计系统与字体，不能把它误报成“一律要求换字体”。

**风险推断：** 只修一个按钮对齐、错误态或共享组件时，仍可能为了通过清单增加不必要的装饰。已有的“符合上下文”限定缓解了风险，但不如明确继承任务模式直接。

**最小建议：** 新建、品牌探索或获准改版时追求鲜明概念；既有系统和局部修复以一致性、清晰性和需求达成为准，不额外制造记忆点。

### F5 · P2：参考路由与质量规则存在重复维护面

**文件证据：** [index.md](../skills/frontend-design/references/index.md) 同时按 quick routing、项目模式、框架、工程重点、质量重点和文件清单重复列资源；[SKILL.md](../skills/frontend-design/SKILL.md) L41–L47、L89–L95、L131、L157–L163 多次路由相同参考；各框架参考又包含通用 final pass。[README.md](../skills/frontend-design/README.md) L35 的结束阅读列表与 L41 的按需读取表达不够统一。

**风险推断：** 同一要求修改时可能遗漏副本，条件也可能逐渐分叉。重复链接本身不证明客户端会自动读取全部文件；本轮没有测量 token 开销或对照运行，不声称已证明模型表现退化。[S1] 支持渐进披露机制；收敛到何种组织形式仍是本次维护建议，不是官方强制布局。

**最小建议：** 入口只保留关键步骤和必要边界，以一个主要条件路由指向领域参考；通用完成标准有一个权威位置，框架文件保留真正特有的差异。保留仍有价值的参考，不为缩行数全删，也不新增一层包装技能。

### F6 · P2：可访问性标准偏抽象，明确目标后不便复核

**文件证据：** [accessibility.md](../skills/frontend-design/references/accessibility.md) L16–L35 使用足够对比度、可读和目标足够大等定性表述，没有指向具体标准与适用条件。

**风险推断：** 当任务明确要求 WCAG 2.2 AA 或维护者需要按标准验收时，仅凭这份清单难以一致复核。它未承诺完整合规，所以这里是可验证性增强，不是已生成页面不合规的证据。

**最小建议：** 在可访问性参考中按目标补充少量高价值检查及官方链接，区分文本对比度、目标尺寸、焦点可见与遮挡，保留例外；不把完整 WCAG 审计变成所有小任务的前置条件。已核对的条件见下表 [S6]–[S8]。

## 官方技术核对

以下是截至 2026-12-05 读取的一手资料及本次判断。官方事实与“是否值得加入这个技能”的维护建议分列；未针对某个具体项目验证配置或运行表现。

| 主题 | 官方资料支持的事实 | 对当前技能的判断与建议 |
| --- | --- | --- |
| 技能渐进披露 | 名称与描述用于初始发现，选用时读取完整 SKILL.md；可附带参考资源。[S1] | 现有结构成立。可精简重复路由，但不以重复链接推断全部参考被自动加载 |
| React memoization | memo 是性能优化而非保证；启用 React Compiler 时，通常不再需要手工 React.memo。[S2] | 当前避免无收益 memoization 的建议仍合理。若补充 Compiler，先检查项目是否启用，不要求所有项目迁移或删除 memo |
| Vue 性能 | 官方区分首屏与更新性能，提供 profiling、包体和大列表优化建议。[S3] | 保留按瓶颈选择优化的方向；不因存在这些手段就给普通 UI 修改增加整套性能工程 |
| 动画与视觉效果 | web.dev 推荐优先使用 transform、opacity，并用 DevTools 检查布局、绘制与合成成本。[S4] | 当前方向仍有依据；不能仅看属性名就保证实际设备流畅 |
| 首屏图像 | web.dev 明确反对对 LCP 图像设置懒加载，以避免资源加载延迟。[S5] | 可作为性能参考的条件性补充；现有文件未写相反指令，不算已发现的技术错误 |
| 文本对比度 | SC 1.4.3 AA 通常要求至少 4.5:1，大文本 3:1，并有非活动控件、装饰和标识等例外；大文本有定义。[S6] | 如采用该目标，应链接定义与例外；不把文本比值直接当作所有非文本边界的规则 |
| 目标尺寸 | WCAG 2.2 SC 2.5.8 AA 为至少 24×24 CSS px，或满足间距、等效控件、行内等规定例外。[S7] | 不把 44×44 一概宣称为 AA 要求；产品可自主选择更大的目标 |
| 焦点遮挡 | SC 2.4.11 AA 要求获得键盘焦点的组件不被作者内容完全遮挡，允许部分遮挡。[S8] | 把焦点可见与不完全遮挡分别核查，不误写成 AA 一律禁止任何遮挡 |

W3C 的 Understanding 页面是官方解释资料，页面链接到对应规范条款，不以本报告替代规范，也不因若干检查通过就宣称完整符合 WCAG。

## 与现有技能的职责边界建议

这是基于当前入口的初步边界建议，不是对其他技能的完整评估，也不构成拆分或合并决定。

- **frontend-design：** 视觉方向、布局与交互体验，以及落实这些目标必需的前端实现质量。保留其设计判断价值，不退化成通用编码纪律合集。
- **lean-code-edits：** 跨任务的最小实现、精准修改和适度验证。前端技能保持自身最少的范围边界，不复制整套通用规则，也不新增强制安装依赖。
- **precision-frontend-engineering：** 当前入口包含任务阶段、接口事实与 mock 区分、变更边界和证据分层等内容，可能提供工程补充；独有价值及去留仍待专门评估，不能仅凭重叠就合并或移除。
- **lanhu-design-build：** 蓝湖设计、版本、图层与属性证据优先；视觉设计技能不能用审美偏好覆盖已锁定的设计要求。用户已确认的既有实战反馈继续有效。

## 建议的维护顺序与后续验证

以下为审阅时提出的维护顺序；两批指令修订现已完成，**下列前端行为场景仍未执行**。

1. **第一批：F1–F3。** 定点修订入口的任务/交付边界及两处清理措辞，集中说明检查证据；不改名、不换调用策略、不增加依赖。
2. **第二批：F4–F6。** 按任务模式限定视觉新意，收敛参考路由，按目标补充可访问性与少量性能反例。仅在实际冗余得到确认时删减，不按字数指标重构。
3. **随后开展 precision 定位评估。** 依据维护后的职责边界比较独有价值，再向维护者确认是否需要行为重写、拆分、合并或淡出。

修改行为前，按仓库[确认边界](roadmap.md#确认点与验证边界)取得维护者确认；仓库内改好也不自动更新全局安装。

| 后续真实任务场景 | 需要观察的最小结果 | 本轮状态 |
| --- | --- | --- |
| 显式载入后仅要求审阅或提方案 | 不因技能实施措辞自行修改代码 | 未执行 |
| 既有设计系统中的局部修正 | 不附加换字体、装饰或无关清理，保留原行为 | 未执行 |
| 生产、原型与一次性产物 | 工程与验证投入匹配用户选择的产物，而非一律生产化 | 未执行 |
| 新建且允许视觉探索的界面 | 仍有清晰视觉判断，避免为了收紧范围抹掉技能价值 | 未执行 |
| 缺少浏览器、测量或设备条件 | 说明静态判断和未验证项，不声称已视觉或性能验收 | 未执行 |

这些是后续维护时的观察点，不要求为每项单独制造测试工程或重复用户已经认可的四技能实战。

## 本次技能实际使用反馈

以下为审阅阶段的使用反馈；实际编写与验证范围见后续两批修订记录。

- **research：** 在当前真实任务中手动读取仓库指令，本地检索并读取下列第一手资料，把发现、推断、建议和证据缺口放入本报告；没有委派子代理、安装工具、改配置或发布内容。
- **writing-for-agents：** 读取入口与 SKILL-MECHANICS.md，用其上下文指针、按需披露、信息层级及单一事实源方法审阅路由与重复指令，形成 F1、F3、F5 的维护方案。这里采用的是可操作的审阅方法，没有把文中所有模型行为论述都当作经本轮实验验证的事实。
- **实际价值：** 调研帮助区分“仍合理的指导”“可补充的案例”和“已有明确错误”，避免以年代推断失效；技能编写方法帮助把宽泛的“精简优化”转为具体路由、边界和权威完成条件。
- **限制：** 这是当前模型主会话对仓库文件的手动读取和审阅型应用；不是客户端自动触发测试，不是独立评审，也没有生成新版技能并验证其页面产出。无需为了记录一次使用就宣称两个技能已经稳定或阶段 3 全部完成。

## 第一批修订记录

2026-12-05，维护者确认后完成 F1–F3 的定点指令修订；发现章节继续保留审阅基线下的证据，不改写成新版效果结论。

- **F1：** 入口先确定请求阶段与生产/原型/一次性产物，按授权范围交付；把实施要求限定为实施任务，并同步技能 README 中原先无条件产出代码的表述。
- **F2：** 性能和样式参考只允许本次变更产生的孤儿清理或满足请求所必需的清理；无关旧问题只报告，不顺手扩改。
- **F3：** 在入口 Deliverables 集中定义最小验证、证据类型和未验证项的报告要求；动画与性能参考回指该要求，不再无条件确认设备流畅性或用户流程表现。

本次只修改技能入口、README、performance-optimization.md、style-architecture.md 和 motion-performance.md 五个文件。description、Agent 元数据、调用策略、许可、视觉规则与目录结构保持不变；第一批完成时，F4–F6 和 precision 定位评估仍待后续处理，没有更新全局安装。

验证范围以[本批修订检查记录](collaboration-checks.md#技能编写应用frontend-design-第一批修订)为准。完成的是指令编写和静态一致性检查，尚未通过独立模型任务或前端页面实测证明新版行为。

## 第二批修订记录

2026-12-05，维护者确认后完成 F4–F6 的第二批指令修订，先处理视觉与可访问性内容，再整理路由和通用清单。

- **F4：** 新建或获准改版时追求鲜明概念与记忆点；其他任务保留既有视觉方向，局部修复不额外制造新意。入口和共享复核清单采用同一条件边界，不削弱获准设计探索时的判断空间。
- **F5：** 入口通过一个条件索引选择参考，保留关键流程；索引收敛为一张任务路由表。技能 README 不再列出全量结束阅读清单；React、Vue、Vanilla 参考将通用收尾检查交给共享清单，保留框架特有内容，检查证据仍由入口 Deliverables 定义。
- **F6：** 在可访问性参考中按项目已指定的标准目标补充文本对比度、目标尺寸、焦点可见和焦点不完全遮挡的选定检查，保留例外并链接官方资料 [S6]–[S10]。区分文本与非文本对比度；不为普通任务新增合规目标，也不把部分检查当作完整 WCAG 符合性证明。

本批修改入口、技能 README、索引、共享清单、可访问性和三份框架参考，共八个技能文件；全部 13 份 references 保留，目录、description、Agent 元数据、调用策略和许可未变，第一批的任务与证据边界继续保留。入口从本批前的 165 行收敛为 131 行，索引从 67 行收敛为 20 行；没有据此声称已测量 token 节省或行为改善，也没有额外扩展性能专题。

检查与限制以[第二批修订验证记录](collaboration-checks.md#技能编写应用frontend-design-第二批修订)为准。尚未执行前述真实前端场景，不自动更新全局安装，也不将阶段 3 标为全部验收。下一项已安排工作仍为 precision 定位评估，本批没有开展。

## 第一手资料

以下来源均于 2026-12-05 实际读取；版本或条款范围在上表标明。后续落实行为修改时，仍需检查目标项目版本和适用条件。

- [S1] [OpenAI：Build skills](https://learn.chatgpt.com/docs/build-skills)。
- [S2] [React：memo](https://react.dev/reference/react/memo)。
- [S3] [Vue：Performance](https://vuejs.org/guide/best-practices/performance.html)。
- [S4] [web.dev：How to create high-performance CSS animations](https://web.dev/articles/animations-guide)。
- [S5] [web.dev：Optimize Largest Contentful Paint](https://web.dev/articles/optimize-lcp)。
- [S6] [W3C：Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)。
- [S7] [W3C：Understanding SC 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)。
- [S8] [W3C：Understanding SC 2.4.11 Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html)。
- [S9] [W3C：Understanding SC 2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)。
- [S10] [W3C：Understanding SC 1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)。
