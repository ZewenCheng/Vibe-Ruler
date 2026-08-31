# Human Review Card / 人工审议卡

> Copy one card per decision. Keep evidence pointers concise and secret-free. Do not paste credentials, private paths, raw private data, or hidden evaluation material.
>
> 每个关键决定复制一张。证据指针应简短且不含秘密；不要粘贴凭证、私人路径、原始私有数据或隐藏评测内容。

## 1. Identity / 身份

- Review ID / 审议编号：
- Task or run ID / 任务或运行编号：
- Reviewer / 审阅者：
- Date / 日期：
- Review budget / 审议预算：

## 2. Decision contract / 决策契约

- Decision to make / 要做的决定：
- Original question / 原问题：
- In scope / 范围内：
- Out of scope / 范围外：
- Cost of a wrong decision / 错误决定的代价：
- Required evidence / 所需证据：

## 3. Delta and provenance / 差异与来源

- Baseline / 基线：
- Single intended change / 预期唯一变量：
- Actual changed artifacts / 实际变更产物：
- Data, code, config, environment versions / 数据、代码、配置、环境版本：
- Agent-generated parts / Agent 生成部分：
- Human-authored or independently generated parts / 人工或独立生成部分：

## 4. Claim-evidence ledger / 主张—证据表

| Claim / 主张 | Type / 类型 | Direct evidence / 直接证据 | Counterevidence or alternative / 反证或替代解释 | Boundary / 边界 | Decision / 决定 |
| --- | --- | --- | --- | --- | --- |
|  | fact / observation / inference / recommendation / unknown |  |  |  |  |

## 5. Independent check / 独立检查

- Metric recomputed, source verified, or test rerun / 重算指标、核对来源或复跑测试：
- Method / 方法：
- Result / 结果：
- Shared failure mode with the generator / 与生成者共享的故障面：

## 6. Experiment gates / 实验四道门

### Integrity / 完整性

- [ ] Same evaluator, split, and baseline / 同一评估器、切分和基线
- [ ] Run identity and artifacts match / 运行身份与产物匹配
- [ ] Leakage and silent failures checked / 已检查泄漏和静默失败
- [ ] Minimal replay possible / 可最小回放

### Effect / 效应

- Effect size / 效应量：
- Fold, seed, and slice stability / fold、seed、slice 稳定性：
- Resource and complexity delta / 资源与复杂度差异：

### Mechanism / 机制

- Predicted slice behavior / 预期切片行为：
- Ablation or negative control / 消融或负对照：
- Simpler alternative explanation / 更简单的替代解释：

### Boundary / 边界

- Failure cases / 失败案例：
- Sensitivity / 敏感性：
- Generalization risk / 泛化风险：
- Rollback / 回滚方式：

## 7. Strongest objection / 最强反对意见

- Objection / 反对意见：
- Evidence considered / 已考虑证据：
- Why it changes or does not change the decision / 为何改变或不改变决定：

## 8. Verdict / 裁决

- Verdict / 裁决：`ACCEPT | ACCEPT_WITH_CONDITIONS | NEEDS_EVIDENCE | REJECT | REVIEW_BLOCKED`
- Confidence / 置信度：
- Conditions and boundaries / 条件与边界：
- Negative evidence retained / 保留的否定证据：
- Next action / 下一步：
- Reopen condition / 重开条件：

## 9. Human gate / 人工门

- External action requested / 请求的外部动作：
- Authorized scope / 授权范围：
- Authorization evidence / 授权证据：
- Executed result / 执行结果：
