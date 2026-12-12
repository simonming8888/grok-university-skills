# Agent Automation and Governance

本 skill 帮助团队把 cloud agents、bot personas 与自动化纳入可控流程：选择任务和模型、分层管理知识、逐步放权，并用治理、合规与验证把关。

## When to use

当团队要把任务交给 cloud agents 或团队 bot、设计自动化、选择模型、配置规则与工具，或在金融和教育场景评估 AI 部署时使用。也用于核对企业 admin 的权限冲突规则和变体级成本，以及客服回复能不能直接发给客户、知识库谁有权写。

When not to use：不用于绕过组织审批或敏感数据边界；不把未经验证的探索流程直接设为高量自动化；不把自动化当成无需人工问责的决策替代品。

## 规则：选择适合 cloud agent 的工作

Planning locally, build in cloud：先在本地讨论和规划，把长时间 build 交给 cloud agent。适合上云的任务应 straightforward、non-ambiguous、verifiable，例如依赖升级、补测试、语言迁移、bug triage、docs、PR review。

并行工作时，每个 agent 使用独立 VM 和 fresh checkout；即使改同一文件也可并行，重叠结果交给 merge queue。合并前验证实际使用改动的过程：让 agent 录制 video 并附 PR，用 skill 强制执行，不依赖模型自觉。配置 per-PR reviewer 与定时 vulnerability scanner。

上面的独立 VM 只约束写代码的 cloud agent。同一用户名下的 Grok Bot 共用一台 VM，桌面、文件和登录态怎么共用见 `agent-team-orchestration` 5.1。来源：`grok-bot-for-enterprise-teams`（2026-12-12）。

## 规则：按 crawl-walk-run 晋级自动化

每个 automation 定义五要素：

1. **Trigger**：cron、事件或 webhook。
2. **Instructions**：任务指令，可 tag 已有 skill。
3. **Model**：为任务选择的模型。
4. **Memories**：可读写 markdown，随使用积累改进。
5. **Tools**：MCP 与内置工具。

按风险逐步放权：先只 comment findings；取得信任后再 open fix PRs；最后才 chain 多步骤自动化。每个 task 使用一个 conversation：长对话更贵且效果变差；也不要为了省钱把一个任务拆得过碎。

对客户通道用另一套晋级，不要从第一天就直接回复。来源：`grok-bot-for-customer-support`（2026-12-12）。

1. 读工单，归纳根因，不回复客户。
2. 草稿写成工单上的内部 note，给人审。
3. 人确认这条 workflow 有把握之后，才让它直接回复客户。讲义原话是 once you're confident；evals 和 traces 在发布前展示它的思考和计划动作。讲义没写这一步是不是每一张工单都要人点头。Bot 自己标了低置信，就必须 hand off，不能靠自评发出。金融服务一节仍要求客户沟通保留人工批准；那条没改之前，第 3 步不能读成无人值守回复。

知识库里的书面流程约束每一次运行。讲义演示的顺序是：read → look up knowledge → reply or hand off → act → leave a note。其中 act 若是退款或改订阅，不在这一步自动执行，见「客户沟通与知识库」。没有匹配文档、且指令是「只有有信心才回复」时，标低置信并 hand off，不要编造回复。知识库谁有权写、客户可见文本能不能写出内部政策，也见那一节。

## 规则：选模型并控制 token

费用按 tokens in/out 计；output（包括 reasoning）比 input 贵，重复 input 命中 cache 更便宜。模型 stateless，长对话 compaction 会丢细节；按任务开 new chat，需要旧上下文时 @mention 旧对话。

没有一个模型适合所有任务：well-scoped 日常工作用快模型；broad refactor 或复杂 bug 用强模型；frontier model 用于 plan。每月查看 evals 并更新选择。Reasoning effort 有边际递减：high 以上收益小，max 可能花数倍成本得到相同分数。Fast mode 只是 queue priority，成本贵 2–5 倍，默认 standard；Router Balance 是推荐选项。admin 设 soft 与 hard spend limits。

### Prompt 与上下文成本清单

- [ ] Ground the prompt：给具体文件、行号、error type；每轮一个 task；定义 done；只贴所需 log。
- [ ] 若多次 steering 无效，开新 chat。
- [ ] Standing context 保持短：rules 每轮加载，细节放入按需加载的 skills。
- [ ] 移除不用的 MCP；rules 与 MCP tool definitions 会占用每轮 context，堆积会稀释注意力并增加成本。
- [ ] Side chats 用于继承 parent context 的旁支探索；用 @mention 传 pointer，避免复制全文。

## 规则：按用途分层存放知识与能力

| 机制 | 用途 | 使用规则 |
|---|---|---|
| Rules | Always-on standing instructions | 每轮加载，保持短。每次都应遵守的要求放这里。 |
| Skills | On-demand workflow 包 | 包含 name、description、instructions；description 决定触发。用 progressive disclosure 放多步流程；有时才需要的流程放这里。 |
| MCPs | 外部 tools/data | 用于访问外部数据或执行外部动作。 |
| Script / hook / CI | 确定性强制执行 | 格式、安全检查等确定性要求交给脚本或 CI，不靠 prompt。 |

