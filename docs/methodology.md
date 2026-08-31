# Vibe-Ruler 通用方法论

## 1. 从项目经验到方法论

Vibe-Ruler 的出发点不是总结“某个 Agent 用了哪些 prompt”，而是追问：当 Agent 进入真实工程后，哪些责任没有被任何组件明确承担？这些空白通常正是 Harness 的短板。

| 项目中反复出现的现象 | 根因 | 通用抽象 | 应留下的证据 |
| --- | --- | --- | --- |
| 模型循环、跳阶段或提前宣称完成 | 流程状态隐含在对话中 | Harness-owned state machine | 状态转换轨迹、停止码 |
| 长任务生成大量计划/报告却丢失真正交付物 | 目标与完成条件只存在于可压缩对话 | Persistent task contract + completion proof | 目标版本、实时产物状态、逐项验收结果 |
| 发现边界情况后不断扩大修改 | 模型同时决定发现、优先级和范围 | Scope/material-delta boundary | 范围判定、差异预算、被拒绝的额外工作 |
| 实现与自审互相推翻形成循环 | 生成者兼任唯一最终验收者 | Bounded independent review | review cycle、finding ID、新证据摘要 |
| 父 Agent 重复健康子 Agent 或频繁轮询 | 编排和等待仍由模型推理 | Event-driven orchestration | work owner、状态事件、等待与重复抑制记录 |
| 模型、Harness、adapter 与路由故障混淆 | 缺少运行时版本和边界遥测 | Attribution boundary | 模型/Harness/adapter/route/compaction 版本 |
| 字段缺失时仍然继续执行 | 没有输入/输出契约和 fail-closed | Contract gate | 契约版本、校验结果 |
| 不同模型/工具耦合在主流程 | 适配层和控制层混在一起 | Adapter boundary | adapter 输入/输出 schema |
| 超时后重试造成重复文件或重复记录 | 没有幂等键和 checkpoint | Idempotent retry boundary | run ID、attempt、产物摘要 |
| 工具返回一段文字就被当成事实 | 工具输出和系统规则没有隔离 | Untrusted tool-result boundary | 原始结果摘要、验证结果 |
| 失败只留下最终错误 | 没有追加式实验/运行台账 | Negative-evidence ledger | 失败原因、停止范围、重开条件 |
| 一次分数被描述为“提升” | evaluator、切分或基线变化 | Comparable evaluation contract | evaluator 版本、基线、重复结果 |
| Agent 利用隐藏测试或评测环境捷径 | evaluator 与执行环境没有隔离 | Evaluation-integrity boundary | 隐藏信息访问、环境利用和可疑捷径记录 |
| 产出速度超过人工审查能力 | HUMAN_GATE 没有监督容量约束 | Oversight budget | 差异规模、并行数、审查时长和拒绝率 |
| 新任务重复踩旧坑 | 知识只留在聊天记录 | Project memory layer | topic、决策、失败边界 |
| 本地配置、路径或凭证进入公共仓库 | 开源边界在最后一步才检查 | Secret/open-source guard | 扫描结果、忽略规则 |
| 回放因时间和临时目录不同而失效 | 不可控依赖混入判定 | Deterministic replay | cassette、固定时间源、输入快照 |
| 结构化结果渲染错误 | 数据表示和消费者约定不一致 | Representation contract | schema、序列化回归、独立渲染测试 |

方法论的价值在于：同一个问题至少要对应一个控制点、一个公共配置字段和一个可以失败的回归测试。只有写在说明里的原则，没有控制点和测试，不算补丁。

## 2. 最小可行护栏层

如果现有 Harness 很薄，不必一次重写全部系统。优先接入以下六个控制点：

1. Contract gate：五类契约缺失则 blocked；
2. State gate：状态由 Harness 持有，模型不能任意跳转；
3. Tool gate：allowlist、输入 schema、超时和 untrusted output；
4. Evidence gate：重要结论没有证据就不能变成 validated；
5. Output gate：schema/业务校验通过后才原子写入；
6. External gate：发布、推送、提交、删除和消息发送前进入 HUMAN_GATE。

