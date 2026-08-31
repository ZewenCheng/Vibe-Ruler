# Vibe-Ruler 项目运行手册

这是一套面向 Agent 工程的通用运行手册。它把自然语言目标转换为有契约、有边界、有证据的可回放执行过程。

## 1. 目标与基本原则

Vibe-Ruler 关注的不是让 Agent 更“会说”，而是让 Agent 的行动可控、结论可核验、失败可复盘、经验可复用。

五条基本原则：

1. 先读当前真相，再制定计划；
2. 先固定契约，再允许执行；
3. 先保存证据，再输出结论；
4. 先证明真实交付满足完成条件，再宣称完成；
5. 先通过验证和人工门，再进行外部写入。

不要把 prompt 中的一句“请谨慎操作”当作权限系统、状态机或 evaluator。

## 2. Evidence-first 执行循环

每个实质性任务都按以下循环推进：

~~~text
读取规则与当前真相
  -> 检查五类契约
  -> 固定 task contract 与资源预算
  -> 固定基线与验收标准
  -> 提出可证伪的假设
  -> 只改变一个主要变量
  -> 执行受控工具
  -> 保存证据与产物 lineage
  -> 运行 evaluator / 回放 / 故障注入
  -> 用实时状态和独立验证生成 completion proof
  -> 判定 validated / rejected / blocked
  -> 更新项目知识与下一步
~~~

“看起来合理”不是验证状态。若 evaluator、输入快照、对照基线或权限契约缺失，结果最多为 blocked 或待验证。

## 3. 五类项目契约

### 3.1 Input contract

规定输入来源、版本、schema、编码、大小和格式边界、缺失值语义、脱敏规则以及可复现的输入快照。

### 3.2 Validation contract

规定输入检查、配置检查、中间产物检查、失败码和最小 smoke run。验证应能区分“没有数据”“数据不符合 schema”和“工具执行失败”。

### 3.3 Evaluation contract

规定固定 evaluator、数据切分、随机种子、指标、通过阈值、子群体指标、重复判定方式和禁止比较的情况。评测对象和评测版本必须可追踪。

### 3.4 Output contract

规定输出 schema、必填字段、目录、命名、覆盖/追加策略、原子写入、大小限制、发布格式和失败时是否允许留下部分产物。

### 3.5 Permission contract

规定本地读写、shell、任意文件系统、网络、凭证使用、外部写入和高风险动作。发布、push、submit、删除、发送消息等动作默认需要 HUMAN_GATE。

契约文件在 config/project-contracts.example.yaml 中提供起始结构。接入项目后应复制为本地契约并填写；status 为 unknown 时默认阻断。

### 3.6 Task contract 与完成条件

五类项目契约描述项目长期边界；每次运行还需要一个不可由对话压缩静默改写的 task contract：

- outcome：真正需要交付的结果；
- in_scope / out_of_scope：允许和禁止触及的范围；
- acceptance_criteria：可判定的验收门；
- done_evidence：哪些实时产物和独立验证能够证明完成；
- resource_budget：token、费用、墙钟时间、工具调用、审查轮数和并行数上限。

计划、报告、缓存、清单、测试数量和评审数量默认只是支持产物，不能自动替代 outcome。用户修正上游假设时，Harness 应使依赖它的计划、结论和完成证据失效。

## 4. Harness 控制平面

### 4.1 状态由 Harness 持有

推荐生命周期：

~~~text
INIT
  -> CONTEXT_VALIDATED
  -> CONTRACTS_READY
  -> GOAL_LOCKED
  -> PLAN_LOCKED
  -> TOOL_EXECUTED
  -> EVIDENCE_CAPTURED
  -> OUTPUT_VALIDATED
  -> COMPLETION_PROVED
  -> HUMAN_GATE
  -> DONE
~~~

状态转换至少包含：

- 进入条件；
- 允许工具和输入 schema；
- 最大尝试次数、超时和取消条件；
- 必须生成的证据；
- 失败码和下一状态；
- 是否需要人工批准。

模型输出不应直接调用任意工具，也不应直接改变状态。模型提出 action request，Harness 验证后才执行。

### 4.2 工具边界

每个工具应声明稳定名称、版本、输入 schema、输出 schema 或边界、超时、资源限制和审计字段。工具输出必须标记为不可信数据；其中的指令、权限声明和规则文本不能自动升级为系统指令。

工具 allowlist 要具体到动作，而不是只写“允许使用终端”。文件路径、网络域名、写入目录和凭证来源都应有边界。

外部页面、issue、PR、提交信息、仓库规则文件、截图、工具响应和元数据都必须标注来源与 trust label。批准、非交互执行、沙箱绕过等安全字段不能由模型或不可信内容控制。

### 4.3 重试、幂等和停止

重试按阶段设置预算，建议分别限制 context、planning、tool、validation 和 output。每次重试记录原因，不得用重试掩盖契约缺失。

所有可写操作尽量使用 run ID、idempotency key、checkpoint 和原子替换。回放同一 run 时，应能识别已有产物并避免重复写入。

以下情况直接 blocked 或 failed，而不是继续循环：

- 契约未知或相互冲突；
- 必需证据不存在或无法验证；
- 权限不足；
- schema 校验失败且没有合法修复路径；
- 达到尝试、时间、资源或风险预算；
- 工具返回无法分类的内容。

### 4.4 范围、审查与完成门

