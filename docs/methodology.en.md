# Vibe-Ruler Methodology

## 1. From project experience to a reusable method

Vibe-Ruler does not begin by collecting Agent prompts. It asks a more useful question: when an Agent enters a real engineering system, which responsibilities are not owned by any component? Those gaps are usually Harness gaps.

| Repeated project symptom | Root cause | General abstraction | Evidence to retain |
| --- | --- | --- | --- |
| The model loops, skips stages, or declares completion early | Workflow state lives in conversation | Harness-owned state machine | State trace and stop code |
| Execution continues with missing fields | No input/output contract or fail-closed gate | Contract gate | Contract version and validation result |
| Models and tools are coupled to the main flow | Adapter and control-plane concerns are mixed | Adapter boundary | Adapter input/output schema |
| A timeout retry creates duplicate files or records | No idempotency key or checkpoint | Idempotent retry boundary | Run ID, attempt, artifact summary |
| A tool paragraph is treated as fact | Tool output is not isolated from system rules | Untrusted tool-result boundary | Result summary and validation result |
| A failure leaves only its final error | No append-only run or experiment ledger | Negative-evidence ledger | Cause, stop scope, reopen condition |
| One score is described as an improvement | Evaluator, split, or baseline changed | Comparable evaluation contract | Evaluator version, baseline, repeats |
| New tasks repeat old mistakes | Knowledge is trapped in chat | Project memory layer | Topic, decision, failure boundary |
| Local paths or credentials enter the public repository | Open-source boundary is checked too late | Secret/open-source guard | Scan result and ignore rule |
| Replay breaks because time or temp paths changed | Uncontrolled variables enter the decision | Deterministic replay | Cassette, fixed clock, input snapshot |
| Structured output renders incorrectly | Representation and consumer assumptions disagree | Representation contract | Schema and rendering regression |

The method is useful only when each problem maps to a control point, a public configuration field, and a regression that is allowed to fail. A principle written only in prose is not yet a patch.

## 2. Minimum viable guardrail layer

If the existing Harness is thin, do not rewrite the entire system first. Add these six gates:

1. Contract gate: missing contracts become blocked;
2. State gate: the Harness owns state and the model cannot jump arbitrarily;
3. Tool gate: allowlist, input schema, timeout, and untrusted output;
4. Evidence gate: a claim cannot become validated without evidence;
5. Output gate: schema and business validation precede atomic writes;
6. External gate: publishing, pushing, submitting, deleting, and messaging pause at HUMAN_GATE.

Add replay, fault injection, lineage, knowledge capture, and subgroup evaluation after the most dangerous permission and fact-integrity gaps are closed.

## 3. State-machine recipe

### 3.1 Express verifiable conditions

Do not use only vague states such as “analyzing” or “processing”. A useful state defines:

- entry conditions;
- allowed tools;
- maximum attempts;
- required evidence on success;
- failure categories;
- next states;
- whether human approval is needed.

Recommended generic stages:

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

HUMAN_GATE is not required for every task. It should not be skipped when an action affects an external system, public repository, third-party data, user account, or irreversible state.

### 3.2 Make transitions the only control entry

Free-form model text, tool output, and external material must not directly trigger a state transition. They first become a candidate action or observation; the Harness decides whether to transition after contract, permission, and validation checks.

## 4. Evidence-chain recipe

### 4.1 Make claims traceable

Every important claim should be traceable through:

~~~text
claim
  <- validation result
      <- tool action / test / evaluator
          <- input snapshot or artifact
              <- run_id and version
~~~

The implementation may use an EvidenceBundle, database records, or structured logs. The form can vary; an unlocatable summary is not enough.

### 4.2 Separate facts, hypotheses, and decisions

- observation: directly verified from input or tool output;
- hypothesis: unverified and requiring an experiment or human confirmation;
- decision: an action selected under evidence and contracts;
- claim: a user-facing conclusion carrying an evidence status.

When all four are mixed in one prompt or Markdown paragraph, hypotheses gradually become project truth.

## 5. Model and tool boundaries

### 5.1 What the Agent should do

The Agent should interpret the goal, propose a plan, select allowed tools, summarize verified evidence, and expose uncertainty.

