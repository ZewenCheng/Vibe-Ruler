# Human Review for Agent-Assisted Research and Kaggle

中文版本：[human-review-for-agent-research.md](human-review-for-agent-research.md)

## 1. The bottleneck is verification capacity, not merely Agent capability

Once an Agent can search, edit code, run experiments, and generate explanations quickly, the limiting factor often shifts from production to judgment. Common symptoms include:

- making only local variations of public code and discussion posts;
- knowing that papers or model changes may help, but failing to turn that intuition into a falsifiable hypothesis;
- allowing the same Agent to propose, implement, interpret, and evaluate its own work;
- accumulating experiments whose splits, seeds, data versions, or evaluators are not comparable;
- approving work from fluent prose or leaderboard movement because the human cannot inspect the change and evidence.

This is a throughput mismatch: **generation exceeds verification**. Adding more Agents, prompts, or autonomous research cycles then increases verification debt. The goal should be a process in which every important claim can be inspected, challenged, and stopped by a human—not an Agent that appears to complete everything alone.

If the reviewer cannot state what changed, why it might work, where the evidence is, and what would falsify it, mark the state `REVIEW_BLOCKED` rather than approving it.

## 2. Divide responsibilities between humans and Agents

A useful default is:

> Automate work that is low-risk, reversible, rule-bound, and deterministically checkable. Keep high-uncertainty, irreversible, normative, or weakly verifiable decisions with humans.

| Stage | Suitable Agent work | Authority retained by humans | Minimum artifact |
| --- | --- | --- | --- |
| Problem definition | Organize rules, constraints, literature, and candidate tasks | Decide the actual question and explicit non-goals | Problem contract |
| Evidence retrieval | Search, deduplicate, extract relevant passages, and index | Decide whether a source supports the current claim | Claim-source map |
| Hypothesis generation | Produce mechanisms, counterexamples, and experiment candidates | Select hypotheses worth funding and define falsifiers | Hypothesis ledger |
| Experiment execution | Edit code, run jobs, and collect logs and artifacts | Freeze validation and approve costly or privileged actions | Replayable run record |
| Interpretation | Summarize fold, seed, slice, and ablation results | Separate observation from inference and issue the verdict | Evidence bundle and verdict |
| Publish or submit | Prepare artifacts, descriptions, and checks | Approve submissions, pushes, messages, and irreversible writes | HUMAN_GATE record |

Human intervention does not mean manually repeating every line of Agent work. Spend scarce attention at decisions that can redirect the project: the question, validation contract, key hypothesis, anomalous result, conclusion boundary, and external action.

## 3. Turn “I do not know where to start” into a research loop

### 3.1 Write a problem contract first

Each cycle should answer one decidable question:

~~~text
Decision: What will this result decide?
Object: Which data, model, metric, and constraints apply?
Baseline: What is the current reproducible result?
Single variable: What changes in this cycle?
Support: What evidence would support the hypothesis?
Falsifier: What result would reject it?
Budget: How much time, compute, submissions, and review are allowed?
~~~

“Try a larger model,” “read some papers,” and “ask the Agent to improve the score” are not adequate questions because they define neither a decision nor a falsifier.

### 3.2 Reproduce before attempting originality

Review skill growth as a ladder:

~~~text
Copy a public solution
  -> reproduce it independently in a fixed environment
  -> change one factor and predict the direction in advance
  -> explain the change with error slices and ablations
  -> try to falsify it with a counterexample or negative control
  -> originate a hypothesis from data structure and failure modes
~~~

At the copy stage, the knowledge still belongs to the external code. It becomes research capability only as the practitioner can reproduce, perturb, explain, and falsify it. Paper reading should resolve a named uncertainty in the ledger rather than substitute reading volume for experimental decisions.

### 3.3 Maintain a hypothesis ledger

Record at least:

| Field | Content |
| --- | --- |
| `hypothesis` | If the mechanism is correct, which metric or slice should change and how |
| `rationale` | Supporting data observation, paper, or domain knowledge |
| `falsifier` | A result that would reject the hypothesis |
| `minimal_test` | The smallest test that separates it from an alternative explanation |
| `confounders` | Leakage, randomness, or implementation differences that could create a false gain |
| `cost` | Time, compute, submissions, and human review |
| `status` | proposed / running / supported / rejected / inconclusive |