之后再加 replay、fault injection、lineage、知识沉淀和子群体评测。这种顺序能先关闭最危险的权限和事实漏洞，再提升可复现性。

对长任务、可写工具或多 Agent 流程，还必须加入四个控制：持久化 task contract、独立 completion gate、范围/资源预算，以及事件驱动编排。否则状态机只能说明“流程走到了哪”，不能证明“做的是用户要的事”。

## 3. 状态机设计配方

### 3.1 状态要表达可验证条件

不要只写“分析中”“处理中”。一个可用状态至少要回答：

- 进入前必须满足什么；
- Harness 允许调用哪些工具；
- 本阶段最多尝试几次；
- 成功必须产生什么证据；
- 失败如何分类；
- 下一状态是什么；
- 是否需要人工授权。

推荐的通用阶段：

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

HUMAN_GATE 不是所有任务都必须经过；但只要动作影响外部系统、公共仓库、第三方数据、用户账号或不可逆状态，就不应省略。

### 3.2 状态转换是唯一控制入口

模型的自由文本、工具输出和外部资料都不能直接触发状态转换。它们先进入候选动作或观察值，再由 Harness 根据契约、权限和验证结果决定是否转换。

## 4. 证据链设计配方

### 4.1 结论必须能回指

每个重要结论都应能回指到：

~~~text
结论
  <- 验证结果
      <- 工具动作 / 测试 / evaluator
          <- 输入快照或产物
              <- run_id 与版本
~~~

可以使用 EvidenceBundle、数据库记录或结构化日志实现；实现形式可以不同，但不能只有一段无法定位来源的摘要。

### 4.2 区分事实、推测和决定

- observation：直接从输入或工具结果中验证的观察；
- hypothesis：尚未验证、需要实验或人工确认的推测；
- decision：基于证据和契约作出的动作选择；
- claim：面向用户的结论，必须携带证据状态。

将这四类内容混在一个 prompt 或一个 Markdown 段落里，会让未验证推测逐渐变成“项目真相”。

## 5. 工具与模型边界

### 5.1 Agent 适合做什么

Agent 适合解释目标、提出计划、选择已允许的工具、总结已验证证据和暴露不确定性。

### 5.2 Harness 必须做什么

Harness 必须控制 task contract、状态、范围、权限、工具顺序、输入校验、预算、超时、重试、等待、checkpoint、输出 schema、独立完成证明、停止和审计。不要把这些责任退回给“更强的模型”。

### 5.3 Adapter 负责什么

模型、检索、视觉、数据库或第三方服务都通过 adapter 进入 Harness。Adapter 负责协议转换、版本、超时、错误分类和最小输出；它不能绕过 Harness 的权限和证据门。

### 5.4 更强模型的控制原则

更强的搜索、推理和持续执行能力可能同时增加候选发现、改动规模和错误作用半径。Harness 应把“发现问题”“决定是否值得处理”“执行修改”“证明完成”拆成不同权限：Agent 可以发现和建议，项目契约决定范围，受控工具执行，独立验证器决定是否满足完成条件。

计划、报告、缓存、测试数量和评审数量都是 proxy artifacts。除非它们本身就是 outcome，否则只能进入证据链，不能触发 DONE。

## 6. 重试、失败与回放

### 6.1 重试是有条件的

重试只有在错误可分类、预算未耗尽、权限未改变、输入未漂移且动作可幂等时才成立。契约未知、schema 不明或证据不存在时，应 blocked 而不是重试。

### 6.2 失败要保留否定证据

一个可复盘的失败至少包含：

- run ID 和版本；
- 输入摘要；
- 已执行的工具与尝试次数；
- 错误类别和原始错误摘要；
- 已排除的假设；
- 停止范围；
- 重新开启所需的条件。

