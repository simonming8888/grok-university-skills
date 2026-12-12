# AI Fluency and Durable Skills Framework

本 skill 帮助经理和员工按任务判断 AI 使用成熟度、训练跨工具持久能力，并为模型、工具和 agent loop 设定验证、权限与成本边界。

## When to use

当团队要评估 AI 使用方式、选择下一步练习任务、提升 AI 协作能力，或设计模型调用、工具权限与 agent 工作循环时使用。用于实际工作中的任务规划与治理。

When not to use：若问题不涉及 AI 工作方式或 AI 工具治理，不套用成熟度等级；不要把等级当职位资历或个人绩效评分，也不要在没有真实任务的情况下把练习当作能力证明。

## 规则：先定级，再选一阶练习

成熟度按“谁驱动工作、人的判断用在哪”定级，与职位资历无关。用雇员比喻识别层级：No hire → assistant → employee（同步）→ employee（异步）→ team。

| 层级 | 工作方式 | 可执行标准 |
|---|---|---|
| 1. Assisting | AI 是 autocomplete 或 quick questions | 人复制答案使用；没有任务交接，workflow 不变。 |
| 2. Tasking | AI 做一个短任务 | 一项任务一个 conversation；人主导，工作方式整体不变，ROI 低。 |
| 3. Directing | 人同步留在 loop 中指挥 | 给 context，先 plan，再 multi-turn 迭代；逐项审查后才保留。像带 junior，目标是把 agent 指挥到能 own the job。 |
| 4. Delegating | 异步交付 scoped work | 事先拆分工作、定义 inputs 与 acceptance criteria；回来审结果；多个 bot 可并行，跑偏时 course-correct。一个 bot 为整个团队 own 一项工作，ROI 高。 |
| 5. Orchestrating | bots 默认做工作 | 人定义 outcomes、direction、guardrails；manager bot 维持秩序，routines 按 schedule 运行。人负责 architecture、judgment、governance、risk，只介入 exceptions；ROI 非常高。 |

区分 readiness 与 capability：readiness 是有信心、愿意尝试、有工具，决定能不能开始；capability 是提供 context、核查输出、修正输出的技能，决定能走多远，并随任务而异。具备 readiness 不代表已经有 capability。

选择练习任务时，先按类型辨认工作：工程任务为 KTLO、Refactor、Innovate、Moonshot；知识工作为 Maintain、Clean、Improve、Reimagine。每周选一件真实任务，用高一级方式做；等该做法自然后再升一级。用 JTBD 写任务，格式为 verb + object + context。

### Blockers 诊断清单

先命名障碍，再针对障碍采取行动；不要把不同障碍都归为“员工不愿用 AI”。

- [ ] 没有权限：处理权限入口后再安排任务。
- [ ] 没有时间：先挑本周能实际完成的一件任务。
- [ ] 害怕：把尝试限制在有验收标准、可复核的任务中。
- [ ] 不知道 AI 如何用于自己的工作：按 work type 找一个真实任务试做。
- [ ] 没人带 basics，无法判断输出：先补足基本使用与输出核查能力。
- [ ] 解释不了 AI 生成的 code：在采纳前要求理解并核查改动。
- [ ] 被催快而不检查就批准：把核查纳入验收，不以速度替代审查。

## 规则：用 Durable Skills 地图设计训练

AI 工具会变化，durable skills 跨工具成立。以下 28 项能力是训练地图；从当前最需要提升的一项开始，写 JTBD 任务陈述，用本周真实工作检验。更换 object 或 context，检查能力能否迁移。

### AI Thinking（12）

- **Critical Reasoning（4）**：Frame the problem；Think critically；Map system-wide effects；Detect bias。
- **Judgment & Accountability（5）**：Calibrate trust；Form independent judgments；Weigh ethical impact；Own outcomes；Disclose AI use。
- **Adaptive Learning（3）**：Adapt to new capabilities；Experiment with approaches；Share practices。

### AI Fluency（16）

- **Delegation（4）**：Break work into parts；Judge what to delegate；Select tools-models；Define acceptance criteria。
- **Instruction & Context（4）**：Write clear prompts；Supply context；Refine with feedback；Standardize reusable approaches。
- **Output Verification（4）**：Evaluate outputs；Check sources-facts；Review reasoning；Diagnose errors。
- **Agent & Workflow Operations（4）**：Orchestrate multiple agents；Integrate into workflows；Intervene when work drifts；Protect data-privacy。

### JTBD 练习模板