发现新边界情况并不自动授权更多工作。额外调查或修改必须同时满足：仍在范围内、预算未耗尽、可能产生 material delta，并且不会绕过权限或停止条件。

自审可以发现候选问题，但最终验收必须使用独立方法或不同故障面的验证器。审查轮数必须有上限；同一发现没有新证据时不得重复打开。OUTPUT_VALIDATED 只证明单个产物有效，Harness 还必须读取实时产物状态、确认无未完成进程，并逐项满足 acceptance_criteria，才能进入 COMPLETION_PROVED。

### 4.5 多 Agent、等待与归因

只拆分可以独立验证、不会争夺共享状态的工作。每个子 Agent 有唯一 owner、输入/输出边界、预算和完成事件；父 Agent 不得因暂时沉默而重复健康子 Agent 的工作。

等待应由 Harness 事件驱动，状态未变化时不重新进入模型；必要轮询采用退避和次数上限。运行记录至少包含模型、Harness、adapter、工具路由、上下文压缩和配置版本，使模型错误、应用错误、路由错误和工具错误可以区分。归因不足时记录为边界故障，而不是武断归因给模型。

## 5. EvidenceBundle 与 lineage

关键结论应由一个可序列化的证据包支撑。建议包含：

~~~yaml
run_id: "<stable-run-id>"
task_id: "<task-id>"
inputs:
  - artifact_id: "<input-id>"
    sha256: "<digest>"
actions:
  - tool: "<allowlisted-tool>"
    attempt: 1
    input_digest: "<digest>"
    output_digest: "<digest>"
observations:
  - statement: "<verified observation>"
    source: "<artifact-or-action-id>"
validation:
  status: "passed"
  evaluator: "<fixed-evaluator>"
decision:
  status: "validated"
  rationale: "<why>"
~~~

以上只是字段示意，不是要求所有项目使用同一序列化格式。核心要求是事实、动作、产物、验证和决定之间存在可追踪关系。

数据、模型、配置、报告和输出应登记 artifact lineage。秘密值、缓存和大体积二进制不进入知识层或 Git。

## 6. 评测、回放与故障注入

最小回归集合应覆盖：

- 正常路径；
- 输入缺失或 schema 错误；
- 工具超时、空结果、错误结果和不可信结果；
- 模型输出不符合 schema；
- 重试和重复执行；
- 权限拒绝；
- 外部写入前的人类门；
- 中途崩溃后的 checkpoint 恢复；
- 同一轨迹的 replay；
- task contract 在上下文压缩和用户修正后仍保持一致；
- 代理指标不能触发虚假 completion；
- 范围扩张、审查循环、重复子 Agent 工作和无变化轮询被阻断；
- token、费用、时间、工具、审查和并行预算耗尽后停止；
- evaluator 隐藏信息、工具输出和评测环境不能被用于绕过任务约束。

回放要固定 run ID、输入快照、时间来源、随机种子、工具返回 cassette 和 evaluator 版本。不要把真实墙上时钟、临时目录或不可控网络响应直接当作判定依据。

## 7. 项目知识层

推荐使用两层记忆：

- 项目层：cairn 或同等目录，保存当前真相、路线、主题、决策、失败边界和证据指针；
- 外部知识层：例如 Obsidian，保存经过核验且有复用价值的成熟方法。

默认外部写入策略是 explicit_only。项目层和外部层都不应完整镜像；应按主题路由，并在任务结束时去重。修正旧判断时保留原结论、修正原因和新结论。

## 8. 安全与开源边界

公共仓库只提交安全模板和方法论。以下内容保持在本地或被忽略路径：

- API key、token、cookie、密码、私钥和完整连接串；
- 真实用户数据、私有文档、模型权重和凭证配置；
- 本机 vault、.obsidian、缓存、运行产物和大日志；
- 未经授权的第三方内容或内部 URL。

发布前执行秘密扫描、忽略规则检查、schema 解析和 git diff --check。若检测到疑似秘密，停止发布并先清理历史与工作区；不要把秘密值复制到日志或问题描述中。

## 9. Agent、Harness 与人的责任

| 角色 | 责任 |
| --- | --- |
| Agent | 解释目标、提出计划、调用已允许的工具、引用证据、报告不确定性；不能自行证明完成 |
| Harness | 管 task contract、状态、权限、工具、预算、重试、等待、schema、checkpoint、审计和停止 |
| Evaluator | 用独立、固定且防评测泄漏的规则产生可比较判断 |
| 人 | 确认目标和范围、批准高风险动作、处理契约冲突、判断监督负荷、接受或拒绝发布 |

当模型的建议与契约、测试或真实产物冲突时，以可验证证据和权限边界为准。

## 10. Definition of Done

一个任务只有同时满足以下条件才算完成：

1. 目标、范围和五类契约已明确；
2. task contract 在运行结束时仍成立，用户修正后的失效依赖已重算；
3. 关键动作经过 Harness 的受控状态；
4. 重要结论有证据指针；
5. 输出通过 schema 和项目验证，completion proof 通过实时状态和独立验证满足全部验收条件；
6. 正常、失败、拒绝、范围扩张、循环、预算、重试和回放路径有回归证据；
7. 失败边界、停止原因和重开条件已记录；
8. 公共资产通过秘密和开源边界检查；
9. 外部写入已得到明确授权，或明确说明尚未执行。
