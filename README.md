# Vibe-Ruler

面向 AI 编程 Agent 的通用工程方法论与 Harness 政策补丁：把“能跑一次”的 Agent，约束成可验证、可回放、可审计的工程系统。

English version: [README.en.md](README.en.md)

## 这是什么

Vibe-Ruler 不是新的模型、提示词集合或完整 Harness runtime。它是一套可以叠加到现有 Agent 工程上的规则、契约、配置和模板，用来补足常见 Harness 的工程空白：

- Agent 可以提出计划，但不能自行决定状态机、权限、重试上限或完成条件。
- 每次任务的 outcome、范围、验收门、完成证据和资源预算由 Harness 保存为独立 task contract，不依赖模型记忆。
- 工具输出一律视为不可信证据，必须经过校验后才能进入结论。
- 契约未知时默认阻断，而不是让模型猜测并继续执行。
- 每个重要结论都要能指向输入、工具调用、产物或评测结果。
- 失败、否定证据和停止原因必须保留，不能只记录成功路径。
- 外部写入、发布、推送、提交和消息发送必须经过明确的人类授权。

它来自真实 Agent/Harness 项目中反复出现的故障：状态由模型隐式管理、重试造成重复写入、schema 漂移、上下文过期、工具结果注入、实验不可复现，以及知识只停留在聊天记录中。这里把这些经验抽成通用方法论，作为一个可复制的“护栏层”。

## 核心工作模型

### Agent、Harness、Evidence 的分工

| 层 | 负责什么 | 不应负责什么 |
| --- | --- | --- |
| Agent | 理解目标、提出计划、解释已验证事实 | 自行扩大范围或权限、绕过契约、证明自己的完成 |
| Harness | task contract、状态机、工具调度、预算、重试、等待、权限、停止条件 | 把自由文本当作事实、重复健康子任务或无限循环 |
| Evidence | 输入快照、工具结果、产物摘要、评测、错误与时间线 | 替模型补写不存在的证据 |
| Project memory | 当前真相、决策、失败边界、后续路线 | 复制秘密、缓存、大型二进制或完整日志 |

### 默认生命周期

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
  -> HUMAN_GATE (仅外部写入或高风险动作)
  -> DONE

任一阶段失败 -> FAILED
契约不明确、证据不足或权限不足 -> BLOCKED
~~~

状态必须由 Harness 持有；模型只能请求下一步动作。每个状态都应有进入条件、允许的工具、最大尝试次数、产物和退出条件。

## 它补哪类 Harness 短板

| 常见短板 | Vibe-Ruler 补丁 | 最小回归证据 |
| --- | --- | --- |
| 目标漂移、代理指标替代交付或过早完成 | task contract、`GOAL_LOCKED`、独立 `COMPLETION_PROVED` | 部分进度、报告或仍在运行的进程不能触发 DONE |
| 过度工程化或范围膨胀 | in/out scope、material-delta gate、差异与资源预算 | 无价值的新边界情况不能扩大修改 |
| 自审反复推翻自己的修改 | 审查轮数上限、同一发现需新证据、独立最终验证 | 无新 evidence delta 的审查循环会停止 |
| 多 Agent 重复劳动或等待烧 token | 唯一 owner、事件驱动等待、无变化不进模型 | 健康子任务不被重复，无状态变化不产生模型 turn |
| 模型、应用、路由和工具故障混为一谈 | 版本化 attribution trace | 归因不足时报告 boundary failure |
| schema 漂移或字段缺失 | 五类契约、JSON/YAML schema、fail-closed | 缺字段时状态为 blocked |
| 重试导致重复写入 | run ID、幂等键、checkpoint、原子写入 | 同一 run 重放不会生成重复产物 |
| 工具结果污染上下文 | 工具输出标记为 untrusted data，并单独验证 | 注入式文本不会改变权限或规则 |
| 上下文过期、经验丢失 | preflight 搜索项目真相，使用 cairn 记录结论 | 新任务能定位当前规则和未决项 |
| 失败只剩一句“失败了” | 追加式台账、否定证据、停止范围和重启条件 | 可以解释为什么停止以及何时重开 |
| 评测不可比 | 固定 evaluator、种子、数据切分、回放轨迹 | 同一输入能重建同一判定上下文 |
| Agent 利用隐藏测试或评测环境捷径 | evaluator 隔离、环境利用判失败 | 高分作弊轨迹仍被拒绝 |
| 产出超过人的监督能力 | reviewer capacity、差异和并行预算 | 超出可审查范围时缩小或停止任务 |
| 秘密或私有资产误入开源仓库 | secret guard、.gitignore、发布前扫描 | API key、cookie、权重和数据不会入 Git |
| 未授权网络或发布 | permission contract + human gate | 未授权时调用被拒绝且有审计记录 |

