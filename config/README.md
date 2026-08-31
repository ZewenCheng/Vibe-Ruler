# Configuration templates / 配置模板

这些文件是无秘密的公开示例，不是可以直接用于生产的最终配置。复制后按项目契约填写，并把真实配置放入被忽略的本地文件或环境变量。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| agent-policy.example.yaml | 总体 Agent、Harness、工具、权限、证据和安全策略 |
| harness-patch.example.yaml | 将补丁接入既有 Harness 时的控制项和验收项 |
| project-contracts.example.yaml | input、validation、evaluation、output、permission 五类契约 |
| knowledge-capture.example.json | 本地 Obsidian 知识沉淀的 profile 模板 |

## 最小接入

~~~text
config/
  agent-policy.yaml
  harness-patch.yaml
  project-contracts.yaml
  knowledge-capture.local.json
~~~

不要把真实文件命名成可提交的 example 文件，也不要把秘密直接写入 YAML/JSON。建议使用：

- 环境变量保存 API key、token 和凭证路径；
- ignored local config 保存机器路径和本地开关；
- secret manager 保存生产凭证；
- public example 只保存字段、策略和安全默认值。

## Fail-closed 约定

project-contracts.yaml 的顶层 status 或任一契约 status 为 unknown 时，Harness 应停止在 blocked。只有项目负责人补齐契约并通过 schema/验证测试后，才能改为可执行状态。

## 目标、完成与预算约定

- `input` 同时承载 task contract：`outcome`、`in_scope`、`out_of_scope`、`acceptance_criteria` 和 `done_evidence`。这些字段应独立于普通对话摘要保存。
- `validation` 区分产物有效与任务完成；只有实时状态和独立验证器都通过时，才能生成 `completion_proof`。
- `evaluation` 明确评测完整性：模型自报成功不计分，禁止读取隐藏 evaluator，并将利用评测环境绕过任务约束判为失败。
- `permission.budgets` 给长任务设置 token、费用、时间、工具调用、审查轮数和并行数预算；任何空白值在生产配置中都应被项目明确填写或保持 blocked。
- `trust_labels_required` 要求 issue、PR、仓库规则文件、截图和工具返回等外部内容默认按 `untrusted` 处理；模型不能控制批准或沙箱绕过字段。

`harness-patch.example.yaml` 中的 objective、scope、completion、review、orchestration、resource 和 attribution 控制需要映射到真实 Harness。只在配置中声明字段而没有运行时强制和回归测试，不构成有效补丁。

## Obsidian 约定

knowledge-capture.example.json 使用 explicit_only：没有明确的外部写入请求时，只允许读取或生成待审阅内容。vaultPath、sourceRoots 和 rulesMirrorPath 必须替换为本机值；不要把真实 vault、.obsidian、附件或个人路径提交到公共仓库。
