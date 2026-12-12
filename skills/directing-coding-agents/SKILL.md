# Directing Coding Agents

指挥 coding agent 写代码、改 bug、做可验证的改动。先判断能不能委派，再用 brief 写死 Outcome、Context、Constraints、Done 和汇报格式；按 mode 开工；管 context；看 diff 再 keep。偏了 steer，错了 rewind。重复纠正按 rule、skill、AGENTS.md、MCP 分层沉淀。外部工具只接需要的，成套流程再打成 plugin。多 agent 先划文件所有权和 contract，并行前写 plan，合并前做四查。终审在人。

## When to use

- 把 failing test 的 bug、机械 refactor、补测试、文档、boilerplate、codebase 调查交给 agent。
- 写 brief，或在 Ask / Plan / Debug / Multitask / 默认之间选 mode。
- 审 diff、中途 steer、方向错了 rewind。
- 拆给多个 agent，接 MCP，把重复指令写成 rule 或 skill，或打成 plugin。
- 在熟悉的 repo 上用小任务校准信任，或走完「选任务 → brief → 执行 → review → keep → 沉淀」。

**When not to use：**

- 需求未定的产品决策，或必须靠品味、隐性知识、业务判断、架构取舍才能定方向。人先定方向，或只让 agent 调研出方案，不委派实现。
- 结果无法验证。
- 高风险的生产变更或安全变更，且没有人工确认点。安全敏感又没有 review 的，不委派。
- 你还不能判断对错的仓库。先在熟悉的 repo 上做小任务。

---

## 规则

### 工作形态与标准四步

三种形态：Desktop（Agents Window，local agent，从这里开始）、CLI、Cloud agents。它原是 Cursor，`.cursor/` 配置仍可用。

标准四步：

1. 说清什么在失败、什么算通过。
2. 让 agent 读测试和代码，形成计划。
3. 改代码，跑测试。
4. 在 Changes tab 看 diff。

Review 按审 PR 的方式做：有没有意外文件；改的是 source，还是改测试凑通过。两件事先定死：动手前定义可检查的 done；keep 之前必须 review。

### 选工作

先决定什么交给 agent，再写 prompt。五问全是才委派：目标能用一句话说清、输入范围明确、产出形式明确、有验证方法、失败代价可控。

适合委派的工作同时具备：结果可描述、完成可验证、范围有界、可逆且低风险、context 拿得到。优先交重复、耗时、判断含量低的活。适合起步的具体件：带 failing test 的 bug、机械 refactor、补测试、文档、boilerplate、codebase 调查。

不委派：需求未定的产品决策；靠品味或隐性知识；要业务判断或架构取舍；高风险生产或安全变更且没有 review；结果无法验证。这类事先由人定方向，或只让 agent 调研出方案。

委派时遵守四条：一次只交一件边界清楚的事；交代 done criteria，不只交代动作；高风险留人工确认点；第一件选小而熟悉的，用来校准信任。放权顺序见「信任阶梯」。

人的工作是写 brief 和做 review。说要的结果，不把每一步打出来。每一轮用可观察证据收尾：测试、输出、diff。agent 的自述不算收尾。

Backlog 按四项打分后再挑：done 清楚、能自动验证、爆炸半径、我能 review。

### 改前先认识仓库

第一次使用选你能判断对错的熟悉 repo。顺序：确认工作区可回滚 → 只读问结构、入口、模块 → 让它启动应用，并核对它报告的地址 → 用 Files 核对结构、用 Changes 确认没有改动。新 repo 的固定开场就是三件事：解释结构、启动、报告地址。模板见「新 repo 开场」。

任何改动之前先建地图。只读探索是最便宜的一步。问清：结构与职责、入口与启动、数据流、改一处的影响面、测试在哪以及怎么跑、repo 约定。回答必须引用具体文件和函数。确认过的结构写进 `AGENTS.md`。

### AI-assisted 与 agent-first

按五维选：清晰度、规模、风险、熟悉度、验证手段。

- AI-assisted：你主导，AI 辅助。适合小而明确的改动。
- agent-first：把结果委托出去。适合范围大、但可以验证的工作。

可以混用：agent 做调查和初稿，人精修关键部分。

### Brief

好 brief 五项都有：Outcome、Context、Constraints、Done、汇报格式。给可测指标，不给形容词。写明 in scope 和 out of scope。大任务拆成小步，每步自带 done。

怎么 @ 文件、每个 agent 给多少 context，见「Context 卫生」。填空用「模板 / Brief」。

