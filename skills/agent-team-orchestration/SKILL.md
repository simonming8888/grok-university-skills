# Agent Team Orchestration

用于组建、编排、授权并长期运维多 Bot 协作团队的操作手册：以 Chief of Staff（primary Bot）为统一调度入口，按工作流拆分专才（specialist）Bot，通过四段式简报、审批边界、skill 沉淀、静默 routine 与每周审计实现可控放权。

## When to use

- 从零搭建第一个 primary Bot（Chief of Staff）并接入邮箱、日历、文档、CRM 等工作应用时。
- 工作流高频重复且具备独立上下文、工具、语气或权限边界，需要判断是否拆出 focused / specialist Bot 并写入团队 roster 时。
- 为新任务编写 Bot 简报、任务简报，或将已跑通的流程固化为 skill 与定时/事件触发 routine 时。
- 需要划定 `Allow` 与 `Always Ask` 审批边界、配置无集成应用的 cloud computer 浏览器操作、或对现有 Bots / routines / 记忆规则做测试与每周审计时。
- 缺 marketplace connector、要压低 routine 的触发频率，或判断一场演示里的多 bot 编制该不该第一天就拆开时。

**When not to use：**
- 一次性杂事或单次临时问答：直接留在 primary Bot 的单个 thread 中处理，不要新建 specialist Bot 或沉淀为 skill。
- 团队已有现成可用的 Team Bot：先看现成再自建，不要重复创建。
- 涉及输入密码、2FA、验证码登录或购买/签署等人工独占动作：必须由人亲自输入（Take control），不可交给 Bot 代输或绕过。
- 工作流尚未在真实任务中成功跑通 2 次，或尚未先连好每天使用的日常工具：不要急于拆出 focused Bot、存为 skill 或开启无人监督的 routine。

---

## 1. 团队架构与 Roster 规则

### 1.1 起步与扩张原则
- **从 `CoS + 1 specialist` 起步**：装好第一个 Bot 并设为 `primary`（首席协调者 / Chief of Staff），用 `grok.com/bot` 选择平台并使用工作邮箱/SSO 登录，pin 置顶；用 2–3 句话写明你的角色、负责范围与优先接手事项，再配合 1 个最核心的 specialist Bot 起步。
- **CoS 是 front door，不是 bottleneck**：`routing`（任务路由）、跨源汇总、组队与维护团队 `roster` 归 CoS（primary Bot）；明确归属某个 specialist 的任务直接发给对应 specialist，不经 CoS 逐条转手。
- **一 Bot 一角色，小 roster 无重叠**：保持 `primary + 少量 specialist` 的精简阵容，职责互不重叠。跨 Bot 交接通过消息与共享文件完成，不靠口头转述。
- **Team Bot 与 thread 原则**：`一事项一 thread`，不要 `一任务一 Bot`；需要新建 Team Bot 前先查看团队现成 Bot，确认可用模板后再决定自建。
- **演示编制不是第一天的编制**：上面的 `CoS + 1` 是已经有第二个岗位之后的起步。客服演示里的 build / reply / alert / tune 四个 bot，是范围变大或必须同时跑起来之后再拆的形态。第一天这一个 bot 就是 primary，名字可以普通，先教会一条 workflow，不是把 CoS 也省掉。来源：`grok-bot-for-customer-support`（2026-12-12）。
- **岗位记忆不随任务搬家**：专才 bot 记住的是这个岗位的偏好。把这件事交给没有该记忆的 bot，产出会变差。讲义例子：幻灯片放到没有设计系统记忆的 bot 里做，比在 slides bot 里差。一次性杂事仍由 CoS 收，并决定交给哪个 bot。讲义称可以用 group chat 让多个 bot 做同一个项目；跨 bot 交接仍以消息和共享文件为准。来源：`grok-bot-for-gtm-from-prospecting-to-customer-calls`（2026-12-12）。

