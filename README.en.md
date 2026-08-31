# Vibe-Ruler

A reusable engineering methodology and Harness policy patch for AI coding agents: turn an Agent that “works once” into an engineering system that is verifiable, replayable, and auditable.

中文版本：[README.md](README.md)

## What this is

Vibe-Ruler is not a new model, a prompt collection, or a complete Harness runtime. It is a set of rules, contracts, configuration examples, and templates that can be layered onto an existing Agent project to close common engineering gaps:

- The Agent may propose a plan, but it must not own the state machine, permissions, retry budget, or completion criteria.
- The Harness persists each run's outcome, scope, acceptance gates, completion evidence, and resource budget as a task contract outside model memory.
- Tool output is untrusted data and must be validated before it becomes part of a conclusion.
- Unknown contracts fail closed instead of being guessed by the model.
- Every important claim should point to an input, tool call, artifact, or evaluation result.
- Failures, negative evidence, and stop reasons are retained rather than hiding everything except the happy path.
- External writes, publishing, pushing, submitting, and messaging require explicit human authorization.

The methodology comes from recurring failures in real Agent/Harness projects: implicit model-controlled state, duplicate writes after retries, schema drift, stale context, tool-result injection, irreproducible experiments, and knowledge trapped in chat history. Vibe-Ruler extracts those lessons into a reusable guardrail layer.

## Core operating model

### Agent, Harness, and Evidence

| Layer | Owns | Must not own |
| --- | --- | --- |
| Agent | Understand the goal, propose a plan, explain verified facts | Expanding scope or permission, bypassing contracts, proving its own completion |
| Harness | Task contract, state, tool scheduling, budgets, retries, waits, permissions, stop conditions | Treating free text as fact, duplicating healthy work, or looping without bounds |
| Evidence | Input snapshots, tool results, artifact summaries, evaluation, errors, timeline | Inventing evidence for the model |
| Project memory | Current truth, decisions, failure boundaries, next steps | Secrets, caches, large binaries, or full raw logs |

### Default lifecycle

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
  -> HUMAN_GATE (external writes or high-risk actions only)
  -> DONE

Any stage failure -> FAILED
Missing contracts, insufficient evidence, or insufficient permission -> BLOCKED
~~~

The Harness owns state. The model can request an action, but it cannot silently change the state machine. Every state should define entry conditions, allowed tools, a maximum attempt count, artifacts, and exit conditions.

## Which Harness gaps it patches

| Common gap | Vibe-Ruler patch | Minimum regression evidence |
| --- | --- | --- |
| Goal drift, proxy completion, or premature success | Task contract, `GOAL_LOCKED`, independent `COMPLETION_PROVED` | Partial progress, reports, or active processes cannot trigger DONE |
| Overengineering or scope expansion | In/out scope, material-delta gate, diff and resource budgets | Low-value edge cases cannot expand the change |
| Self-review repeatedly reverses its own change | Review-cycle cap, new evidence to reopen, independent final verification | Review loops without an evidence delta stop |
| Multi-agent duplication or token-heavy waiting | Unique owner, event-driven waits, no model turn on unchanged state | Healthy child work is not duplicated; unchanged state creates no model turn |
| Model, application, router, and tool failures are conflated | Versioned attribution trace | Insufficient attribution becomes a boundary failure |
| Schema drift or missing fields | Five contracts, schema validation, fail-closed behavior | Missing fields become blocked |
| Retries create duplicate writes | Run ID, idempotency key, checkpoint, atomic write | Replaying a run does not duplicate artifacts |
| Tool output contaminates context | Mark output as untrusted data and validate separately | Injection text cannot change rules or permissions |
| Stale context and lost experience | Preflight truth search and cairn knowledge records | A new task can locate current rules and open questions |
| Failures collapse into “it failed” | Append-only ledger, negative evidence, stop scope, reopen condition | The stop reason and restart condition are explainable |
| Evaluation is not comparable | Fixed evaluator, seeds, splits, and replay traces | The same input reconstructs the same judging context |
| The Agent exploits hidden tests or the evaluation environment | Evaluator isolation and fail-on-exploit policy | A high-scoring cheating trajectory is rejected |
| Output exceeds human oversight capacity | Reviewer-capacity, diff-size, and parallelism budgets | Work shrinks or stops when it cannot be reviewed |
| Secrets or private assets enter an open repository | Secret guard, gitignore, release scan | Keys, cookies, weights, and data stay out of Git |
| Unauthorized network or publishing | Permission contract plus human gate | The action is rejected and audited without approval |