Rules 与 skills 像 code 一样 version control 并 review。定期 prune、去重并消除冲突。Skill description 写清 when to use / when not to use，并实际验证触发情况。

## 规则：先建立 admin 治理底座

Rollout 前配置 SSO、roles/groups、model access、spend limits、privacy/retention、audit logs。通过 plugins/MCP allowlist 限定工具面；action settings 决定哪些动作需批准，由 admin 定默认值与上限。推广采用 pilot → champions → 按 group 分批；用 usage analytics 观察 adoption 与成本。

以下控制面来自 `grok-build-for-admins`（2026-12-12）。讲义没写的默认值和百分比，不要补。

- **企业基线**：讲义称企业版 privacy mode（zero data retention）默认开启。接入 SSO，并考虑强制 SSO。打开 SCIM。用 MDM 写入允许的 team ID，避免公司设备登录个人账号。
- **冲突时取最松**：team 默认值是地板，group 只做加法。同一人的 team 与 group 不一致时，取更高的 spend limit、模型的并集、更松的那档设置。team 默认要严，再用 group 给特定人群加权限。SCIM 同步的 group 也可以决定 team 成员身份。不要用 group 把权限收紧，收不紧。
- **变体级成本**：除了开关厂商和模型，admin 可以单独关掉 thinking、fast、expanded-context、high-effort。讲义称同一模型不同 effort 的成本大约差 3 倍。Soft/hard limit 见上文；补充的是按花费占比提前告警，讲义没给百分比。可以把 router 设为新 agent 的默认，把人推向更便宜的选择。
- **护栏分层，后一层不替代前一层**：1) run mode 决定哪些动作要批准，讲义推荐 Auto-review，没说它是出厂默认。2) sandbox 决定什么真的能跑，讲义称默认阻断网络。3) MCP 限制外部工具。4) hook 是确定性的最后一层，可以配成 fail closed（失败即拒绝）；讲义没说默认就是 fail closed。
- **Cloud agent 单独的旋钮**：仓库访问、对话保留、network egress、private networking。可以自托管；讲义只说会增加开销，没说开销是什么。
- **Grok Bot 走同一套治理**：共享的 plugin 与 MCP 策略、network egress、成员不能关掉的 team rules、强制 auto-review。`agent-team-orchestration` 5.2 只写了 Team Managed 优先于个人规则，没写「成员不能关」。
- **观测不是一份日志**：audit log 记 admin 与安全事件；hook 做 prompt 级记录；OpenTelemetry、admin API、analytics 看用量。
- **团队级 automation 用 service account**：避免记到某一个人的预算上。

## 规则：按行业和受众设合规边界

### 金融服务

先确认敏感信息可见范围、data residency、retention 与 audit trail，再做效率用例。客户沟通、交易和正式文件保留 human approval；bot 用于 research、文档整理、资料汇总等可复核辅助工作。执行 least privilege 与职责分离：单一 bot 不同时拥有发起与批准权限，每个动作都可追溯。

### 高等教育

按 faculty、students、staff 建 personas 与权限。学生数据隐私、academic integrity、accessibility 是启用前置条件。先写清不可用边界，再讨论效率。推广采用 pilot → champions → 分批，根据 usage 与成效决定是否扩围。

### 客户沟通与知识库

来源：`grok-bot-for-customer-support`（2026-12-12）。回复分三步走，见上面的 crawl-walk-run。

- 知识库条目由人最终决定写不写。Bot 可以建议补一条，不能自己发布。讲义的理由：写错一条会打到很多客户。
- 客户可见文本不暴露内部流程。窗口外用模糊说法拒绝，并给出政策允许的替代（演示里是到期再取消），不把内部条款写进回复。窗口内该不该退、该不该取消，仍走金融服务的人工批准，不因为「在窗口内」就自动执行。同一知识库可以回答内部同事（演示是 Slack 里的账单问题），内部答案可以包含不公开的流程。两个受众分开授权。
- 简单、重复的工单用脚本批处理；中高复杂才走完整 agent loop。讲者所述演示成本：中高复杂约 $1–$2/张，脚本批处理简单工单约 $0.20/张；按解决量计费的坐席至少 $1。这是该场演示数字，不是价目表。
- 演示里 bot 在退款窗口内直接退款，并在 Stripe 取消订阅。这不取消上面金融服务的人工批准：该场没有说可以跳过审批。退款和改订阅仍按金融服务规则，以及团队的 Always Ask 处理。

## 规则：用 personas 与 lead 组织多 agent 团队

Think in personas, not tasks：为 bot 定义角色，让角色互相 delegate；用 persona + memory 跨项目保留角色背景。通过 lead 路由：@tag 需要的 bots，由 lead 只拉相关角色；规模没有硬规则，已有团队运行 12–15 个 bot。

