# Scientific data, model development and experiments

## Data provenance

Match each resource to the research question. Record accession or stable identifier, release, retrieval date, units, filters and reuse conditions. Preserve original identifiers through deduplication, preprocessing, exclusions, conversions and missing-value handling. Keep restricted records within their authorized environment.

Distinguish observations, curated annotations, simulations and predictions. Check how quantities and uncertainty were measured before combining records. A change of database release or annotation policy can change the evaluation population.

## Model development and experimental design

For development, preserve the project's framework, baseline and agreed evaluation protocol. Flag changes that affect comparability. Profile before optimizing and verify that any required numerical equivalence is preserved.

When a design is requested, reuse the research question and evidence already established. Specify the hypothesis, unit of analysis, controls, baseline, primary outcome, failure criteria and potential confounders. Match the design to the intended use. Address dependence between observations, selection bias and limits to generalization.

For machine learning, document split strategy, data versions, code, seeds, budget and relevant ablations. Check for related or duplicate records across splits and leakage through preprocessing or feature construction. Fit learned transformations on training data. Use validation data for selection and reserve the held-out test for final evaluation. Report variation across runs where available.

## Authorized execution

Design-only work ends with the reviewed plan or its unresolved issues. Follow the [review and execution checks](orchestration.md) before implementation or execution. Start a run only when the user has authorized execution and the target, editable paths, resources, run limits, stopping criteria and output location are sufficiently clear. Reuse established permissions. Ask only about missing details that affect cost, safety or validity.

Record the baseline, controlled changes, commands, configuration, software versions, outcomes and failures. Freeze the chosen configuration before final evaluation. Respect shared scheduling rules and stop on the agreed limits or failure conditions. Keep dependency installation, remote submission and infrastructure changes within the approved scope.