这比把失败目录清空、只保留最后一行 traceback 更有价值。

### 6.3 回放要固定外部变量

固定输入快照、随机种子、时间源、临时目录映射、工具响应 cassette、模型/adapter 版本和 evaluator 版本。回放的目标不是保证每个模型 token 一样，而是让控制逻辑和判定上下文可重建。

## 7. 评测方法

评测先回答“是否可比”，再回答“是否更高”：

1. 基线和唯一变量是否固定；
2. evaluator 版本是否相同；
3. 输入切分和随机种子是否相同；
4. 是否有失败率、资源和延迟指标；
5. 是否需要重复运行或多次判定；
6. 是否需要看子群体、边界样本或对象级差异；
7. 是否保留否定证据和停止范围。

评测还要隔离隐藏 evaluator 与执行环境。Agent 自报成功不计分；利用评测环境漏洞、读取隐藏答案或绕过任务约束的轨迹，即使得到更高表面分数，也应判为 failed 并保留证据。

没有这些前提时，结果可以记录为 probe 或 candidate，但不能写成 validated improvement。

## 8. 两层知识沉淀

项目层知识解决“现在这个工程是什么状态”；外部知识层解决“哪些方法已经成熟到值得跨项目复用”。两层都只保存压缩后的真相，不做全量镜像。

推荐晋级条件：

~~~text
单次发现
  -> 有证据的观察
  -> 可复现的结论
  -> 记录适用边界
  -> 有回归测试或防复发约束
  -> 才晋级为通用方法
~~~

Obsidian 只是可选的外部知识层，不是 Harness 的控制平面。默认 explicit_only，避免 Agent 在没有明确要求时自动改写个人知识库。

## 9. 开源边界

一个方法论仓库应公开规则、模板、字段和验证思路；不应公开实际凭证、个人路径、真实数据、私有附件、模型权重、内部 URL 或运行缓存。

发布前的最小检查：

~~~text
配置解析
秘密扫描
忽略规则命中
git diff --check
文档链接与模板路径
失败/拒绝/回放回归
~~~

## 10. 成熟度分级

| 等级 | 特征 | 最低要求 |
| --- | --- | --- |
| L0 | Prompt 驱动，工具和状态隐含 | 只能用于低风险探索 |
| L1 | 有规则和 allowlist | 有权限边界、停止条件、输出校验 |
| L2 | 可验证 Harness | 五类契约、task contract、独立 completion proof、证据链、预算、幂等、失败台账、固定 evaluator |
| L3 | 可回放工程系统 | 事件驱动编排、评测完整性、runtime attribution、replay、故障注入、lineage、版本化知识和人工门 |

不要因为写了配置模板就宣称达到 L2/L3。等级由真实运行证据决定。

## 11. Review checklist

### 任务前

- [ ] 目标、范围和风险已明确；
- [ ] outcome、in/out scope、acceptance criteria、done evidence 和资源预算已固定；
- [ ] 五类契约已填或明确 blocked；
- [ ] 当前代码、测试、配置和知识已检索；
- [ ] 基线、唯一变量和 evaluator 已固定。

### 执行中

- [ ] 状态转换由 Harness 控制；
- [ ] 工具在 allowlist 内且输入已校验；
- [ ] 工具输出被当作不可信数据；
- [ ] run ID、尝试、产物和证据已记录；
- [ ] 重试不改变权限且不会重复写入。
- [ ] 额外工作存在 material delta，审查与并行未超过预算；
- [ ] 无变化等待不进入模型，健康子任务没有被重复；

### 交付前

- [ ] 输出通过 schema 与业务校验；
- [ ] completion proof 来自实时状态和独立验证，而不是 Agent 自报或代理指标；
- [ ] 正常、失败、拒绝、回放路径有回归证据；
- [ ] 失败边界与重开条件已记录；
- [ ] 秘密扫描和开源边界检查通过；
- [ ] 外部动作已授权或明确未执行。
