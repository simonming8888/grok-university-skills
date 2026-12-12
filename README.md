# Grok University Skills — 把 learn.grok.com 全课程蒸馏成可执行的 Agent Skills

[learn.grok.com](https://learn.grok.com)（Grok University，SpaceXSI）2026 年 12 月开站，22 项内容：AI Fluency、Grok Bot、Grok Build 三大类，含 eLearning 课程、文章与 Webinar。

这个仓库把 **22 项内容全部逐节学完**（6 门课、4 篇文章、12 场 Webinar 讲义，含注册墙后的 4 场；4 门课的 Quiz 均已通过），把每节课的干货蒸馏成 **5 个可直接照做的 Agent Skill**（`SKILL.md`）。每个 skill 末尾附逐课覆盖清单，标注每节课的落点，可核查、无遗漏。

## 这些 Skill 是什么

不是课程笔记，也不是摘要。每个 skill 是操作手册：什么时候用、什么时候不用、规则、模板、checkbox 清单、反模式。把文件喂给你的 AI agent（或放进支持 skills 的工具的技能目录），它就按这套方法干活。

## 五个 Skill

### 1. agent-team-orchestration — 多 Bot 团队编排
**做什么**：组建、编排、授权并长期运维多 Bot 协作团队。以 Chief of Staff（主 Bot）为统一调度入口，按工作流拆分专才 Bot。
**什么用**：当你不再只用一个聊天机器人，而是让多个 agent 分工干活时——Bot 四段简报（Name/Job/Description/Never）、审批矩阵（哪些自动放行、哪些永远要问：发送/发布/购买/删除/签字/花钱）、skill 沉淀生命周期、静默 routine 设计、每周审计。
**用完得到什么**：团队不再靠记忆和感觉运转；每个 Bot 的权限边界写死，放权可控；重复纠正沉淀成 skill 而不是每次重讲；routine 只报异常不刷屏。

### 2. directing-coding-agents — 指挥 Coding Agent
**做什么**：指挥 coding agent 写代码、改 bug、做可验证的改动。覆盖 Grok Build 与 Directing Agents 两门课共 31 节。
**什么用**：判断哪些工作适合委派、brief 公式（Outcome/Context/Constraints/Done）、mode 路由（Ask/Plan/Debug/Multitask）、context 卫生、看 diff 再 keep、偏了 steer、错了 rewind、rule/skill/AGENTS.md/MCP 知识分层、多 agent 并行拆分与合并四查。
**用完得到什么**：agent 不再自由发挥；每次改动可验证、可回滚；纠正一次、沉淀一处，下次自动生效；多 agent 并行不打架。

### 3. bot-marketing-campaigns — Bot 营销战役
**做什么**：用多 Bot 团队策划、执行并规模化管理营销 campaign，从 positioning gap、brief 修订、落地页与广告壳搭建，到 readout 决策（scale / iterate / kill）。
**什么用**：CoS + PM bot 两层协调、最小权限、paused-by-default、花钱/发布/发送三道护栏、把 campaign 拆成可验收的 bot jobs。
**用完得到什么**：营销执行可规模化又不失控——广告默认暂停、预算有门控、每轮有数据决策而不是凭感觉续投。

### 4. ai-fluency-frameworks — AI 熟练度框架
**做什么**：判断 AI 使用成熟度、训练跨工具的持久能力、为模型与 agent loop 设定验证/权限/成本边界。
**什么用**：成熟度 5 级定级（Assisting → Orchestrating）、Durable Skills 28 项地图、按模型本性设计验收（幻觉、可见范围、工具循环）、token 成本纪律。
**用完得到什么**：知道自己和团队处在哪一阶、下一步练什么；不把模型当数据库用；成本可控。

### 5. agent-automation-governance — 自动化治理
**做什么**：把 cloud agents、bot personas 与自动化纳入可控流程：选任务、选模型、分层管理知识、逐步放权。
**什么用**：automation 五要素、crawl-walk-run 晋级、trust curve（explore/share/codify）、模型选型与 token 效率、行业合规边界（金融/教育等）、eval 把关。
**用完得到什么**：自动化从「能跑」变成「敢放手」——每一步放权都有验证和回滚，规模越大越稳。

## 怎么用

1. 挑与你当前工作匹配的 skill，把 `SKILL.md` 全文给你的 agent，或放入工具的 skills 目录。
2. 按 skill 里的模板写第一份简报/brief，先跑一件可核查的小事。
3. 成功两次的流程按 skill 里的生命周期沉淀、查重、审计。

## 来源与说明

- 内容蒸馏自 learn.grok.com 课程（2026-12-12 全部 22 项学完，含注册后补学的 4 场 Webinar；Quiz 4 门均 10/10 通过）。
- 本仓库是学习转化成果，非官方出品，与 SpaceXSI / xAI 无隶属关系；课程版权归原站。
- 行文为中文，英文术语保留原文。

## License

MIT