## 仓库内容

~~~text
AGENTS.md                         Agent 执行规则
PROJECT_PLAYBOOK.md               通用项目运行手册
DESCRIPTION.md                    GitHub Description 中英底稿
config/
  agent-policy.example.yaml       Agent 与权限总策略
  harness-patch.example.yaml      Harness 补丁开关与验收项
  project-contracts.example.yaml  五类项目契约模板
  knowledge-capture.example.json  本地 Obsidian 配置模板
  README.md                       配置字段与部署说明
templates/
  AGENTS.md                       可复制的项目规则起始模板
  PROJECT_PLAYBOOK.md             可复制的项目手册起始模板
  cairn/                          项目知识层模板
  human-review-card.md            可复制的中英双语人工审议卡
docs/
  methodology.md                  中文方法论与经验映射
  methodology.en.md               English methodology
  agent-failure-patterns-2026-08.md     2026 年 8 月 Agent 弊端与控制映射
  agent-failure-patterns-2026-08.en.md  English failure-pattern mapping
  human-review-for-agent-research.md     科研与 Kaggle 人机协作及人工审议
  human-review-for-agent-research.en.md  English human-review workflow
.gitignore                        开源边界与本地秘密保护
~~~

本仓库有意不包含模型权重、数据集、API key、真实 Obsidian vault、运行缓存或某个赛事/业务的专用代码。

## 部署到已有 Agent 工程

Vibe-Ruler 的“部署”是把规则和控制点接入已有 Harness，不是启动一个服务。建议按以下顺序执行。

### 1. 复制规则并合并现有约定

将根目录的 AGENTS.md 和 PROJECT_PLAYBOOK.md 复制到目标工程根目录。若目标工程已有同名文件，先合并范围、语言、测试和发布规则，不要直接覆盖。

Unix/macOS：

~~~bash
cp AGENTS.md /path/to/project/AGENTS.md
cp PROJECT_PLAYBOOK.md /path/to/project/PROJECT_PLAYBOOK.md
mkdir -p /path/to/project/config
cp config/agent-policy.example.yaml /path/to/project/config/agent-policy.yaml
cp config/harness-patch.example.yaml /path/to/project/config/harness-patch.yaml
cp config/project-contracts.example.yaml /path/to/project/config/project-contracts.yaml
~~~

Windows PowerShell：

~~~powershell
Copy-Item AGENTS.md C:\path\to\project\AGENTS.md
Copy-Item PROJECT_PLAYBOOK.md C:\path\to\project\PROJECT_PLAYBOOK.md
New-Item -ItemType Directory -Force C:\path\to\project\config | Out-Null
Copy-Item config\agent-policy.example.yaml C:\path\to\project\config\agent-policy.yaml
Copy-Item config\harness-patch.example.yaml C:\path\to\project\config\harness-patch.yaml
Copy-Item config\project-contracts.example.yaml C:\path\to\project\config\project-contracts.yaml
~~~

### 2. 先填契约，再允许 Agent 执行

编辑 config/project-contracts.yaml，明确 input、validation、evaluation、output、permission 五类契约，并填写每次任务需要的 outcome、范围、验收门、完成证据和预算。任何 status: unknown 都应保持为 blocked；不要为了让流程先跑起来而填入猜测。

至少要写清楚：

- 输入来源、schema、大小/格式边界和脱敏要求；
- 验证命令、固定 evaluator、数据切分、种子和通过阈值；
- 输出 schema、目标目录、原子写入和覆盖策略；
- 哪些工具可用、哪些动作必须人工批准；
- 失败时保留什么证据，以及什么条件允许重试或重开。
- 如何用实时产物状态和独立验证器生成 completion proof；
- token、费用、时间、工具调用、审查轮数、并行数和人工监督容量上限。

### 3. 初始化项目知识层

