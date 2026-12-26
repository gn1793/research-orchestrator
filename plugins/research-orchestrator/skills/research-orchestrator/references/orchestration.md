# Coordinate research and independent review

The main agent owns scope, delegation, permissions and the final answer. Use the host's subagent tools to start the required roles below. Role names describe assignments, not extra skills to install. If delegation is unavailable, use the fallback below.

## Choose the shortest path

Start at the first missing deliverable. Stop at the user's requested endpoint. A request to review an existing artifact does not authorize changing it.

Regardless of task size, assign a fresh [Reviewer](roles/reviewer.md) to independently assess any proposed research gap, novelty claim, consequential cross-study ranking or explicitly requested review of evidence or design. A brief or outline that merely describes future work makes no such claims.

| Request | Assignments |
|---|---|
| Brief, workflow outline, single lookup or small comparison | Handle directly subject to the review rule above. |
| Substantial investigation or gap analysis | [Researcher](roles/researcher.md) for unresolved questions. Combine the findings and apply the review rule above. |
| New experiment design | Fill material evidence gaps, then [Designer](roles/designer.md) → Reviewer. Return the reviewed design. |
| Critique of supplied evidence or design | Reviewer only. Return the verdict and findings. |
| Implementation or experiment | Reuse a suitable design or have the Designer fill missing details. If there is no matching independent PASS, dispatch the Reviewer. Require both PASS and authorization below before starting. Then [Executor](roles/executor.md) → independent [Validator](roles/validator.md). |
| Audit of existing results | Validator on the supplied records. No new runs. |

For combined work, join these paths once. For example, review a proposed gap and the design that depends on it together when they are ready at the same time. Reuse any existing independent decision only if its owner, scope, evidence, criteria and artifact version match. Use [routing](routing.md) for specialists and one shared model trace per target.

## Dispatch and collect

1. Keep one internal list of open tasks, actual owners, returned artifacts, decisions and remaining budget. Give each question or deliverable one owner. Partition independent searches by question or source with separate limits. Run them concurrently when capacity permits. Queue dependent tasks and serialize writes to shared resources.
2. Spawn a separate worker for each assigned role. Supply its role file by accessible path or content, relevant guides and the handoff below. Tell workers to return results to the main agent and never delegate again. If the main agent chooses a specialist workflow that manages its own team, use it in place of the corresponding worker group. Preserve independent assessment outside that team.
3. Give each review and validation to a fresh agent distinct from the authors, executor and other assessment roles. Use a clean context where supported. Provide the request, constraints, artifact and original evidence. Omit coaching, expected verdicts and unrelated conversation. Reviewers inspect without editing or starting jobs. These instructions do not change runtime permissions.
4. Collect the actual return before advancing. Check artifact identity, evidence and coverage. Track the returned agent identifier when provided. Resolve conflicts against original records. Do not vote or substitute the author's assurance for review.

### Internal handoff

Pass only applicable fields. Reuse [evidence IDs](evidence.md) and share permitted source locators. Keep sensitive material within its authorized environment. No new file is required.

- **Assignment** — task ID, role, question, requested output, acceptance criteria and dependencies.
- **Inputs** — artifact IDs and versions, evidence IDs and locations, unresolved points and any prior finding to recheck.
- **Limits** — allowed sources, actions and paths, exclusions, remaining resources and stop conditions.
- **Return** — work actually done, result or decision, artifact locations, supporting and conflicting evidence, usage, deviations, open issues and the next action needed.

## Act on a review

- **PASS** covers the reviewed version only. Deliver it or continue within scope.
- **REVISE** returns a local defect to its author with the finding and acceptance test.
- **RETHINK** returns a broken premise to the earliest affected stage. Reassess dependent work.
- **BLOCKED** pauses the affected path. Identify the missing input or permission and finish unaffected work.

Only revise when the user requested production or revision. Allow at most two correction rounds after initial submission across the task, including redesigns and validation failures. Batch related findings. Changing owners, stages or versions does not reset the count. Recheck the changed parts and dependent claims independently. Invalidate affected passes and recompute derived values when evidence changes. Never apply revised criteria retroactively. If an issue remains after the last recheck, report the last decision and unresolved conditions. No automatic pass.

## Before and after execution

Check the [execution limits](science.md) separately from scientific review. Match the reviewed version to the user's authorized target, paths, actions, resources and outputs. Reuse existing permission. A review pass, available tool or correction round grants no new permission. Count all attempts including pilots and failures. Stop on cancellation, integrity concerns, a stop condition or exhausted limits.

After execution, send the approved design, changes and raw records to the Validator. For implementation alone, verify the change against its acceptance tests. For an experiment, report validity and hypothesis assessment separately. For invalid or unverifiable work, route a specific evidence gap to the Researcher, a design defect to the Designer, or a record or implementation error to the Executor as appropriate. Correcting a report does not justify a rerun. Check whether an interrupted job ran before considering resubmission. Never retry merely because a valid result was negative.

## When independent work is unavailable

If delegation is unavailable or forbidden, a worker fails to return or independence cannot be established, complete feasible analysis directly. Label any self-check and name the missing independent check. Never claim a role ran, infer a pass from silence or cross a required review gate. Report unvalidated outputs as such. Finish with the requested deliverables, material decisions and limitations.