### 1.2 何时拆出 Focused / Specialist Bot
拆 bot 之前先问「如果雇人，第一个岗位是谁」。常见答案是负责 email、Slack、calendar 的助理，之后才是 release、QA、支持分诊、客户跟进。一个岗位不是一条一次性 prompt。来源：`grok-bot-for-enterprise-teams`（2026-12-12）。

仅当某类工作流同时满足以下判断条件时，才新增 focused Bot（避免过早碎片化）：
1. 重复出现，已长成独立职责。
2. 拥有独立的上下文、专属工具、特定语气或权限边界。
3. 任务量大，值得为其维护专职记忆（memory）。
4. 新增前必须写明：**现有 Bot（含 CoS）为何无法承担该工作**。

> 一次性杂事留在 primary Bot；尚未满足上述条件的流程继续用 thread 承接。

### 1.3 Roster 清单与可见性
- 维护一份 `roster` skill 并分发给全体 Bot，确保每个 Bot 都清楚团队分工、各自负责边界与交接去向，定期修剪冗余成员。

### 1.4 移动端与桌面端协作分工
- **手机端 / 语音**：用于查看状态、执行审批、临时改向与语音派活。
- **桌面端**：用于初始连接应用、编写复杂简报、配置权限/routine 与深度调试。

---

## 2. 简报模板（Bot 简报与任务简报）

### 2.1 Bot Standing Brief 四段模板
每个 Bot（尤其是 focused / specialist Bot）必须具备完整的四段式 standing brief，并连接其专属工具：

```markdown
- Name: <Bot 名称，清晰体现唯一角色>
- Job: <一句话定义核心职责与服务对象>
- Description:
  - Owns: <独立负责的工作流与决策范围>
  - Reads: <允许读取的数据源、频道、文档或应用>
  - Returns: <交付物形式、落点位置与回报对象>
- Never:
  - <明确禁止越界的动作，必须把 Always Ask 审批边界写入 Never>
  - <未授权不得擅自外发、修改核心记录或猜测填补缺失信息>
```

> `Never` 是最常被跳过但最关键的一段；所有审批红线和禁区必须显式写入 `Never`。

### 2.2 任务简报四件套模板
每次给 Bot 下达真实任务，均须包含四要素，并附具体来源、checkpoint 与验收标准：

```markdown
- Outcome: <这次任务要达成什么明确结果>
- Sources:
  - <具体链接 / 文件路径 / 频道 / 时间范围>
  - <权限标注：只读 或 可写>
  - <好产出的参考例子（如有）>
- Constraints:
  - <格式、语气、长度、时间窗口、禁止事项与 checkpoint 停顿点>
  - <访问受阻或缺少权限时：立即停下并报告卡点，禁止猜测编造>
- Deliverable:
  - <具体交付物形态、存放位置与验收方式>
```

- **大批量要写明并行**：讲义称 agent 有时会逐条做。条目多时在 Constraints 里写明并行（该场例子是同一份 deck 的每一页同时做），不要默认它会自己并行。来源：`grok-bot-for-gtm-from-prospecting-to-customer-calls`（2026-12-12）。

### 2.3 首任务与复杂流程示范规范
- **首任务选型四标准**：真实存在且正在等你处理、未来会重复发生、不必对外发送也有价值（`read-and-prepare` 类）、结果可逐项核查。
- **首任务验收**：像审新人第一份作品一样对照原始来源核查——逐条检查来源链接是否真实支持结论、是否误用了过期页面，并将所有纠正沉淀为长期规则。
- **Teach a task**：遇到难以用文字说清的步骤或界面操作，直接用 `Teach a task` 示范一次，再交给 Bot 复现。
- **收件箱的首任务是草稿不是摘要**：从已连接工具补齐上下文，把可编辑回复放进邮件 Drafts，不要只交一份未读摘要。来源：`grok-bot-for-enterprise-teams`（2026-12-12）。
- **示范可以存成可适应的 routine 或 skill**：屏幕录制教的是流程，不依赖脆弱选择器，界面变了仍能接着跑；同一做法重复出现后再挂到日程（讲义例子：工作日查票价）。在 bot 自己的电脑上示范一遍，保存为 skill。来源：`grok-bot-for-enterprise-teams`、`grok-bot-for-gtm-from-prospecting-to-customer-calls`（2026-12-12）。