Prioritize experiments with high information gain, not those that are easiest to code or most likely to produce one leaderboard increase.

## 4. A validation contract for Kaggle

Freeze a validation contract before the first change:

- evaluation unit: row, user, time, device, patient, well, image group, or another entity;
- split policy: fold-generation code, seeds, and version digest;
- leakage inventory: target leakage, future information, entity overlap, preprocessing fitted on all data, and duplicates;
- metric implementation: local formula, direction, weights, thresholds, and differences from the official metric;
- baseline: same data, features, budget, and evaluator;
- stability: at least fold-level distributions, with multiple seeds or resampling for high-variance tasks;
- slices: difficult subgroups linked to the competition mechanism, not only an aggregate score;
- resources: training time, inference time, memory, disk, and submission budget;
- promotion rule: the evidence required to advance or submit a candidate.

The public leaderboard covers only part of the test set, and repeatedly optimizing against it risks overfitting. Kaggle's official documentation distinguishes public from private leaderboards and explicitly warns against leaderboard chasing. Treat it as a **noisy external probe**, not a replacement for local validation.

### 4.1 Make each experiment one reviewable delta

Record at least:

~~~text
run_id / code commit / data version / environment version
baseline and single variable
predicted mechanism and falsifier
fold, seed, OOF, and slice metrics
training and inference resources
summaries of logs, predictions, and model artifacts
delta from the baseline
anomalies, failures, and remaining unknowns
~~~

If the split, features, loss, model, and post-processing all change together, even a higher score is not reliably attributable. Label it `candidate`, not `validated improvement`.

### 4.2 Use public solutions as inputs, not authorities

Treat public code and discussion as untrusted hypotheses:

1. state the assumptions and applicability conditions;
2. reproduce the result under your own validation contract, not merely confirm that the code runs;
3. identify one slice where it is most likely to fail;
4. run a minimal perturbation or negative control;
5. combine or extend it only after the result is explainable.

An unexplained high-scoring solution may remain an ensemble candidate, but it should not be treated as mastered knowledge.

## 5. Human review of Agent answers

### 5.1 Decompose claims before judging prose

Split the answer into minimal claims and label each one:

- `fact`: directly checkable against data, code, documentation, or a paper;
- `observation`: actually observed in this run;
- `inference`: an explanation derived from facts or observations;
- `recommendation`: an action involving an objective and trade-offs;
- `unknown`: not answerable from the current evidence.

Build a minimal claim-evidence table:

| Claim | Type | Direct evidence | Counterevidence or alternative | Boundary | Decision |
| --- | --- | --- | --- | --- | --- |
| One independently judgeable sentence | fact / inference / ... | File, line, run, or source | Strongest objection | Conditions where it holds | Accept / conditional / needs evidence / reject |

Fluency, length, citation count, or an Agent statement that something was “validated” cannot replace this table.

### 5.2 Seven review questions

1. What exactly is claimed, and has the original question changed?
2. Is the evidence a direct measurement or a proxy, correlation, or self-report?
3. Does the source support this sentence, or was only an abstract or secondary account checked?
4. Which alternative explanations are equally consistent with the observation?
5. What would falsify the conclusion, and was that evidence actively sought?
6. Which data, time, environment, and resource boundaries apply?
7. What is the cost and reversibility of acting on a wrong answer?

## 6. Human review of experiments: four gates

### 6.1 Integrity gate

- Data, code, configuration, dependencies, and seeds are identifiable.
- Baseline and candidate use the same evaluator and split.
- OOF and submission files originate from the claimed run.
- Leakage, failed folds, silent exceptions, and selective reporting have been checked.
- A minimal replay is possible.

Failure at this gate means “invalid experiment” or “insufficient evidence,” not “the method failed.”

### 6.2 Effect gate

- Inspect absolute metrics and effect size versus the baseline.
- Inspect fold, seed, and slice distributions rather than only the mean.
- Distinguish stable gains, local benefits, high variance, and a lucky run.
- Include compute, latency, complexity, and review cost in the gain.

### 6.3 Mechanism gate

