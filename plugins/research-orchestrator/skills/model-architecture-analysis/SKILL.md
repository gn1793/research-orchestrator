---
name: model-architecture-analysis
description: Trace an AI or ML model's prediction path from code, configuration, a recorded run or a paper. Use for model architecture diagrams, tensor shapes, module explanations, equations and paper versus implementation checks. Leave surveys, performance charts, manuscript editing and model changes to their respective workflows.
---

# Model Architecture Analysis

Explain how the selected model turns an input into a prediction. Keep the user's model, original files and installed templates unchanged. Write the explanation in the user's language. Use English figure labels unless the user requests another language.

## Choose the scope

Use the user's natural language or the following options. These are prompt choices, not command-line flags.

- **Target.** Paper, source code, experiment or paper versus implementation. Pin the version, configuration, input and mode when known. If no target is identifiable, ask for the paper, model entry point or run identifier. Ask about ambiguity only if it would change the result.
- **Output.** Use `figure-only` for a diagram, `analysis-only` for a trace, explanation or implementation audit, and `full` for a figure with a Methods explanation. A request to explain or check a model alone needs no figure. For a general illustrated report, use `full`.
- **Detail.** Use `overview` for the prediction path, `module` for selected internals and `computational` for individual operations, axes and branches. For a full report default to an overview plus one useful expansion. Omit redundant panels.
- **Format.** Honor the requested format. Use editable TikZ and PDF for publication figures when available, or standalone SVG. For explanation alone use chat or Markdown unless a file is requested.

## Work from one verified account

1. Follow [architecture analysis](references/architecture-analysis.md) to separate possible, configured and observed paths. Keep one working record of stages, connections, shapes, evidence and unresolved differences. Reuse evidence supplied by the research orchestrator. Do not restart a literature review.
2. For `analysis-only`, answer directly from that record. Skip diagram assets and rendering. For a requested text-only PDF, follow the text-only path in the rendering guide below.
3. For diagrams or illustrated reports, follow [visualization and rendering](references/visualization.md). Derive the diagram, caption, equations and explanation from the same stage IDs. Only a full report needs the report template.
4. Reconcile the result with the original sources. Say which parts were reconstructed, actually observed or remain unverified. Never present sample values, a successful render or an inferred path as evidence of a real model run.

Deliver only requested artifacts and material limitations. For a combined project return the cited model facts and artifacts to the orchestrator. Leave cross-study ranking, general charts and manuscript integration to their owners.