---

## 3. 记忆、Standing Preferences 与 Skill 生命周期

### 3.1 Standing Preferences（长期规则）
- **不要把纠正只留在长对话里**：长聊天中的旧消息会被淡忘，必须把格式、语气、来源优先级、筛选标准、升级条件等纠正写入规则或记忆文件。
- **二次纠正即写入**：同一纠正出现第二次时，立刻固化为 standing preference。
- **规则编写标准**：简短、可执行、彼此无矛盾，且明确标注**作用域**（适用哪些 Bot / 场景）。
- **Style Profile 生成**：让 Bot 以你的名义起草邮件前，先让它扫描约 **20 封过往客户邮件**，提炼并保存你的 `style profile`。
- **可审计性**：随时可让 Bot 列出其当前生效的 memory、skills 与规则清单，对照排查冲突与遗漏。

### 3.2 Skill 生命周期（从跑通到上线）
1. **真实跑通**：在真实任务中人工带跑并验收。
2. **成功 2 次存 skill**：同一工作流连续成功跑通 **2 次** 后，再沉淀为 skill。
3. **保存前查重**：入库前检查现有 skills，决定**保留、合并或替换**，杜绝重复 skill。
4. **Skill 必备结构**：包含名称、`when to use`、输入、步骤、产出格式、例子、边界、审批点。
5. **上线前测试（含 edge case）**：使用 **2–3 个测试案例（必须包含 edge case）** 监督运行，补齐 checkpoint 与规则，全部通过后再启用或分享；后续每次修改 skill 后都要做回归测试。
6. **纠正即更新**：日后运行中只要发生人工纠正，同步修订对应 skill。
7. **保存后问 bot 怎么改**：workflow 存成 skill 之后，问它还有什么值得自动化，以及这个 skill 该怎么改。来源：`grok-bot-for-gtm-from-prospecting-to-customer-calls`（2026-12-12）。

### 3.3 分享 Bot 与版本维护
- 分享给团队前先做**去个人化**处理（剥离个人账号、私密路径与个人偏好）。
- 写清角色定义、输入、产出、所需应用与权限范围、关联 routines 与审批边界。
- 必须经过完整测试后再分享，并由**分享者负责后续版本维护**。
- **先导入再自建**：别的部门已有 shared bot 时先导入，不要重做一份。讲义例子：采购或 IT 导入一个标记闲置席位和许可证花费的 bot（示例名 Hagglebot）。来源：`grok-bot-for-enterprise-teams`（2026-12-12）。

---

## 4. Routine 规格（定时与事件触发）

### 4.1 Routine 完整规格模板
```markdown
- Name: <Routine 名称>
- Trigger: <定时表达式 + 明确时区 / 或事件触发条件（如新邮件、分诊队列变动）>
- Input: <读取的数据源与筛选条件>
- Skill: <调用的 skill 名称>
- Destination（落点）: <结果写入哪里、通知谁>
- Silent Condition（静默条件）: <无异常/无待办时不发消息，只在需要人处理时出声>
- Failure Behavior（失败行为）: <失败时如何告警、记录及停止，避免静默吞错或无限重试>
- Deduplication（去重键）: <防止同一事件/周期重复执行与重复打扰的唯一键>
```

### 4.2 Routine 运行规则
- **静默优先**：routine 必须设计成静默模式，只在确实需要人介入或处理时出声，防止消息刷屏。
- **支持事件触发**：除定时外，可用于分诊（triage）、自动登记与定向通知。
- **先监督后放手**：新 routine 上线初期先人工监督运行几次，确认落点、去重与静默条件稳定后再完全放手。
- **频率本身是预算**：单条 routine 全天每 15 分钟一次 = 96 次/天（24×60/15）。讲义说这种检查「一天数百次」，没有说明是不是把多条加总；单条可核对的次数是 96，不要照抄「数百」。密轮询会让人不再读，token 仍在烧。先让 bot 复查花费再降频。该讲者把收件箱扫描改成一天两次，这是她的结果，不是默认频率。来源：`grok-bot-for-gtm-from-prospecting-to-customer-calls`（2026-12-12）。
- **用已有 bot 收噪声，不为此再加一层**：多名 specialist 已经在做每日检查时，升其中一个做 director，平时只发一份摘要（讲义例子是周一 digest），紧急故障才打断。来源：`grok-bot-for-enterprise-teams`（2026-12-12）。