## Repository contents

~~~text
AGENTS.md                         Agent execution rules
PROJECT_PLAYBOOK.md               General project operating manual
DESCRIPTION.md                    GitHub Description source in both languages
config/
  agent-policy.example.yaml       Agent and permission policy
  harness-patch.example.yaml      Harness patch controls and acceptance checks
  project-contracts.example.yaml  Five-contract project template
  knowledge-capture.example.json  Local Obsidian configuration template
  README.md                       Configuration and deployment notes
templates/
  AGENTS.md                       Copy-ready project rule starter
  PROJECT_PLAYBOOK.md             Copy-ready project manual starter
  cairn/                          Project knowledge-layer templates
  human-review-card.md            Reusable bilingual human-review card
docs/
  methodology.md                  Chinese methodology and experience mapping
  methodology.en.md               English methodology
  agent-failure-patterns-2026-08.md     Chinese August 2026 failure-pattern mapping
  agent-failure-patterns-2026-08.en.md  English failure-pattern mapping
  human-review-for-agent-research.md     Chinese research and Kaggle review workflow
  human-review-for-agent-research.en.md  English human-review workflow
.gitignore                        Open-source boundary and local-secret protection
~~~

This repository intentionally contains no model weights, datasets, API keys, real Obsidian vault, runtime cache, or project-specific competition/business code.

## Deploy into an existing Agent project

“Deployment” here means wiring the rules and control points into an existing Harness. It does not start a server. Follow this order.

### 1. Copy and merge the rules

Copy the root AGENTS.md and PROJECT_PLAYBOOK.md into the target project. If the project already has either file, merge scope, language, testing, and release rules instead of overwriting local conventions.

Unix/macOS:

~~~bash
cp AGENTS.md /path/to/project/AGENTS.md
cp PROJECT_PLAYBOOK.md /path/to/project/PROJECT_PLAYBOOK.md
mkdir -p /path/to/project/config
cp config/agent-policy.example.yaml /path/to/project/config/agent-policy.yaml
cp config/harness-patch.example.yaml /path/to/project/config/harness-patch.yaml
cp config/project-contracts.example.yaml /path/to/project/config/project-contracts.yaml
~~~

Windows PowerShell:

~~~powershell
Copy-Item AGENTS.md C:\path\to\project\AGENTS.md
Copy-Item PROJECT_PLAYBOOK.md C:\path\to\project\PROJECT_PLAYBOOK.md
New-Item -ItemType Directory -Force C:\path\to\project\config | Out-Null
Copy-Item config\agent-policy.example.yaml C:\path\to\project\config\agent-policy.yaml
Copy-Item config\harness-patch.example.yaml C:\path\to\project\config\harness-patch.yaml
Copy-Item config\project-contracts.example.yaml C:\path\to\project\config\project-contracts.yaml
~~~

### 2. Complete contracts before execution

Edit config/project-contracts.yaml and define the input, validation, evaluation, output, and permission contracts, including each task's outcome, scope, acceptance gates, completion evidence, and budgets. Any status: unknown should remain blocked; do not fill it with guesses just to make the flow run.

At minimum, specify:

- input sources, schemas, format/size limits, and redaction rules;
- validation commands, the fixed evaluator, data splits, seeds, and pass thresholds;
- output schema, destination, atomic-write behavior, and overwrite policy;
- allowed tools and actions that require human approval;
- evidence retained on failure, retry conditions, and reopen conditions.
- how live artifact state and an independent verifier produce completion proof;
- token, cost, wall-time, tool-call, review-cycle, parallelism, and human-oversight limits.

### 3. Initialize the project knowledge layer