### Mode 路由

先对上 mode 再开工。模式错配是返工的主因。

- Ask：只问答。
- Plan：先出计划，等人批准。审计划比审 diff 便宜。
- Debug：原因不明时，系统化定位。
- Multitask：彼此独立的子任务并行。不改同一批文件。
- 默认：目标明确的小改动，直接做。

### 模型

默认用 Auto，按难度选模型。只有三种情况手动指定：特别难或特别关键；极简单的批量；Auto 反复表现不佳。

失败时先查 brief、context、范围。这三项没有问题，再换模型。

### Review、steer、rewind

逐文件看 diff。查三件事：意外文件、范围蔓延、改测试凑绿。

中途偏了，立刻 steer。三条说清：停什么、改成什么、其余不变。模板见「Steer」。

方向根本错了，rewind 到 checkpoint。

节奏按风险选：高风险每改一个文件停下汇报；低风险一口气做到验收。

agent 可以自审。终审在人。Review 只报真实问题，按严重度排序：正确性、边界、安全、性能、约定。每条给出位置和触发场景。模板见「Review 输出」。

新行为必须有测试。优先补边界和错误路径。跑相关的整套测试，不只跑新加的那一条。

固定的 review 清单写成 skill，一键调用。

### Spec

做 feature 时 spec 先行。顺序：Plan 对齐 → 小步实现 → 沿用仓库里已有的 pattern（brief 里指明参照实现）→ 补测试 → review 时核对是不是只做了 spec 里的事。

spec 外的顺手重构：拒绝，或单独立项。不夹进这次 diff。模板见「Spec」。

### Bug

顺序固定：先复现，后定位，再修复。

复现优先写成 failing test。假设用证据排除。修 root cause。回归测试留下来。

红旗出现任何一条，打回：改测试凑绿、在症状处打补丁、说不清病因、没有回归测试。模板见「Bug brief」。

### Context 卫生

Context 是有限预算，常驻内容每轮都在付。预算里装着：system prompt、rules、skill 描述、MCP tool definitions、历史、文件、tool 结果。无用内容越多，越容易忘、越容易跑偏。

常驻内容保持短。大文件和长日志给路径，按需读。MCP server 越多，tool definitions 占得越多，context 成本越高，也越容易选错工具。只接需要的（见下节）。

不要把资料倒进对话。用 @ 指向文件或文档，让 agent 自己读需要的部分。给得准比给得多重要。

出现下面任一情况，开新 agent：换话题、用量高、同一错误在循环、旧结论互相冲突。Handoff 只写六项：目标、已完成、关键决定、相关文件、未决问题、下一步。不搬整段旧对话，污染会一起过去。模板见「Handoff」。

### 分层

四样不混放：

| 层 | 放什么 | 不放什么 |
| --- | --- | --- |
| rule | 常驻约束。短，每轮都遵守 | 多步流程、项目地图 |
| skill | 重复出现的流程。平时只有 description 占 context | 与 rule 重复的同一条标准 |
| `AGENTS.md` | 项目事实：地图、命令、约定、禁区。短而准 | 流程步骤 |
| MCP | 仓库外的工具 | 凭据、用不上的 server |

同一条标准不要 rule 写一份、skill 再写一份。

Rule 的 scope 选最窄的一层：User / Project / Team。Project 的约束放 `.cursor/rules/*.mdc`，应用模式四选一：Always、Intelligently、Specific Files（globs）、Manually（@提及）。Project scope 同时落在根目录 `AGENTS.md`；这份文件只放项目事实，不放流程。

好 rule 三条：具体到可以判定、给出替代做法、scope 最小。写之前先查已有 rules 和 marketplace，避免互相矛盾。验证方法：故意发一条会触发它的请求，看它是拒绝还是改道。模板见「Rule」。

同一件事纠正到第二次，就沉淀。定期删掉矛盾的和过时的。新 rule、新 skill 都用触发式请求实测。

同一指令说过多次，就做成 skill。构建顺序：description 写清何时用 → 正文写步骤、约束、完成标准、常见坑 → 拿真实任务试跑 → 改触发词和细节 → 自己用顺了再分享。模板见「Skill」。

团队标准住 repo，不住聊天记录。进 repo 的 skill 必须先个人验证过，走 PR review，版本可以回滚。和它服务的代码放同一个 repo，一起演进。名字面向全队。一处维护，不留变体。

### MCP、Canvas 与组织管控

