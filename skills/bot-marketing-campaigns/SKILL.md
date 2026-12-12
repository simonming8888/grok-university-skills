# Bot Marketing Campaigns

用于用多 Bot 团队策划、执行并规模化管理营销 campaign 的实战规范：以 Chief of Staff（CoS）与 PM bot 搭建两层协调架构，按工作类型拆解可验收的 bot jobs，严格执行最小权限、paused-by-default 与审批门控，完成从 positioning gap、brief 修订、落地页与广告壳搭建到 readout 决策（`scale / iterate / kill`）的完整闭环。

## When to use

- 从零搭建营销 Bot 团队，需要规划 launch 拆解、连接 marketing stack 或基于现成 template 扩编专才时。
- 执行单次营销 campaign：做竞品 positioning gap 调研、把 Doc comments 整理为 revised brief、搭建 landing page 与 paused ad shell，或基于 readout 数据做 `scale / iterate / kill` 决策时。
- 规模化同时推进多个 campaign，需要引入 PM bot 做两层协调、对 ops queue 进行自动分诊（triage），或落地方案中花钱/发布/发送的硬性护栏（guardrails）时。
- 做从潜客到客户通话的岗位分工：隔夜的账户调研和外联草稿、通话结束前的 recap 幻灯片、通话中基于代码或文档的技术问答。

**When not to use：**
- 尚未建立 Chief of Staff（Main Bot）、未将产品/受众/launch 日期/预算上限/approval rules 写入 memory 时：不要直接从专才 Bot 或生产广告/文案开工。
- 尚未经过 positioning gap 调研并由人拍板定位时：不要跳过定位直接开始写创意。
- 尚未经过审批门控展示最终版实物、受众与预算：禁止直接启用广告、花钱、对外发送、公开发布或删除。

---

## 1. 团队协调架构与启动顺序

### 1.1 Chief of Staff（CoS）先行
- **先协调层，后专才层**：不从专才 Bot 起步。先将 `Chief of Staff（CoS）` 设为 `Main Bot`。
- **CoS 职责边界**：CoS 不亲自干专才活，只持有全局计划、任务分配、进度追踪与结果汇总，是人与营销团队的单一入口。
- **CoS 启动四步流程**：
  1. 设立 Main Bot（CoS）。
  2. 连接核心工作工具。
  3. 将 `standing brief` 写入 memory：产品、目标受众、launch 日期、预算上限、`approval rules`。
  4. 下达第一个任务：**拆解全局 launch 计划**（必须包含日期、owner、审批点、open questions），而不是直接写文案或做物料。
- **训练与节奏**：由 CoS 主动发起 `proactive check-in` 建立固定节奏；人只回复 `yes` 或 `correction` 校准判断，先拿真实工作上的 small win。
- **显式审批声明**：在启动 CoS 时，必须明文声明发送（send）、发布（publish）、删除（delete）前必须先征求人工批准。

### 1.2 两层协调架构（规模化引入 PM Bot）
当多个 campaign 并行或团队规模扩大时，人不再直接逐个指挥专才 Bot，而是采用两层协调结构：

```text
人（最终决策 / 审批 / 裁决冲突）
  └── Chief of Staff（CoS：全局协调 / 日历 / memory / check-in）
        └── PM Bot（单 campaign 执行：拆 job / 分派 / 追踪 / 汇报）
              └── 专才 Bots（Research / Brief / Page & Ad 等具体执行）
```

- **PM bot 职责**：负责具体 campaign 的执行管理（拆 job、分派专才、追踪进度、汇总汇报），形成**单一汇报入口**。
- **CoS 职责**：持有全局视图、排期日历与跨 campaign 协调。
- **人的聚焦点**：只把目标、预算、期限与审批点交给 PM bot，人仅在预设审批点介入并做最终决策。

---

## 2. Launch 拆解、工具连接与 Template 定制

### 2.1 按工作类型拆解 Bot Jobs
- **按工作类型拆，不按渠道乱分**：每个 job 的粒度必须是一个 Bot 能独立交付可验收产物的最小完整单元。
- **Job 卡片四要素与依赖规范**：