---

## 5. 工具连接、审批矩阵与安全控制

### 5.1 Connected Apps 与浏览器降级路径
- **先连高频日常工具**：优先连接每天使用的 email / calendar / chat / docs / CRM / 项目工具，再要求 Bot 执行跨源任务。
- **逐个确认权限**：每个连接都要核对登录账号与授权范围；遵循**先只读/草稿、后逐步开放写入**，不再使用的连接及时断开，并定期复核授权。
- **无集成走 Cloud Computer 浏览器**：当目标系统没有结构化 connected app 集成时，明确给出网址与操作目标，由 Bot 在 cloud computer 浏览器执行；登录、密码、2FA 与验证码必须由人接管输入（`Take control`），最终提交前设 approval，遇到阻断直接报告卡点，严禁硬闯或猜测。
- **缺 connector 时可以自建，而不是干等厂商**：marketplace 已有连接器就先连（讲义举例 Plain、Zendesk、Intercom、Slack、Notion）。没有连接器时，可以让 Grok Bot 起一个 cloud agent 把连接器做出来。自建不放宽第 5.3 节的凭据规则。讲义没有给出「自建连接器」和「浏览器代操作」的选择标准，浏览器路径仍按上一条。来源：`grok-bot-for-customer-support`（2026-12-12）。
- **缺权限是 bot 最常见的抱怨**：先问它这个岗位还缺什么，再按你给新同事的权限授给它。没有 plugin 时，让它在自己的电脑上打开登录页，由人亲自登录。来源：`grok-bot-for-gtm-from-prospecting-to-customer-calls`（2026-12-12）。
- **同一用户的 Grok Bot 共用一台 cloud VM**：每个 bot 一个桌面窗口，任务可以并行，文件和已登录会话在这台 VM 上复用。写代码的 cloud agent 是另一条规则（一 agent 一台 VM + fresh checkout），见 `agent-automation-governance`。推论（讲义没写，产品有没有另做会话隔离还没核实）：登录态共用时，权限隔离不能只靠桌面窗口。来源：`grok-bot-for-enterprise-teams`（2026-12-12）。

### 5.2 审批矩阵（Allow vs Always Ask）

| 类别 | 动作范围 | 规则与前提 |
| :--- | :--- | :--- |
| **Allow（默认放行）** | 只读查询、信息搜索、生成内部草稿、内部整理与登记 | 仍需有明确作用域与来源约束，禁止脱离授权范围写入外部系统 |
| **Always Ask（必须审批）** | `send`（对外发送）、`publish`（公开发布）、`buy` / `spend`（购买与花钱）、`delete`（删除）、`sign`（签署）、对外发帖、写 CRM、跑命令（run commands） | 同步写入所有 Bot 的 `Never` 与规则；使用测试消息验证草稿/审批卡片可正常弹出；**Team Managed 规则优先于个人规则** |

### 5.3 逐次放权与凭据安全
- **严禁 blanket allow**：先严后宽；初期全部人工审批，运行稳定后**每次只放宽一类动作**，放宽后仍保留定期抽查。
- **凭据铁律**：密码与 2FA 永远由人亲自输入（Take control），凭据存入 Vault / 1Password 等密码库，**绝对禁止把密码或验证码贴进聊天记录**。

---

## 6. 审计与修剪节奏

每周固定执行一次全量审计，保持团队精简、无冲突、可信赖：