- 本周真实任务：`[verb] + [object] + [context]`
- 本次要练的 durable skill：`[28 项之一]`
- 用什么工作产物检验：`[实际产物/任务结果]`
- 如何验证并记录迁移：换一个 object 或 context 后再次执行并核查。

## 规则：按模型本性设计验收

**模型是 probabilistic。** 模型预测下一个 chunk，同一 prompt 两次可能得到不同结果；指令不保证严格执行。模型选择须权衡 Intelligence、Speed、Cost、Expertise，没有全能最优。模型更新快，选型要可替换并定期复评。因结果有方差，先定义 acceptance criteria、核查方式与重试/回退方案。

**把 hallucination 当成待查风险。** 幻觉是听起来合理但实际错误；语气自信不是可信信号。citations、statistics、quotes、names、dates 越具体越要核查。要求提供 sources 后逐一打开核对；给 grounding 材料时，限定只根据所给材料回答。核查深度按 stakes 分级，高风险查 primary sources；交叉验证时以源头为准。

**模型只看得到 context window 内的内容。** 可见内容包括 system instructions、history、附件和 tool 结果；没有跨 session 的天然记忆，也不知道 cutoff 后的信息。附件转换可能丢信息，长上下文中段容易被忽略或压缩。想让模型知道的信息要显式提供；新 session 用 brief 重建 context；实时或内部信息通过 tools 提供。关键约束放显眼处并要求复述。排查 agent 错误，第一步审计它实际看见了什么。

## 规则：约束 token 成本

tokens 是使用计量单位，约 3/4 个英文单词；input 与 output 分别计价，reasoning 也计入，context window 有总量上限。上下文越长成本越高。控制成本时：

- [ ] 精简 prompt 与历史，只给相关材料。
- [ ] 按任务选合适档位，不以更大模型替代清晰指令。
- [ ] 可复用的输入使用 caching。
- [ ] 为 token 与步骤设置预算。

## 规则：工具读写分权

Tool use 是模型提出调用请求、系统执行后再把结果喂回模型。模型能行动后，风险从“说错”扩展到“做错”。按读写划分权限：read 可以相对放宽；write 要设权限与审批；始终采用最小权限。高风险动作需 human approval；执行前展示动作，执行后核查结果。tool errors 必须报告并停止，不得假装成功。

## 规则：为 agent loop 设停止条件

Agent loop 按 plan → act → observe → 再决定运行。每轮消耗 tokens；错误会累积，agent 可能 drift 或打转。启动前写清 acceptance criteria 作为 stopping condition，并设 max steps 与预算；安排 checkpoints，跑偏时介入；要求汇报中间状态与依据。失败要显性化，不得静默重试并持续烧预算。

### 每项 agent job 启动模板

- 目标：`[要完成什么]`
- 验收标准 / stopping condition：`[达到什么即停止]`
- 工具权限：`[read/write、允许范围、审批点]`
- 预算：`[token / max steps]`
- Checkpoints：`[何时汇报、何时人工检查]`
- 上报条件：`[失败、跑偏或需要决定时报告什么]`
- 停止与 escalate 条件：`[何时停止并交给人]`

## 反模式

- 把成熟度等同于职级，或假定 readiness 就等于 capability。
- 没有验收标准便因模型语气自信而采纳答案，尤其不核查具体来源。
- 假定模型看过未提供的文件、记得旧 session，或知道最新内部信息。
- 用长上下文、无关附件和重复重试堆高 token 成本。
- 让工具在无最小权限、无 write 审批或无执行后核查的情况下操作。
- Agent 无 max steps、预算、checkpoint 或 stopping condition 地运行。

## 覆盖清单

- [x] AI Adoption Maturity Model — 「规则：先定级，再选一阶练习」及 Blockers 诊断清单。
- [x] AI Durable Skills Framework（28 项）— 「规则：用 Durable Skills 地图设计训练」。
- [x] AI Foundations 1 — Intro to AI models — 「规则：按模型本性设计验收」。
- [x] AI Foundations 2 — Spotting hallucinations — 「规则：按模型本性设计验收」。
- [x] AI Foundations 3 — How usage is measured — 「规则：约束 token 成本」。
- [x] AI Foundations 4 — What the model can see — 「规则：按模型本性设计验收」。
- [x] AI Foundations 5 — Letting the model act — 「规则：工具读写分权」。
- [x] AI Foundations 6 — Tools in a loop — 「规则：为 agent loop 设停止条件」。