优先用 plugins；只有存在缺口时才用 computer use。演示一次任务，把可重复流程教成 skill。Skill 由 name、description、instructions 构成，可 publish 给队友，也可从 Grok Build 迁移。Routines 可由 schedule、message、incident 触发；bot 提议 routine 时先取得许可。Action settings 可逐动作确认，也可写具体规则；once/always/never 的选择应逐步沉淀为规则。纠正要 carry forward，后续照做；新任务第一次仍需 handholding。

分工：Grok Bot 做 orchestration，Grok Build 处理 code，implementation 交给 cloud agents。

## 规则：沿 trust curve 扩展并用 eval 把关

先在 personal bot 沙盒 explore；验证后 share 为 Team Bot；只有高量、确定性强的流程才 codify 为 BDK 代码。用 plain-English skill 把已经确认的教训写下来，例如“always build locally”。开放探索使用灵活 VM；高量确定性流程使用 BDK、confidence scores 和 eval 验证。设置上线门槛，例如 routing accuracy 达到 48/50 才上线。把狭窄专长的 agents 串联（chain narrow specialists），不要做单体 monolith。

已经跑通的跨产品链是这条串联的一个实例。来源：`grok-bot-for-enterprise-teams`（2026-12-12）：客户语音进线填写工单表单，webhook 到 support bot，再启动 cloud agent 复现失败、补测试、开带截图的 PR。PR 仍由人合并。

## 规则：建立验证闭环

- [ ] PR 附实际使用改动的视频；复现或验证过程可附 screenshots。
- [ ] 用 reviewer 检查每个 PR，并运行定时 vulnerability scanner。
- [ ] 对 BDK/路由流程维护 evals，使用 confidence scores；低于设定阈值的结果交由人工处理。
- [ ] 先 comment-only，再 fix PR，最后才 chain；每次晋级前复核质量、风险与成本。
- [ ] 用 usage analytics 与成效决定是否扩大 rollout。

## 反模式

- 把含糊、不可验证或需要本地反复规划的长任务直接扔给 cloud agent。
- 让多个 agent 共用工作目录，或没有验证就合并；仅凭模型自觉期待它录制证据。
- 一开始就让 automation 改代码或串联动作，跳过 comment-only 阶段。
- 把所有任务路由给同一个大模型，默认 fast/max，或用长 chat 承载多个任务。
- 把长篇 standing rules、闲置 MCP 与细节都塞进每轮 context。
- 用 prompt 代替脚本/CI 强制格式或安全检查；让知识配置未经版本控制和 review。
- 没有 SSO、权限、预算、留存与审计就推广；用同一个 bot 同时发起和批准金融动作。
- 将探索中未经 eval 的流程直接 codify 或扩大部署；用 monolith 取代窄专家分工。
- 在教育场景未设学生数据、学术诚信和无障碍边界就上线。

## 覆盖清单

- [x] Webinar 1 — Cloud Agents and Automations（Self-Driving Codebase）— 「规则：选择适合 cloud agent 的工作」「规则：按 crawl-walk-run 晋级自动化」「验证闭环」。
- [x] Webinar 2 — Model Selection and Token Efficiency — 「规则：选模型并控制 token」。
- [x] Webinar 3 — Rules, Skills, and MCPs — 「规则：按用途分层存放知识与能力」。
- [x] Webinar 4 — Grok Bot for Admins — 「规则：先建立 admin 治理底座」。
- [x] Webinar 5 — Grok Bot for Financial Services — 「规则：按行业和受众设合规边界｜金融服务」。
- [x] Webinar 6 — Meet Grok Bot: Your Team of AI Agents — 「规则：用 personas 与 lead 组织多 agent 团队」。
- [x] Webinar 7 — Ship Code at Scale with Grok Bot and Cursor — 「规则：沿 trust curve 扩展并用 eval 把关」「验证闭环」。
- [x] Webinar 8 — SpaceXSI for Higher Education — 「规则：按行业和受众设合规边界｜高等教育」。

### 注册后补学（2026-12-12）

- [x] `grok-bot-for-customer-support` — 客户通道三步晋级、无文档则 hand off、知识库由人写、内外受众分开、政策不外泄、脚本批处理对比完整 loop 的演示成本、演示中的 Stripe 退款不取消人工批准 → 「规则：按 crawl-walk-run 晋级自动化」「客户沟通与知识库」。第一天一个 bot、自建 connector → `agent-team-orchestration`，不在本文件重复。
- [x] `grok-bot-for-enterprise-teams` — cloud agent 的独立 VM 不适用于同一用户的 Grok Bot → 「规则：选择适合 cloud agent 的工作」。语音工单 → webhook → cloud agent 开带截图的 PR → 「规则：沿 trust curve 扩展并用 eval 把关」。雇人问题、草稿、录屏、director digest、共用 VM 的细节 → `agent-team-orchestration`。
- [x] `grok-build-for-admins` — ZDR 默认、SSO/SCIM/MDM、冲突取最松、变体级成本、护栏四层、cloud agent 旋钮、Bot 共用治理、三处观测、service account → 「规则：先建立 admin 治理底座」。
- `grok-bot-for-gtm-from-prospecting-to-customer-calls` 不进本文件。岗位与频率在另外两份 skill。批准前不外发已有，未再写。
