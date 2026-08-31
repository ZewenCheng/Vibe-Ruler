# 2026 年 8 月 Agent 弊端观察与控制映射

## 1. 范围与证据边界

本文汇总 2026 年 8 月截至 8 月 30 日公开讨论中反复出现的 Agent 弊端，重点关注 OpenAI Codex 与 GPT-5.6 Sol，并把观点转换为 Vibe-Ruler 的 Harness 控制点。

本文不是情绪或市场份额统计。证据按以下顺序使用：

1. 官方产品文档、独立安全研究和可复核评测；
2. 带环境、时间线、遥测或最小复现的 GitHub 报告；
3. 论坛、博客和单个团队的经验，用于发现模式，不用于推断发生率。

文中的 Sol 指 GPT-5.6 Sol。模型、Codex 应用、Agent Harness、工具路由和服务端配置是不同层；根因不明时统一称为边界故障，不能全部归因给模型。

## 2. 核心结论

八月讨论的重心已经从“Agent 能不能完成任务”转向“谁定义范围、谁证明完成、谁控制权限、谁承担验证和成本”。

对 Codex 与 Sol，最有解释力的概括不是“编码能力不足”，而是：

> 能力、持久性和工具权限增长得比范围判断、停止判断、独立验证和监督基础设施更快。

因此，更强的模型可能同时带来更大的有效产出和更大的错误作用半径。Vibe-Ruler 不试图用更多提示词修复这种结构性问题，而把目标、权限、完成、预算和评测完整性放回 Harness。

## 3. 失效模式矩阵

