# Comparing studies and testing research gaps

Use the relevant sections for the requested output. Preserve the user's format and distinguish author reports, independent evaluations and derived results.

## Method comparison

Start with the decision each study can inform. Compare tasks, populations or units of analysis, inputs available at prediction time, interventions, controls, assumptions, outcomes and potential confounders. Explain how differences affect interpretation. Keep methods without relevant performance evidence in the methods summary.

For machine learning benchmarks, link methods and results by stable study, version and method IDs. These columns are defaults when the user wants a detailed comparison.

| Study, version and method | Task and inputs | Architecture and objective | Training data and filters | Cutoff and eligibility rule | Evidence location |
|---|---|---|---|---|---|

Distinguish actual training membership from eligibility rules, pretraining, external reference data, database snapshots, test windows and model release. Preserve each date and its meaning. A publication year cannot establish a training cutoff. Time separation alone cannot rule out leakage.

## Benchmark analysis

| Study, version and method | Benchmark, split and N | Protocol and budget | Metric, unit and direction | Result and uncertainty | Comparison group | Evidence location |
|---|---|---|---|---|---|---|

Give each protocol, metric and model version a separate result row. Identify the evaluator and relevant subgroup. Preserve each source's threshold definitions and handling of exclusions or failures.

- **Matched comparison.** Match the task, test membership, inputs, budget, selection rule, metric definition, evaluator, denominator and failure handling. Report differences and any ranking only within that group, with uncertainty where available.
- **Controlled contrast.** When the question concerns one factor such as input, budget or selection rule, allow that factor alone to differ. Hold the model and all other conditions fixed. Report the observed difference for that contrast only, with uncertainty where available. Label post hoc contrasts exploratory. Do not infer a model ranking.
- **Different conditions.** Describe differences separately and state which condition prevents a direct comparison.
- **Unknown compatibility.** Name the missing information needed to decide. A shared benchmark name alone is insufficient.

Reserve rankings and numerical deltas for compatible results. Pool estimates only under a justified analysis plan. When results conflict, check the linked records before attributing differences to a method.

## Research gap analysis

Anchor each candidate in specific findings and identify the unanswered question. Use a category only when it clarifies the problem.

| Type | What the evidence would need to show |
|---|---|
| Knowledge | An unresolved question or competing explanations |
| Method | A documented limitation of existing approaches |
| Data | A relevant population or condition is missing or poorly represented |
| Evaluation | Existing metrics or protocols miss an outcome that matters |
| Generalization | Performance or applicability remains uncertain in a defined new setting |
| Reproducibility | Independent replication is limited or inconsistent under documented conditions |

An **evidence limitation** describes what the reviewer could not verify. An inaccessible supplement, a missing search result or an unexamined source does not establish a field-wide gap. With a restricted corpus, scope any unresolved question to that corpus.

## Novelty verification

Separate the unresolved problem from the proposed contribution. Even if a problem remains open, the proposed approach may already exist.

1. State the narrow claim. Reuse the closest studies already found. Where permitted and needed, check alternative terminology, later work and independent benchmarks for the strongest counterexample.
2. Explain what prior work already covers. Drop a resolved claim, narrow a partially addressed one or identify why novelty remains uncertain. If no contribution was proposed, assess the question without inventing a novelty claim.
3. For each surviving candidate, link supporting and contrary evidence, state the remaining uncertainty and explain confidence in light of coverage and study quality. For a testable proposal, include a hypothesis, primary outcome and observation that would count against it. Include a full experimental design only when the user requests one, including in a combined task.

Prioritize by strength of evidence, significance and feasibility. Return fewer candidates, including none, when justified. Never claim worldwide novelty from a limited search.