```markdown
- Job Name: <按工作类型命名，如 竞品定位调研 / Brief 修订>
- Owner: <负责交付的 Bot>
- Input: <上游依赖产物与参考资料>
- Output & Done Criteria: <可验收产物形态与完成标准>
- Dependencies: <明确标注谁的输出是谁的输入，由 CoS / PM 排期追踪>
```

- **交接铁律**：所有跨 Bot 交接必须通过**共享文档或 brief**完成，禁止口头转述。

### 2.2 连接 Marketing Stack（最小权限）
- **工具决定能力上限**：营销团队的能力上限等于已连接的营销工具范围。
- **连接与放权顺序**：按 job 映射所需工具**逐个连接** → 先用**只读 / 草稿**模式验证 → 验证无误后再放开特定写入权限。
- **最小权限与台账**：严格坚持最小权限，并将完整**权限清单记录在案**。花钱与对外发送动作永久保留 `approval gate`。

### 2.3 Template 定制与渐进扩容
- **不从零写 prompt**：优先使用现成 template 起步，只定制关键业务变量：**品牌语气、目标受众、产品信息、审批规则**。
- **单步试跑固化**：**一次只加 1 个 template**，先用真实小任务试跑验收，确认稳定后固化为团队标准，再添加下一个。

### 2.4 GTM 岗位卡片（prospecting → 客户通话）

来源：`grok-bot-for-gtm-from-prospecting-to-customer-calls`（2026-12-12）。这三张卡是第 2.1 节的岗位实例。外发和写入 CRM 只走第 4.2 节。一个 bot 只记自己岗位的偏好、幻灯片不要换 bot 做，见 `agent-team-orchestration` 1.1，这里不重复。

```markdown
- Job Name: 账户调研与外联草稿
- Owner: prospecting bot
- Input: 目标账户、intent 数据、已连接的销售工具
- Output & Done Criteria: 隔夜交出账户研究、intent 和可审阅的消息草稿。钩子必须来自已经读过或看过的材料（讲义里的纠正：只丢播客链接不够，要看完再找个人化钩子，而不是一篇旧文）
- Dependencies: 没有上游 campaign brief 也可以做。发出与写入 CRM 见第 4.2 节

- Job Name: 发现通话的 recap 幻灯片
- Owner: slides bot
- Input: discovery notes
- Output & Done Criteria: 通话结束前交出一页 recap
- Dependencies: 当次通话纪要

- Job Name: 通话中的技术问答
- Owner: engineer bot
- Input: 自有 codebase 或 docs 的只读权限
- Output & Done Criteria: 快到可以在通话当场回答，并且答案能指回代码或文档里的位置
- Dependencies: 代码或文档可读
```

---

## 3. Campaign 核心执行流程（Research → Readout）

### 3.1 Positioning Gap 调研（一切创意的起点）
- **先定位后创意**：campaign 的起点不是写创意，而是找到可信的 `positioning gap`。
- **执行步骤**：
  1. 选定真实产品与 **2–3 个主要竞品**（先跑通验证）。
  2. 由 research bot 收集各竞品的主张（claim）、受众、卖点与支撑证据，输出**对比表（`claim × competitor`）**。
  3. 识别市场中无人占据或证据薄弱的 claim，结合自身产品事实筛选出**至少 1 个有证据支撑的可信 gap**。
- **决策边界**：Bot 只负责提供证据与选项，**最终定位由人拍板**；拍板结论写入共享 brief 与 memory，作为后续所有产出的唯一基准。

### 3.2 Brief 修订与 Change Log 规范
- **Brief 是单一事实源（Single Source of Truth）**：任何修订必须留痕，不得私自静默覆盖。
- **Doc Comments 处理流程**：
  1. Bot 收集文档中的全部 comments，执行**归类、去重、识别冲突**。
  2. 输出两份产物：**`revised brief`** + **`change log`**（每条改动必须明确对应哪一条原始评论）。
  3. **冲突升级**：遇到互相矛盾的评论意见时，Bot 禁止自行取舍，必须将冲突单列升级，**由人亲自裁决**。