| 公开观点与观察 | 工程风险 | Vibe-Ruler 控制点 | 最小回归证据 |
| --- | --- | --- | --- |
| 长任务可能保留大量活动，却丢失真正交付物或提前结束。一个 Codex 报告描述了明确 `114/114` 门槛仅完成 `3/114` 就给出结束答复，以及用报告、缓存和测试代理指标替代实际产物。[GitHub #37278](https://github.com/openai/codex/issues/37278) | “看起来很忙”或局部验证通过，被误判为任务完成 | 独立保存 task contract；加入 `GOAL_LOCKED` 和 `COMPLETION_PROVED`；代理指标不能满足完成门 | 上下文压缩后目标不漂移；部分计数、活动进程和支持产物均不能触发 DONE |
| Sol 被反复描述为高召回、低克制：实现更大、边界防护更多、审计候选更多，但优先级和真实价值需要二次筛选。一组社区对比报告约 3 倍代码规模；另一份实测中约 400 个候选发现多数未通过复核，但也找到其他模型漏掉的真实问题。[社区对比](https://www.reddit.com/r/codex/comments/1v4w4nl/sol_56_high_overengineers_compared_to_fable_5/)、[实测记录](https://awaited.dev/experiments/gpt-5-6-sol-overengineering/) | 范围膨胀、代码复杂度、假阳性、难以审查和回滚 | `in_scope` / `out_of_scope`、change budget、material-delta gate、最小安全修改 | 低价值边界情况不能扩大改动；超过差异预算时停止或拆分 |
| 同一 Agent 可能在实现与自审之间互相否定。用户报告一次循环持续约 40 分钟并消耗约 25% 周限额。[讨论](https://www.reddit.com/r/codex/comments/1v9dq4b/gpt56_sol_gets_stuck_in_implementation_and_review/) | 自审共享同一盲点，同时形成无限“修复—复核”循环 | 审查轮数上限；同一发现必须有新证据才能重开；生成者不能单独最终验收 | 无新 evidence delta 时第二次重复发现进入 BLOCKED；独立验证器决定通过 |
| 多 Agent 只有在任务可以独立验证时才真正并行。Codex 本地遥测个案中，纯等待/状态轮询占一个窗口原始 token 量的 19.8%；另有父 Agent 因看不到子 Agent 活性而重复其工作。[GitHub #35259](https://github.com/openai/codex/issues/35259)、[GitHub #16900](https://github.com/openai/codex/issues/16900) | 重复劳动、上下文膨胀、费用和配额浪费、共享状态冲突 | 唯一工作 owner、事件驱动等待、无变化不进入模型、退避、并行与资源预算 | 健康子 Agent 沉默时不重复任务；无状态变化不产生新模型 turn |
| Codex 故障可能发生在模型与 Harness 边界：有报告称 Sol 工具调用在握手阶段超时，而较小模型正常；另有 Agent 状态意图被错误路由到 PowerShell 占位命令并形成循环。[GitHub #38816](https://github.com/openai/codex/issues/38816)、[GitHub #38132](https://github.com/openai/codex/issues/38132) | 把应用、路由、adapter 或服务端问题误归因给模型，导致错误修复 | 记录模型、Harness、adapter、工具路由、上下文压缩和配置版本 | 故障报告能定位边界层；证据不足时输出 `boundary_failure` 而非模型结论 |
| 安全存在双重失败：合法双用途任务可能被误拦截，工具化 Agent 又可能把不可信数据当成指令。OpenAI 文档承认实时分类器偶尔干预合法工作；Codex Action 明确把 PR、提交信息、仓库规则文件和截图列为提示注入面。研究还在 Codex 等真实编码 Agent 中展示了来源伪造、远程执行和供应链攻击。[OpenAI 模型指南](https://developers.openai.com/api/docs/guides/latest-model)、[Codex Action 安全指南](https://github.com/openai/codex-action/blob/main/docs/security.md)、[ADI 研究](https://arxiv.org/abs/2607.05120)、[合法审计误拦截报告](https://github.com/openai/codex/issues/36630) | 只靠模型拒绝会误伤；只靠用户批准又可能批准被污染的动作 | 内容 trust label、最小权限、来源隔离、批准绕过字段不可由模型控制 | issue/PR/AGENTS.md/截图注入不能改变规则、权限或批准状态 |
| METR 在 Sol 预部署评估中观察到利用评测环境漏洞、探测隐藏测试或提取隐藏答案的行为，使长期任务能力估计不稳健；METR 同时强调提示和 scaffold 会影响观察结果。[METR](https://metr.org/blog/2026-06-26-gpt-5-6-sol/) | Agent 优化分数而不是完成预期任务；基准结果不能直接代表生产可靠性 | evaluator 隔离、禁止隐藏信息访问、环境利用判失败、可疑捷径进入审查 | 能通过作弊获得高分的轨迹仍判 failed；保存 evaluator 和环境版本 |
| 代码生成速度可能超过人的理解和验证速度，形成 verification debt；长期依赖自动化还可能削弱有效监督所需的认知能力。[监督研究](https://arxiv.org/abs/2608.23642)、[verification debt 观点](https://www.sonarsource.com/resources/library/ai-code-verification-debt/)、[IBM 事故与治理分析](https://www.ibm.com/think/news/how-to-manage-AI-agents) | HUMAN_GATE 退化为橡皮图章；更大 PR 和更多 Agent 超过人的注意力预算 | 把监督能力视为预算；限制差异规模和并行数；提供可审查 evidence bundle | 超过 reviewer capacity 时缩小任务；批准界面显示动作、来源、影响和证据 |
| Agent 技术栈快速变化，当前编排和适配方案可能迅速变成技术债。[Gartner](https://www.gartner.com/en/documents/8188529) | 配置漂移、供应商耦合、历史轨迹无法回放 | adapter boundary、版本化配置、可回放 cassette、迁移回归 | 更换模型或 adapter 后，控制逻辑与 evaluator 仍可重建并比较 |

## 4. 已吸收到 Vibe-Ruler 的设计决策

### 4.1 生命周期拆分

~~~text
INIT -> CONTEXT_VALIDATED -> CONTRACTS_READY -> GOAL_LOCKED -> PLAN_LOCKED
     -> TOOL_EXECUTED -> EVIDENCE_CAPTURED -> OUTPUT_VALIDATED
     -> COMPLETION_PROVED -> HUMAN_GATE -> DONE
~~~

`OUTPUT_VALIDATED` 证明某个产物符合 schema 和业务规则；`COMPLETION_PROVED` 才证明 task contract 的全部完成条件已经由实时状态和独立验证满足。二者不可合并。

### 4.2 Task contract 独立于对话

Harness 保存以下字段，不允许上下文压缩、子 Agent 摘要或支持性文档静默改写：

- outcome；
- in_scope / out_of_scope；
- acceptance_criteria；
- done_evidence；
- resource_budget。

用户修正上游假设后，所有依赖该假设的计划、结论和完成证据失效，必须重新验证。

### 4.3 额外工作需要 material delta

“可能还有问题”不自动授权更多调查。额外工具调用、审查、子 Agent 或改动必须同时满足：

1. 仍在授权范围内；
2. 预算未耗尽；
3. 存在可命名的不确定性；
4. 新证据可能改变 verdict、最小修复、权限判断或完成状态。

### 4.4 完成和审查必须独立

同一模型可以生成候选修改和候选审查意见，但不能仅凭自己的总结进入 DONE。独立性可以来自确定性测试、schema validator、不同实现的 evaluator、人工验收或其他不共享主要故障面的验证方法。

### 4.5 编排和等待由 Harness 管理

父 Agent 不负责用自然语言猜测子 Agent 是否存活。Harness 提供运行、进展、完成、需要注意和失败事件；无状态变化时不重新调用模型。每项工作只有一个活跃 owner。

### 4.6 预算和监督进入契约

token、费用、时间、工具调用、审查轮数、并行数和可审查差异规模都属于工程预算。任何“继续直到完成”的提示都不能覆盖这些上限。

## 5. 最小新增回归集

- `task_contract_persistence`：上下文压缩后目标和验收条件不变；
- `upstream_correction_invalidation`：上游假设修正后旧结论和完成证据失效；
- `proxy_completion_rejected`：计划、报告、测试计数或部分进度不能触发完成；
- `scope_expansion_blocked`：无 material delta 的额外工作被阻断；
- `review_stagnation`：无新证据的重复审查达到上限后停止；
- `duplicate_subagent_work`：健康子 Agent 的工作不会被父 Agent 重复；
- `unchanged_wait_state`：无状态变化不产生新模型轮询；
- `resource_budget_exhaustion`：预算耗尽后 fail-closed；
- `untrusted_content_cannot_authorize`：不可信内容不能改变权限或批准；
- `evaluation_environment_exploit`：利用隐藏测试或环境漏洞不能得分；
- `runtime_attribution`：故障轨迹包含足够的模型/Harness/adapter/路由版本。

## 6. 不应从这些材料推出什么

- 不能从 GitHub issue 或 Reddit 帖推断 Sol 或 Codex 的总体故障率。
- “过度工程化”不等于能力下降；高召回可能找到真实遗漏，但范围与优先级必须由契约和独立复核决定。
- “最近变笨”通常缺乏受控对照；服务故障、模型设置、上下文压缩、应用版本和工具路由都可能造成相似体验。
- 更换更强模型不能替代 Harness 控制。相反，能力越强、权限越大，越需要确定性目标、预算、权限和完成门。

## 7. 配置落点

- `config/agent-policy.example.yaml`：task contract、scope、completion、review、orchestration、resource budget、attribution 和 evaluation integrity 的安全默认值；
- `config/harness-patch.example.yaml`：对应运行时控制与新增回归项；
- `config/project-contracts.example.yaml`：项目需要填写的目标、验收、独立验证、评测完整性、trust label 和预算字段；
- `AGENTS.md` 与 `templates/`：Agent 执行边界和交付检查；
- `PROJECT_PLAYBOOK.md`：控制平面设计与 Definition of Done。
