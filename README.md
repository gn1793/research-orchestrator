# Research Orchestrator

One Codex plugin, two skills. Use either skill independently or combine them in one request.

| Skill | Use it to | Instructions |
|---|---|---|
| [Research Orchestrator](#1-research-orchestrator) | Review evidence, design experiments, coordinate authorized runs and validate results. | [SKILL.md](plugins/research-orchestrator/skills/research-orchestrator/SKILL.md) |
| [Model Architecture Analysis](#2-model-architecture-analysis) | Trace a model through code or a paper, check tensor shapes and draw an editable diagram. | [SKILL.md](plugins/research-orchestrator/skills/model-architecture-analysis/SKILL.md) |

[Use both skills together](#3-use-both-skills-together)

## Installation

```bash
codex plugin marketplace add https://github.com/gn1793/research-orchestrator
codex plugin add research-orchestrator@research-orchestrator
```

Start a new Codex session. Type `$` to select a skill or paste a prompt below. Both skills are included. [Optional GitHub plugins and skills](plugins/research-orchestrator/skills/research-orchestrator/references/routing.md#optional-github-extensions) can extend your setup.

## 1. Research Orchestrator

Simple questions get a direct answer. For larger requests, the [orchestrator](plugins/research-orchestrator/skills/research-orchestrator/references/orchestration.md) delegates research, design, independent review, execution and validation to separate subagents as needed. If delegation is unavailable, it labels self-checks and stops at any required independent review.

| Request | Where the work stops |
|---|---|
| Compare papers or find gaps | Evidence synthesis and any required review |
| Design an experiment | Reviewed plan or unresolved issues |
| Implement or run a reviewed plan | Only authorized changes or runs, then independent validation |
| Audit existing results | Assessment of the records without rerunning the experiment |

### Research Brief

Replace the bracketed text with your own requirements. Keep the sections relevant to your study and write in your preferred language.

```text
$research-orchestrator:research-orchestrator

# Objective
[What decision should this research inform?]

# Research Questions
[Which questions should the evidence answer?]

# Scope
[Specify the topic, time period, inclusion criteria and exclusions.]

# Workflow
[Choose the stages you need, such as literature review, comparison,
prior art search, gap analysis or experiment planning.]

# Sources and Evidence
[Name the allowed sources and any access restrictions.]
Link key findings to primary sources. Flag missing or conflicting evidence.

# Analysis Criteria
[Specify the methods, datasets or outcomes to compare.]
Explain which results are directly comparable and why.
Check each proposed research gap against the closest prior work.

# Constraints
[State any fixed assumptions, resource limits or actions to avoid.]

# Deliverables
[Specify the output format, language and level of detail.]
```

### Example — Protein function prediction

```text
$research-orchestrator:research-orchestrator

# Objective
How well do sequence similarity methods and protein language models
predict Gene Ontology terms for proteins with low sequence identity?

# Scope
Use primary studies from 2022 onward, supplements and official repositories.

# Workflow
Compare training data, similarity thresholds, test splits and metrics.
Rank only matched results. Have an independent reviewer challenge each gap.

# Deliverables
Return a comparison table with evidence locations and up to three open questions.
```

### Example — Design and review without running

```text
$research-orchestrator:research-orchestrator

# Objective
Design a test of generalization to unseen protein families.

# Workflow
Use the attached methods and split metadata. Design a controlled comparison
and ask a separate reviewer to check for leakage and selection bias.

# Constraints
Do not edit files, install tools or run experiments.

# Deliverables
Return the protocol, review decision and any unresolved issues.
```

## 2. Model Architecture Analysis

Point this skill at a model entry point, experiment or paper. It distinguishes what the source defines, what the configuration enables and what a recorded run actually shows.

### Example — Diagram and Methods explanation

```text
$research-orchestrator:model-architecture-analysis

# Target
Analyze the classifier in this project using its active configuration.

# Output
Create a full report with an editable diagram and a concise Methods section.

# Detail
Show the prediction path and expand the main block.
Label tensor shapes, residual connections and training-only branches.
Cite the relevant files and lines. Mark any dimensions you cannot verify.
```

For a diagram alone, ask for `figure-only`. For a code or paper walkthrough, ask for `analysis-only`.

```text
$research-orchestrator:model-architecture-analysis

Compare the attached paper with the model implementation in this project.
Use analysis-only. List differences in layers, inputs and output selection
with evidence from both sources. Do not run the model or create files.
```

Figures and illustrated reports use editable TikZ and PDF when XeLaTeX and the required packages and fonts are available. The fallback formats are SVG and Markdown.

## 3. Use both skills together

Start with Research Orchestrator and identify which model needs a detailed diagram. It passes the relevant evidence to Model Architecture Analysis and incorporates the result into the comparison.

```text
$research-orchestrator:research-orchestrator

Compare the two attached papers on protein function prediction.
Use only these papers. Summarize their inputs, evaluation protocols
and reported results in a table. Flag any scores that cannot be ranked.

Use $research-orchestrator:model-architecture-analysis for the first paper only.
Draw its prediction path as an editable SVG and cite each module's
source section. Mark details the paper leaves unspecified.

Return the comparison table, one diagram and the remaining open questions.
```