MCP 用来接 issue tracker、文档、数据库，让 agent 自己读任务信息。Prompt 里点名工具和对象。

只接这条 workflow 真正要用的 server，按需启停。先只读验证，再开放写；写权限开到最小。凭据走正规授权，不进 prompt，不进 repo。接上之后用一个小任务验证它不越界。不用的定期拆掉。

多步工作用 Canvas 跟踪状态和产物。产物写回去，不只留在 chat。并行时用 Canvas 看状态、模型和冲突。

组织统一管控模型、功能、MCP、rules、隐私。和个人偏好冲突时，policy 优先。功能不见了，先查组织设置。接入新工具、把东西分享出去、启用 cloud agent 之前，先确认组织允许。

### Plugin

判断：同一句指令重复出现 → 做成 skill。一整套工具加流程要一起发 → 打成 plugin。

Plugin 打包的是已经验证过的 skills、rules、MCP 配置。只放团队共用的部件。一次安装，版本统一，版本化发布。没有跑通过的 workflow，不打包。

### 拆分

各部分相对独立，才拆。不独立就保持一件任务。

- Pipeline：部分之间有依赖，按顺序做。
- Coordinator：统筹，并行，合并时审查。

按文件或模块划所有权，两个 agent 不改同一个文件。要动共享接口，先把 contract 写死，再并行。强依赖不硬并行。

每一部分自带完成标准和验证方法。粒度等于一个 agent 能独立交付，并且自己证明做完了。拆得更碎，协调成本会盖过收益。

### Plan 与专用 subagent

并行之前先写 plan 文件。写清：各部分、负责范围、依赖、完成标准。这份 plan 是拆分合同，也是合并时的验收对照。模板见「Plan 文件」。

专用 subagent 预先写成 `.cursor/agents/*.md`，例如 rules-reviewer。文件里固定三样：角色、检查标准、输出形式。按名字调用。Reviewer 与执行者分离，标准每次一样。检查标准沿用 Review 的严重度顺序。模板见「专用 reviewer subagent」。

### 并行与合并

Subagent 并行时，人审的是合并后的结果。

- Shared checkout：文件所有权不重叠，最后是一个 diff。
- Isolated worktrees：会碰到同一文件，或要动共享接口时，各自隔离。

启动前四件套：Git status 干净、coordinator 的 context 干净、@plan、点名要用的 skill。

合并前四查：Changes 与 plan 一致、worktrees 没有遗留、tests 和 linters 过、没有 cross-agent conflicts。四查之后再跑 rules-reviewer。Reviewer 的 first pass 不替代人审。

某一部分不达标，只重跑那一部分，不把整个任务重启。

### 信任阶梯

按表现放权，依据是测试、输出、diff。顺序：只读探索 → 小改动 → feature 切片 → 并行 / Cloud。熟悉的 repo、小任务起步。组织 policy 优先于个人放权意愿。

### 闭环

理解 codebase → spec 或 brief → 选 mode → 实现并自测 → review 验收 → 偏了 steer、错了 rewind → 沉淀。

用真实的小任务走一遍：选一件小的 → brief 里写上 done → 执行 → review diff → steer 时撤掉不该动的、只留目标改动 → 验收后 keep → 重复出现的纠正写成 rule。

沉淀时回答三问：哪条纠正变成 rule，哪个流程变成 skill，哪条事实写进 `AGENTS.md`。

---

## 模板

### Brief

```markdown
- Outcome：<一句话目标。写可测的结果，不写形容词>
- Context：<背景或复现。@入口、要改的文件、参照实现。issue / 日志：大段给路径>
- Constraints：<不改什么；沿用哪个 pattern；范围上限；in scope / out of scope>
- Done：<哪条测试，或哪段预期行为>
- 汇报：<要交回的证据：测试输出、diff、报告的地址。自述不算>
```

### Spec

```markdown
- 背景：
- 期望行为（含示例）：
- 边界与错误：
- 约束：
- 验收测试：
- 非目标：
```

### Bug brief

```markdown
- 症状：<实际> vs <期望>
- 复现步骤：<优先写成 failing test>
- 日志原文：
- 线索：
- 验收：
```

### Steer

```markdown
- 停：<立刻停掉的改动>
- 改成：<改去的方向>
- 其余不变：<这次不许跟着动的文件和行为>
```

### Review 输出

只列真实问题，按严重度排序。

```markdown
- 严重度：<正确性 / 边界 / 安全 / 性能 / 约定>
- 位置：<文件与函数>
- 触发场景：<什么输入或路径会踩中>
```