- [ ] **审查 Bots 与 Routines**：暂停或删除连续失败、长期无实际产出或功能重复的 Bot 与 routine。
- [ ] **修剪规则与记忆**：检查 standing preferences 与 memory，删除互相矛盾、已过期或不再适用的规则；核查是否有未沉淀的重复纠正。
- [ ] **复核 Connected Apps**：确认所有应用账号正确、权限遵循最小权限原则，断开闲置连接。
- [ ] **检查 Roster 与 Skills**：确认无职责重叠，新增或改动过的 skill 已通过含 edge case 的回归测试。
- [ ] **压 routine 频率**：对照「4.2」核算触发次数；人不读就降频。

---

## 7. 反模式（Anti-patterns）

- **Bot 职责重叠**：多个 specialist 管同一件事，或未说明现有 Bot 为何做不了就盲目扩编。
- **一 Bot 包打天下 / 过早碎片化**：把所有专才活全塞给 primary Bot，或者把一次性杂事单独拆成一个新 Bot（一任务一 Bot）。
- **只纠正不沉淀**：在长对话里反复口头纠正同一问题，却不写入 standing preferences 或更新 skill。
- **首任务直接对外发送**：未经过 `read-and-prepare` 核查来源与测试草稿卡，就让新 Bot 对外发信或发布内容。
- **Routine 刷屏**：未配置静默条件与去重键，每次轮询无论有事无事都发通知。
- **Blanket Allow**：图省事一次性放开全部写入、发信、写 CRM 或执行命令权限。
- **只建不审**：上线后不做每周审计，任由失效 routine、过期规则和闲置工具连接堆积。
- **访问受阻猜测填补 / 聊天贴密码**：来源打不开时不报告卡点而是靠猜编造结论，或把账号密码/2FA 直接发在聊天框中。

---

## 覆盖清单

以下逐项核对素材 `notes-grok-bot-core.md` 的全部条目在本文件中的落点：

### Getting Started in 5 Steps（5 步）
- Step 1 装 primary Bot → 见「1.1 起步与扩张原则」
- Step 2 连应用 → 见「5.1 Connected Apps 与浏览器降级路径」
- Step 3 给真实首任务 → 见「2.2 任务简报四件套模板」「2.3 首任务与复杂流程示范规范」
- Step 4 教它怎么工作 → 见「3.1 Standing Preferences（长期规则）」
- Step 5 skills + routines，再扩 roster（含控制原则） → 见「1.2」「3.2」「4」「5.2」「5.3」

### Best Practices（20 条）
- BP 1 从 CoS + 1 specialist 起步与 roster skill → 见「1.1 起步与扩张原则」「1.3 Roster 清单与可见性」
- BP 2 CoS 是 front door 不是 bottleneck → 见「1.1 起步与扩张原则」
- BP 3 standing brief 四段（含 Never 关键性） → 见「2.1 Bot Standing Brief 四段模板」
- BP 4 一 Bot 一角色 → 见「1.1 起步与扩张原则」
- BP 5 先连每天用的工具再跨源 → 见「5.1 Connected Apps 与浏览器降级路径」
- BP 6 每任务四件套 → 见「2.2 任务简报四件套模板」
- BP 7 首任务可核查四标准 → 见「2.3 首任务与复杂流程示范规范」
- BP 8 像审新人首作验收来源并沉淀 → 见「2.3 首任务与复杂流程示范规范」
- BP 9 难描述流程用 Teach a task → 见「2.3 首任务与复杂流程示范规范」
- BP 10 纠正写入规则/记忆并可审计现有清单 → 见「3.1 Standing Preferences（长期规则）」
- BP 11 扫约 20 封客户邮件生成 style profile → 见「3.1 Standing Preferences（长期规则）」
- BP 12 成功 2 次存 skill 并查重 → 见「3.2 Skill 生命周期（从跑通到上线）」
- BP 13 routine 静默与完整参数 → 见「4.1 Routine 完整规格模板」「4.2 Routine 运行规则」
- BP 14 routine 事件触发 → 见「4.1 Routine 完整规格模板」「4.2 Routine 运行规则」
- BP 15 Always Ask 全覆盖、同步全员与测试草稿卡 → 见「5.2 审批矩阵（Allow vs Always Ask）」
- BP 16 放权逐次建立与抽查 → 见「5.3 逐次放权与凭据安全」
- BP 17 密码/2FA 亲自输入与 Vault/1Password → 见「5.3 逐次放权与凭据安全」
- BP 18 手机/语音派活审批与桌面复杂设置 → 见「1.4 移动端与桌面端协作分工」
- BP 19 一事项一 thread 与 Team Bot 先看现成 → 见「1.1 起步与扩张原则」
- BP 20 每周审计 Bots/routines 与修剪规则 → 见「6. 审计与修剪节奏」

