# Vibe-Ruler 项目运行手册

这是一套面向 Agent 工程的通用运行手册。它把自然语言目标转换为有契约、有边界、有证据的可回放执行过程。

## 1. 目标与基本原则

Vibe-Ruler 关注的不是让 Agent 更“会说”，而是让 Agent 的行动可控、结论可核验、失败可复盘、经验可复用。

四条基本原则：

1. 先读当前真相，再制定计划；
2. 先固定契约，再允许执行；
3. 先保存证据，再输出结论；
4. 先通过验证和人工门，再进行外部写入。

不要把 prompt 中的一句“请谨慎操作”当作权限系统、状态机或 evaluator。

## 2. Evidence-first 执行循环

每个实质性任务都按以下循环推进：

~~~text
读取规则与当前真相
  -> 检查五类契约
  -> 固定基线与验收标准
  -> 提出可证伪的假设
  -> 只改变一个主要变量
  -> 执行受控工具
  -> 保存证据与产物 lineage
  -> 运行 evaluator / 回放 / 故障注入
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

## 4. Harness 控制平面

### 4.1 状态由 Harness 持有

推荐生命周期：

~~~text
INIT
  -> CONTEXT_VALIDATED
  -> CONTRACTS_READY
  -> PLAN_LOCKED
  -> TOOL_EXECUTED
  -> EVIDENCE_CAPTURED
  -> OUTPUT_VALIDATED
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
- 同一轨迹的 replay。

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
| Agent | 解释目标、提出计划、调用已允许的工具、引用证据、报告不确定性 |
| Harness | 管状态、权限、工具、重试、超时、schema、checkpoint、审计和停止 |
| Evaluator | 用固定规则产生可比较的判断 |
| 人 | 确认目标、批准高风险动作、处理契约冲突、接受或拒绝发布 |

当模型的建议与契约、测试或真实产物冲突时，以可验证证据和权限边界为准。

## 10. Definition of Done

一个任务只有同时满足以下条件才算完成：

1. 目标、范围和五类契约已明确；
2. 关键动作经过 Harness 的受控状态；
3. 重要结论有证据指针；
4. 输出通过 schema 和项目验证；
5. 正常、失败、拒绝、重试和回放路径有回归证据；
6. 失败边界、停止原因和重开条件已记录；
7. 公共资产通过秘密和开源边界检查；
8. 外部写入已得到明确授权，或明确说明尚未执行。