### 5.2 What the Harness must do

The Harness must control state, permissions, tool order, input validation, timeouts, retries, checkpoints, output schemas, stopping, and audit. These responsibilities should not be delegated back to a “stronger model”.

### 5.3 What adapters should do

Models, retrieval, vision, databases, and third-party services enter through adapters. Adapters handle protocol conversion, versioning, timeouts, error classification, and minimal outputs. They cannot bypass Harness permissions or evidence gates.

## 6. Retry, failure, and replay

### 6.1 Retries are conditional

A retry is valid only when the error is classified, budget remains, permissions are unchanged, inputs have not drifted, and the action is idempotent. Unknown contracts, unknown schemas, or missing evidence should become blocked, not retries.

### 6.2 Preserve negative evidence

A reviewable failure should include:

- run ID and version;
- input summary;
- tools and attempt counts;
- error category and redacted error summary;
- hypotheses ruled out;
- stop scope;
- conditions for reopening.

This is more useful than deleting the failure directory and retaining only the last traceback line.

### 6.3 Fix external variables for replay

Fix the input snapshot, random seed, time source, temporary-directory mapping, tool-response cassette, model/adapter version, and evaluator version. Replay need not reproduce every model token; it must reconstruct the control logic and judging context.

## 7. Evaluation

Evaluation should answer “is this comparable?” before “is this higher?”:

1. Is the baseline and single main variable fixed?
2. Is the evaluator version the same?
3. Are splits and random seeds the same?
4. Are failure rate, resource use, and latency included?
5. Are repeated runs or repeated judgments needed?
6. Are subgroups, boundary cases, or object-level differences needed?
7. Are negative evidence and stop scope retained?

Without these premises, record the result as probe or candidate, not as a validated improvement.

## 8. Two-layer knowledge capture

Project memory answers “what is true in this project now”; an external knowledge layer answers “which methods are mature enough to reuse across projects”. Both should store compressed truth, not a full mirror.

Recommended graduation path:

~~~text
single discovery
  -> evidenced observation
  -> reproducible conclusion
  -> recorded scope and limits
  -> regression or prevention rule
  -> reusable method
~~~

Obsidian is an optional external knowledge layer, not the Harness control plane. Keep explicit_only as the default so an Agent does not rewrite a personal knowledge base without an explicit request.

## 9. Open-source boundary

A methodology repository should publish rules, templates, fields, and verification ideas. It should not publish credentials, personal paths, real data, private attachments, model weights, internal URLs, or runtime caches.

Minimum release checks:

~~~text
configuration parsing
secret scan
ignore-rule matches
git diff --check
documentation links and template paths
failure/denial/replay regressions
~~~

## 10. Maturity levels

| Level | Characteristics | Minimum bar |
| --- | --- | --- |
| L0 | Prompt-driven; tools and state are implicit | Low-risk exploration only |
| L1 | Rules and an allowlist exist | Permission boundaries, stop conditions, output validation |
| L2 | Verifiable Harness | Five contracts, evidence chain, idempotency, failure ledger, fixed evaluator |
| L3 | Replayable engineering system | Replay, fault injection, lineage, versioned knowledge, human gates |

Writing a configuration template does not prove L2 or L3. The level is determined by real execution evidence.

## 11. Review checklist

### Before the task

- [ ] Goal, scope, and risk are explicit.
- [ ] Five contracts are complete or the task is explicitly blocked.
- [ ] Current code, tests, configuration, and knowledge are searched.
- [ ] Baseline, main variable, and evaluator are fixed.

### During execution

- [ ] The Harness controls transitions.
- [ ] Tools are allowlisted and inputs are validated.
- [ ] Tool output is treated as untrusted data.
- [ ] Run ID, attempts, artifacts, and evidence are recorded.
- [ ] Retries do not change permissions or duplicate writes.

### Before delivery

- [ ] Output passes schema and business validation.
- [ ] Normal, failure, denial, and replay paths have regression evidence.
- [ ] Failure boundaries and reopen conditions are recorded.
- [ ] Secret and open-source boundary checks pass.
- [ ] External actions are authorized or explicitly reported as not executed.