### 新 repo 开场

```markdown
工作区必须可回滚。先不要改文件。
1. 解释结构、入口、模块，引用具体文件和函数。
2. 启动应用，报告地址。
3. 停住。等我用 Files 对结构、用 Changes 确认没有改动。
```

### Handoff

```markdown
- 目标：
- 已完成：
- 关键决定：
- 相关文件：
- 未决问题：
- 下一步：
```

不附旧对话。

### Plan 文件

```markdown
- 部分：
- 负责范围：<文件或模块所有权，彼此不重叠>
- 依赖：<没有强依赖才并行>
- 完成标准与验证：
- 执行方式：<Pipeline：按顺序 / Coordinator：并行后合并>
- 隔离：<Shared checkout / Isolated worktrees>
- contract：<共享接口先写在这里，再开工>
```

### 专用 reviewer subagent

路径：`.cursor/agents/<name>.md`。按名字调用。与执行者分离。

```markdown
- 角色：<例如 rules-reviewer>
- 检查标准：<正确性、边界、安全、性能、约定。只报真实问题>
- 输出形式：<严重度、位置、触发场景>
```

### Rule

```markdown
- 陈述：<可以判定遵守或违反的一句话>
- 替代做法：<应该怎么做>
- Scope：<User / Project / Team 中最窄的一层>
- Project 约束落点：<.cursor/rules/*.mdc；模式 Always / Intelligently / Specific Files（globs）/ Manually>
- 验证：<一条会触发它的请求，以及期望的拒绝或改道>
```

### Skill

```markdown
- description：<何时用。写触发条件，不写流程正文>
- 步骤：
- 约束：
- 完成标准：
- 常见坑：
```

试跑顺序：真实任务跑一遍 → 改触发词和细节 → 自己用顺了，再经 PR 放进 repo。

---

## 清单

### 委派门

五问全是才委派：

- [ ] 目标能用一句话说清
- [ ] 输入范围明确
- [ ] 产出形式明确
- [ ] 有验证方法
- [ ] 失败代价可控

同时：

- [ ] 这一次只有一件事，done criteria 已写明
- [ ] 高风险的步骤留了人工确认点

### Backlog 打分

第一件选小而熟悉的：

- [ ] done 清楚
- [ ] 能自动验证
- [ ] 爆炸半径已估过
- [ ] 我能 review

### Context

- [ ] 常驻的 rules 和 skill 描述是短的
- [ ] 大文件和长日志给的是路径
- [ ] 用 @ 指了入口、要改的文件、参照实现
- [ ] 这个 agent 没有拿到无关 context
- [ ] 用量高、在循环犯错、或旧结论冲突时，已换新 agent；handoff 只有六项

### 单任务闭环

- [ ] 工作区能回滚
- [ ] brief 或 spec 里有 done，mode 已选定
- [ ] 逐文件看过 diff：无意外文件、无范围蔓延、没有改测试凑绿
- [ ] 验收证据是测试输出或预期行为
- [ ] 不该动的已撤，只留目标改动
- [ ] keep 之前 review 过

### Bug 红旗

四条都成立才收。有一条不成立就打回：

- [ ] 没有改测试凑绿
- [ ] 没有在症状处打补丁，修的是 root cause
- [ ] 病因说得清，假设是用证据排除的
- [ ] 回归测试还在

### 启动并行

- [ ] 各部分相对独立；强依赖没有硬并行
- [ ] 文件所有权不重叠；共享接口已有 contract
- [ ] plan 写了部分、范围、依赖、完成标准
- [ ] Git status 干净
- [ ] coordinator 的 context 干净
- [ ] 已 @plan，并点名要用的 skill
- [ ] 碰同一文件或共享接口时用 Isolated worktrees；否则用 Shared checkout

### 合并前四查

- [ ] Changes 与 plan 一致
- [ ] worktrees 无遗留
- [ ] tests 与 linters 过
- [ ] 无 cross-agent conflicts
- [ ] rules-reviewer 已跑；人还要终审
- [ ] 不达标的部分只重跑该部分

### 沉淀三问

- [ ] 哪条纠正写成 rule
- [ ] 哪个流程写成 skill
- [ ] 哪条事实写进 `AGENTS.md`

---

## 反模式

出现下面任何一条，停下来按对应改法处理。