将 templates/cairn/ 复制为目标项目的 .cairn/ 或项目约定目录，并先填写 config.yaml、ROADMAP.md、LOG.md。知识层只保存当前真相、决策理由、失败边界和证据指针，不保存秘密与大文件。

### 4. 把控制项接进 Harness

在已有 Harness 中实现或映射以下控制点：

1. 入口 preflight：读取规则、契约和当前知识；
2. 固定 task contract，并在用户修正上游假设时使依赖状态失效；
3. 明确状态转换，把 OUTPUT_VALIDATED 与 COMPLETION_PROVED 分开；
4. 工具 allowlist、trust label、输入 schema、超时和最大尝试次数；
5. 有限审查、事件驱动等待、唯一工作 owner 和资源预算；
6. 每次关键动作写入 run ID、输入摘要、输出摘要、版本归因和证据指针；
7. 输出先 schema 校验，再原子写入和独立完成证明；
8. 外部写入前暂停到 HUMAN_GATE；
9. 失败写入追加式台账，并保留否定证据；
10. 运行范围、循环、预算、评测完整性、回放与故障注入测试，验证失败时确实 fail-closed。

### 5. 可选接入 Obsidian

如果团队使用 Obsidian，把 config/knowledge-capture.example.json 复制为本机配置，替换 vault 路径和内容路径；默认使用 explicit_only，只在明确要求时写入外部知识库。不要提交本机 vault 路径、.obsidian 内容、秘密或附件。

### 6. 发布前验证

在目标工程中至少执行：

~~~bash
git diff --check
git status --short
rg -n --hidden "(api[_-]?key|access[_-]?token|password|secret|cookie|private[_-]?key)" . \
  -g "!*.md" -g "!.git/**" -g "!config/*.example.*"
~~~

> **Git 身份核验 tip**：秘密扫描不会发现提交归属错误。创建提交前，用 `git config --show-origin --get-regexp '^user\.(name|email)$'` 检查当前仓库实际生效的配置；创建后、推送前，用 `git show -s --format='%an <%ae> | %aI' HEAD` 核对提交对象。空值、`example.com`、`.local` 或其他占位身份应阻断推送。优先使用代码托管平台提供的隐私 `noreply` 地址，或已与目标账号关联的邮箱；公共模板和日志只记录检查是否通过，不复制命令的真实输出。贡献日历还可能按 UTC 归属日期，详见 [GitHub 的贡献缺失排查](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/troubleshooting-missing-contributions)。

然后运行项目自己的单元测试、schema 测试、最小 smoke run、虚假完成/范围扩张/审查循环/重复子任务/预算耗尽测试、回放测试和权限拒绝测试。只有固定 evaluator、评测完整性和可比证据都存在时，才把结果写成“已验证提升”。

## 配置与扩展原则

- .example 文件只提供安全默认值和字段说明；真实配置放在被忽略的本地文件或环境变量中。
- arbitrary_shell、arbitrary_filesystem、arbitrary_network 默认关闭。
- 允许工具必须有稳定名称、输入 schema、输出边界、超时和审计字段。
- 重试必须按阶段设置上限；重试不是修复契约缺失的办法。
- 自审、多 Agent 并行、等待轮询和长任务必须受显式预算约束；状态未变化时不得重新调用模型。
- 最终完成必须由实时状态和独立验证证明；模型自报成功、计划、报告和测试数量都不是 completion proof。
- 生产 Agent 不应依赖 Codex/GPT 等研发阶段工具；模型适配层应由项目明确配置。
- 子 Agent 只返回“发现、证据、影响、建议、确认状态”；由主 Agent 统一核验后写入知识层。

## 适用范围与限制

它适合已有 Agent、脚本式 Harness、评测流水线和本地知识库的工程化改造。它不会自动替你实现工具沙箱、schema validator、分布式队列或 evaluator；这些仍需接入项目现有 runtime，并用真实测试证明控制项生效。

## 专题指南

- [Agent 辅助科研与 Kaggle 的人类介入和人工审议](docs/human-review-for-agent-research.md)：问题契约、假设台账、Kaggle 验证、四道实验审议门和十五分钟人工审议协议；
- [人工审议卡](templates/human-review-card.md)：记录主张—证据、独立检查、verdict、边界、停止与重开条件。

## License

MIT，见 [LICENSE](LICENSE)。