Copy templates/cairn/ to the target project’s .cairn/ directory or its established equivalent. Fill in config.yaml, ROADMAP.md, and LOG.md first. Keep current truth, decisions, failure boundaries, and evidence pointers there; do not store secrets or large files.

### 4. Wire the controls into the Harness

Implement or map these control points:

1. Entry preflight reads rules, contracts, and current project knowledge.
2. The task contract is fixed, and upstream corrections invalidate dependent state.
3. Explicit transitions separate OUTPUT_VALIDATED from COMPLETION_PROVED.
4. Tools have an allowlist, trust label, input schema, timeout, and retry budget.
5. Reviews are bounded, waits are event-driven, work has a unique owner, and resources have budgets.
6. Each important action records a run ID, input/output summaries, runtime attribution, and evidence pointers.
7. Output is schema-validated, atomically written, and independently completion-checked.
8. External writes pause at HUMAN_GATE.
9. Failures go to an append-only ledger with negative evidence.
10. Scope, loop, budget, evaluation-integrity, replay, and fault-injection tests prove fail-closed behavior.

### 5. Optionally connect Obsidian

If the team uses Obsidian, copy config/knowledge-capture.example.json to a local configuration, then replace the vault and content paths. Keep the default write mode explicit_only and write to the external knowledge base only after an explicit request. Never commit local vault paths, .obsidian contents, secrets, or attachments.

### 6. Verify before publishing

At minimum, run:

~~~bash
git diff --check
git status --short
rg -n --hidden "(api[_-]?key|access[_-]?token|password|secret|cookie|private[_-]?key)" . \
  -g "!*.md" -g "!.git/**" -g "!config/*.example.*"
~~~

> **Git identity verification tip**: secret scanning does not detect incorrect commit attribution. Before creating a commit, run `git config --show-origin --get-regexp '^user\.(name|email)$'` to inspect the configuration effective in the current repository. After committing and before pushing, run `git show -s --format='%an <%ae> | %aI' HEAD` to inspect the commit object. Block empty values, `example.com`, `.local`, and other placeholder identities. Prefer a privacy-preserving `noreply` address supplied by the hosting platform or an email already associated with the intended account. Public templates and logs should record only pass/fail, never the real command output. Contribution calendars may also assign dates in UTC; see [GitHub's missing-contributions guide](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/troubleshooting-missing-contributions).

Then run the project’s unit tests, schema tests, minimal smoke run, false-completion/scope-expansion/review-loop/duplicate-work/budget-exhaustion tests, replay tests, and permission-denial tests. Only call a result a validated improvement when a fixed evaluator, evaluation-integrity controls, and comparable evidence exist.

## Configuration and extension principles

- Example files contain safe defaults and field explanations. Real configuration belongs in ignored local files or environment variables.
- arbitrary_shell, arbitrary_filesystem, and arbitrary_network are disabled by default.
- Every allowed tool needs a stable name, input schema, output boundary, timeout, and audit fields.
- Retries are bounded per stage; retrying is not a substitute for defining a missing contract.
- Self-review, multi-agent parallelism, wait polling, and long runs require explicit budgets; unchanged state must not invoke the model again.
- Completion requires live-state and independent verification. Model self-report, plans, reports, and test counts are not completion proof.
- A production Agent must not depend on research-stage Codex/GPT tools; model adapters must be explicitly configured by the project.
- Subagents return findings, evidence, impact, recommendation, and confirmation status. The root Agent verifies before writing knowledge.

## Scope and limitations

Vibe-Ruler is for engineering an existing Agent, script-based Harness, evaluation pipeline, or local knowledge base. It does not implement a tool sandbox, schema validator, distributed queue, or evaluator for you. Those controls still need to be connected to the project runtime and proven by real tests.

## Focused guides

- [Human Review for Agent-Assisted Research and Kaggle](docs/human-review-for-agent-research.en.md): problem contracts, hypothesis ledgers, Kaggle validation, four experiment-review gates, and a fifteen-minute human-review protocol;
- [Human review card](templates/human-review-card.md): claim-evidence mapping, independent checks, verdicts, boundaries, and stop/reopen conditions.

## License

MIT; see [LICENSE](LICENSE).