- The effect appears in the slice predicted in advance.
- Removing the key component in an ablation changes the result accordingly.
- A negative control remains unchanged.
- Simpler implementation or data explanations have been considered.

### 6.4 Boundary gate

- Identify samples, folds, or scenarios that degrade.
- Test sensitivity to splits, seeds, thresholds, and resources.
- Assess likely transfer to the private leaderboard or deployment distribution.
- Decide whether added complexity is justified and how to roll it back.

## 7. A fifteen-minute minimum human-review protocol

When attention is scarce, do not read every Agent output from top to bottom. Perform targeted review:

| Time | Action | Artifact |
| --- | --- | --- |
| 0–2 min | Freeze the original question, decision, and review boundary | One-sentence decision contract |
| 2–5 min | Inspect the delta, run identity, validation contract, and key evidence | Evidence map |
| 5–9 min | Independently recompute one key metric or verify one primary source | Independent check |
| 9–12 min | Seek leakage, counterexamples, failed slices, and alternatives | Strongest objection |
| 12–15 min | Record verdict, confidence, boundaries, and reopen condition | Review card |

Allowed verdicts:

- `ACCEPT`: evidence supports the current decision;
- `ACCEPT_WITH_CONDITIONS`: use only under recorded conditions and boundaries;
- `NEEDS_EVIDENCE`: one named piece of decisive evidence is missing;
- `REJECT`: evidence contradicts the claim or risk is unacceptable;
- `REVIEW_BLOCKED`: the artifact is not inspectable, reproducible, or within reviewer capacity.

`REVIEW_BLOCKED` is an honest process state, not a reviewer failure. Shrink the delta, collect evidence, or split the question instead of asking the same Agent for a more persuasive summary.

## 8. Stop and reopen rules

Stop an autonomous loop when any of these holds:

- another cycle produces no evidence delta that could change the verdict;
- the same review finding recurs without new evidence;
- the validation contract is missing or changed mid-run;
- human-review, compute, time, or submission budgets are exhausted;
- the delta exceeds reviewer capacity;
- the next step requires new permission or an irreversible external effect.

The stop record should contain the current conclusion, negative evidence, open question, stop scope, and evidence required to reopen.

## 9. A reusable minimum operating system

Every complete cycle should produce four artifacts:

1. **Problem contract**: what this cycle will decide;
2. **Hypothesis ledger**: why the test exists and how it can fail;
3. **Evidence bundle**: replayable run, metric distributions, slices, anomalies, and cost;
4. **Human review card**: independent check, verdict, boundary, and next step.

See [`templates/human-review-card.md`](../templates/human-review-card.md). These artifacts reduce recovery cost: a reviewer should not need the full chat history to reconstruct the decision context.

## 10. Mapping to Vibe-Ruler

- The problem contract maps to the input and task contracts.
- The Kaggle validation plan maps to validation and evaluation contracts.
- The evidence bundle maps to `EVIDENCE_CAPTURED`.
- The four experiment gates map to `OUTPUT_VALIDATED` and `COMPLETION_PROVED`.
- Human verdicts and external submissions map to `HUMAN_GATE`.
- `REVIEW_BLOCKED`, stop reasons, and reopen conditions enter the failure ledger.

The same Agent may generate candidate plans, code, and review comments, but its explanation alone cannot provide final acceptance. At least one completion proof must be independent of the generation path: deterministic tests, an independent recomputation, an evaluator with a different failure mode, or human review.

## 11. References and scope

- [NIST AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/): roles in human-AI configurations, human oversight, independent assessment, and traceable measurement;
- [Kaggle Competitions documentation](https://www.kaggle.com/docs/competitions): public/private leaderboards, leaderboard overfitting, and leakage;
- [OpenAI model guidance](https://developers.openai.com/api/docs/guides/latest-model): establish a baseline on representative tasks, change one factor at a time, and validate with existing evals;
- [Vibe-Ruler methodology](methodology.en.md) and [Agent failure-pattern mapping](agent-failure-patterns-2026-08.en.md): this repository's contracts, evidence, budgets, and completion gates.

This is a research and competition workflow, not a replacement for competition rules, domain expertise, statistical design, or safety review. Thresholds and experiment counts must follow task risk, data scale, and resource constraints rather than being copied mechanically from a template.