### Introduction to Grok Bot（16 课）
- L1 Bot 心智模型（云端电脑+记忆+连应用+离线继续，带新人四步） → 见「1.1」「2.3」「5.3」
- L2 primary Bot（命名、角色简报、连核心应用、pin、routing/汇总/组队） → 见「1.1 起步与扩张原则」
- L3 focused Bot 判断与避免过早碎片化 → 见「1.2 何时拆出 Focused / Specialist Bot」
- L4 建 focused Bot（四段 brief、专属工具、小任务验证） → 见「2.1」「2.3」
- L5 指向具体来源与访问受阻停下报告 → 见「2.2 任务简报四件套模板」
- L6 真实任务端到端（四要素、checkpoint、对照来源验收、沉淀） → 见「2.2」「2.3」
- L7 standing preferences（短规则+作用域、第二次写入、定期删矛盾过期） → 见「3.1」「6」
- L8 workflow→skill（完整结构、纠正即更新、保存前查重） → 见「3.2 Skill 生命周期（从跑通到上线）」
- L9 routine（trigger/skill/落点/通知/时区/静默/失败/去重/先监督） → 见「4.1」「4.2」
- L10 小 roster（无重叠、共享文件交接、全体可见、定期修剪） → 见「1.1」「1.3」「6」
- L11 connected apps（核对账号与授权、先只读后写入、不用断开、定期复核） → 见「5.1」「6」
- L12 无集成走 cloud computer 浏览器（网址与目标、人输登录/验证码、提交前 approval、不硬闯） → 见「5.1 Connected Apps 与浏览器降级路径」
- L13 手机端分工（查状态/审批/改向/语音派活、复杂设置回桌面） → 见「1.4 移动端与桌面端协作分工」
- L14 Allow/Ask 规则（清单、禁止 blanket allow、Team Managed 优先） → 见「5.2」「5.3」
- L15 上线前测试（2–3 案例含 edge case、补 checkpoint/规则、改动后回归） → 见「3.2 Skill 生命周期（从跑通到上线）」
- L16 分享 Bot（去个人化、写清依赖与边界、测试后分享、分享者维护版本） → 见「3.3 分享 Bot 与版本维护」

### 注册后补学（2026-12-12）

只记落在本文件的条。同一场讲义的其余条在另外两份 skill，不在这里重复。

- `grok-bot-for-customer-support`：第一天一个 bot、一条 workflow，四 bot 演示后置 → 「1.1」。缺 connector 时起 cloud agent 自建 → 「5.1」。回复晋级、知识库写入权、政策不外泄、工单成本 → `agent-automation-governance`。
- `grok-bot-for-enterprise-teams`：雇人问题 → 「1.2」。草稿进 Drafts、录屏变成可适应 routine、导入 shared bot、director 只发 digest、共用一台 VM → 「2.3」「3.3」「4.2」「5.1」。凭据不贴聊天已在「5.3」，未再写。语音工单接到 cloud agent 开 PR → `agent-automation-governance`。
- `grok-bot-for-gtm-from-prospecting-to-customer-calls`：岗位记忆不搬家、group chat、大批量写明并行、存 skill 后问 bot 怎么改、15 分钟轮询按 96 次/天计、先问缺什么权限 → 「1.1」「2.2」「2.3」「3.2」「4.2」「5.1」。三个 GTM 岗位卡片 → `bot-marketing-campaigns`「2.4」。批准前不外发、不写 CRM 已在「5.2」，未再写。