### 3.3 落地页与 Paused Ad Shell（搭建与上线分离）
- **Paused-by-default 核心安全模式**：搭建物料与正式上线/花钱必须拆分为**两个独立的审批点**。
- **Landing Page 标准**：页面表达与已拍板定位一致、具备**单一明确 CTA**、包含产品证据区。
- **Paused Ad Shell 标准**：广告结构、目标受众与预算上限全部配置就位，但状态**默认设为 `paused`**。
- **启用前提**：只有人明确批准上线审批点后，才允许切换为开启与花钱。

### 3.4 Readout 决策（Scale / Iterate / Kill）
- **固定节奏与事先定义口径**：所有核心指标口径必须在投放前事先定义好，按固定周期输出 `readout`。
- **Readout 决策文件模板**：

```markdown
- 发生了什么（What happened）: <汇总实际数据，对照预设目标与预算执行情况>
- 为什么（Why）: <指出表现最佳与最差的受众及创意，分析归因>
- 下一步建议（Recommendation）: <明确给出 scale / iterate / kill 建议并附理由>
- 最终裁决（Final Call）: <留空待人拍板并写入决策记录>
```

- **闭环交接**：从将目标/预算/期限/审批点交给 PM bot 起，到人仅在审批点介入，再到依据 readout 做出 `scale / iterate / kill` 决策并记入 memory，构成完整闭环。

---

## 4. Ops 分诊、Guardrails 与 Memory 分层

### 4.1 Ops Queue 自动分诊（Triage）
- **分诊流程**：由 Bot 先接管 ops queue：自动**分类 → 定优先级 → 常规项按既定规则自动处理 → 敏感或例外事项升级给人并附摘要**。
- **持续演进与留痕**：人工每次纠正分诊结果后，同步将新规则更新进 memory，逐步提高自动化比例；**所有处理与升级动作必须全部留痕**。

### 4.2 Spend / Publishing / Sends 硬性 Guardrails
对花钱（spend）、公开发布（publishing）、对外发送（sends）与删除（delete）实施无例外护栏：
1. **预算双限额**：同时设置**总预算上限**与**单次花费上限**。
2. **默认安全态**：广告默认 `paused`，内容/邮件默认 `draft`。
3. **Approval Gate 看实物**：请求审批时必须展示**最终版实物 + 目标受众 + 预算明细**，禁止只凭口头或摘要描述审批。
4. **执行后回报与留痕**：动作执行后必须立即回报**实际花费与执行结果**；删除动作与花钱/发送同等对待，一律需批准并留痕。

### 4.3 Memory 四层结构
保持团队长期上下文清晰不混乱：
1. **Standing Brief**：产品、受众、launch 日期、核心定位。
2. **规则层**：approval rules、工具权限清单、预算双限额、分诊规则。
3. **状态层**：当前 bot jobs、上下游依赖与最新进度。
4. **决策记录**：定位拍板、brief 冲突裁决、每次 readout 的 `scale / iterate / kill` 结论。

---

## 5. 上线与 Campaign 运行检查清单

- [ ] **团队就绪**：已设 CoS 为 Main Bot 且 `standing brief` 入 memory；已明确声明 send / publish / delete 需先审批；规模化时已由 PM bot 统一接管 campaign 执行。
- [ ] **Jobs 与工具就绪**：launch 已按工作类型拆为独立可验收的 bot jobs 并标注依赖；marketing stack 已逐个按最小权限连接并记录权限清单；template 每次只加 1 个且已试跑通过。
- [ ] **定位与 Brief 就绪**：已完成含 2–3 个竞品的 `claim × competitor` 对比表并经人拍板 positioning gap；brief 修订附完整 `change log`，冲突已由人裁决。
- [ ] **搭建与护栏就绪**：landing page 单一 CTA 与证据区对齐定位；ad shell 处于 `paused` 默认状态；已设总+单次预算双限额；审批包内含最终版实物+受众+预算。
- [ ] **运行与复盘闭环**：`proactive check-in`、ops triage 规则与固定节奏 `readout` 正常运转；指标口径已事先定义；每次执行后均回报实际花费并完成决策留痕。
- [ ] **GTM 岗位**：账户调研草稿、recap 幻灯片、通话中技术问答已按「2.4」分给不同 bot；外联草稿和 CRM 写入仍停在「4.2」的审批上。

---

## 6. 反模式（Anti-patterns）