- 用形容词当完成标准。改成可测的 Done：哪条测试、什么行为。
- 把长日志或大文件整段贴进对话。改成给路径，让 agent 按需读。
- 把整段旧对话搬进新 agent。改成六项 handoff。
- 失败了先换模型。先改 brief、context、范围；这三项没问题再换。
- 改测试把失败变成绿色，或在症状处打补丁。打回，改 source，修 root cause，留下回归测试。
- spec 外顺手重构，夹进这次 diff。拒绝，或单独立项。
- 用 agent 的自述当验收。改成看测试输出、命令输出或 diff。
- 同一条标准 rule 写一份、skill 再写一份。只留一处。
- 没查已有 rules 和 marketplace 就加 rule。先查，再写，再用触发请求验证。
- 个人还没跑顺的 skill 直接进 repo，或聊天记录里各存一份变体。先个人验证，再走 PR，一处维护。
- 凭据写进 prompt 或 repo。改走正规授权。
- MCP 一次接上一堆用不上的 server，或一上来就给写权限。只留 workflow 要的，先只读，再用小任务验证不越界。
- workflow 还没跑通就打成 plugin。先有验证过的 workflow，只打包团队共用部件，版本化发布。
- 强依赖硬并行，或多个 agent 改同一个文件。改成 Pipeline，或先定 contract 和文件所有权。
- 某一部分失败就整任务重来。只重跑那一部分。
- 把 rules-reviewer 的 first pass 当成人审。人对照 plan 和 diff 再 keep。
- 功能不见了就当故障排。先查组织设置。组织不允许的工具、分享和 cloud agent，不接。

---

## 覆盖清单

每课标明落点。

素材：`notes-grok-build.md`（Getting Started With Grok Build 12 课 + Coding Agents 7 课）、`notes-directing-agents.md`（Directing Agents 12 课）。共 31 课。

### Getting Started With Grok Build（12）

1. What is Grok Build → 「规则 / 工作形态与标准四步」
2. Find the work an agent can do → 「规则 / 选工作」「清单 / 委派门」「清单 / Backlog 打分」
3. Open a codebase you know → 「规则 / 改前先认识仓库」「模板 / 新 repo 开场」
4. AI-assisted vs agent-first → 「规则 / AI-assisted 与 agent-first」
5. Give the agent what it needs → 「规则 / Brief」「模板 / Brief」
6. Match the mode → 「规则 / Mode 路由」
7. Review, steer, rewind → 「规则 / Review、steer、rewind」「模板 / Steer」
8. Let Auto pick the model → 「规则 / 模型」「反模式」（失败先查 brief / context / 范围）
9. Set rules → 「规则 / 分层」「模板 / Rule」
10. MCP + Canvas → 「规则 / MCP、Canvas 与组织管控」
11. Organization controls → 「规则 / MCP、Canvas 与组织管控」「反模式」
12. Complete a real task → 「规则 / 闭环」「清单 / 单任务闭环」

### Coding Agents（7）

1. Working with agents → 「规则 / 选工作」（brief + review，证据收尾）「规则 / 信任阶梯」
2. Understanding your codebase → 「规则 / 改前先认识仓库」
3. Developing features → 「规则 / Spec」「模板 / Spec」
4. Finding and fixing bugs → 「规则 / Bug」「模板 / Bug brief」「清单 / Bug 红旗」
5. Reviewing and testing → 「规则 / Review、steer、rewind」「模板 / Review 输出」
6. Customizing agents → 「规则 / 分层」「清单 / 沉淀三问」
7. Putting it all together → 「规则 / 闭环」「规则 / 信任阶梯」「清单 / 沉淀三问」

### Directing Agents（12）

1. Choose the work → 「规则 / 选工作」「清单 / 委派门」
2. Check context window → 「规则 / Context 卫生」「清单 / Context」
3. Point at context → 「规则 / Context 卫生」「规则 / Brief」「模板 / Brief」
4. Start a new agent → 「规则 / Context 卫生」「模板 / Handoff」
5. Rule vs skill → 「规则 / 分层」
6. Turn repeated instruction into a skill → 「规则 / 分层」「模板 / Skill」
7. Share from the repo → 「规则 / 分层」
8. Connect only needed MCP → 「规则 / MCP、Canvas 与组织管控」
9. Package as plugin → 「规则 / Plugin」
10. Choose how to split → 「规则 / 拆分」「模板 / Plan 文件」
11. Plan + subagents → 「规则 / Plan 与专用 subagent」「模板 / Plan 文件」「模板 / 专用 reviewer subagent」
12. /multitask + review → 「规则 / 并行与合并」「清单 / 启动并行」「清单 / 合并前四查」