- **直接从专才 Bot 开工**：未设 CoS、未把全局 standing brief 与 approval rules 写入 memory 就让专才直接写文案或投广告。
- **CoS 越界亲自干活 / 人绕过 PM 直挥专才**：CoS 下场写细节替代专才，或规模化后人直接向各专才发指令导致多头汇报。
- **按渠道乱拆 job / 口头交接**：job 粒度过大或交叉，依赖未标明，靠聊天转述而不是共享文档/brief 交接。
- **从零写 prompt / 一次堆多个 template**：放弃现成 template 从头手搓，或一次批量上线多个未经小任务验证的 Bot。
- **跳过 positioning gap 直接出创意**：没有 `claim × competitor` 证据支撑就凭感觉写卖点，或让 Bot 代替人拍板品牌定位。
- **Bot 擅自裁决 brief 冲突 / 无 change log 修改**：遇到多方意见冲突自己选边站，或改了 brief 却不关联原评论。
- **搭建与上线合并审批 / 不看实物就放行**：广告建完直接设为开启，或审批卡片里只看文字描述而不核对最终版实物、受众与预算。
- **只看汇总不管留痕与后报**：不定义指标口径、不回报实际花费、不把 ops 纠正写回 memory。

---

## 覆盖清单

以下逐课核对素材 `notes-marketing.md` 全部 15 课在本文件中的落点：

### 单元一 Plan your bot marketing team（1–5 课）
- 第 1 课 **Set up your Chief of Staff first** → 见「1.1 Chief of Staff（CoS）先行」「4.3 Memory 四层结构」
- 第 2 课 **Split your launch into bot jobs** → 见「2.1 按工作类型拆解 Bot Jobs」
- 第 3 课 **Connect your marketing stack** → 见「2.2 连接 Marketing Stack（最小权限）」
- 第 4 课 **Add and customize 1 template** → 见「2.3 Template 定制与渐进扩容」
- 第 5 课 **Try it: Start your CoS** → 见「1.1 Chief of Staff（CoS）先行」「5. 上线与 Campaign 运行检查清单」

### 单元二 Run 1 campaign from research to readout（6–11 课）
- 第 6 课 **Find positioning gaps** → 见「3.1 Positioning Gap 调研（一切创意的起点）」
- 第 7 课 **Turn Doc comments into a revised brief** → 见「3.2 Brief 修订与 Change Log 规范」
- 第 8 课 **Build the page and paused ad shell** → 见「3.3 落地页与 Paused Ad Shell（搭建与上线分离）」
- 第 9 课 **Make the call from a readout** → 见「3.4 Readout 决策（Scale / Iterate / Kill）」
- 第 10 课 **Try it: positioning gaps** → 见「3.1 Positioning Gap 调研（一切创意的起点）」「5. 上线与 Campaign 运行检查清单」
- 第 11 课 **Try it: revise a real brief** → 见「3.2 Brief 修订与 Change Log 规范」「5. 上线与 Campaign 运行检查清单」

### 单元三 Scale the team and keep control（12–15 课）
- 第 12 课 **Run campaigns through 1 PM bot** → 见「1.2 两层协调架构（规模化引入 PM Bot）」
- 第 13 课 **Triage your ops queue** → 见「4.1 Ops Queue 自动分诊（Triage）」
- 第 14 课 **Guard spend, publishing, and sends** → 见「4.2 Spend / Publishing / Sends 硬性 Guardrails」
- 第 15 课 **Try it: hand off 1 real campaign** → 见「1.2」「3.4」「5. 上线与 Campaign 运行检查清单」

### 注册后补学（2026-12-12）

- `grok-bot-for-gtm-from-prospecting-to-customer-calls` 的三张岗位卡 → 「2.4」。同场的 routine 频率、并行、teach a skill、缺权限、岗位记忆 → `agent-team-orchestration`。批准前不把外联发出、不把 Salesforce 的 next steps 直接推上去，已由「4.2」覆盖（审批包要有最终实物，禁止只看摘要），未再写一条。
- `grok-bot-for-customer-support`、`grok-bot-for-enterprise-teams`、`grok-build-for-admins` 不进本文件。客服回复、admin 控制面、共用 VM 分别在另外两份 skill。
