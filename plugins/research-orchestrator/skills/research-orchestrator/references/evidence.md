# Finding, checking and transferring evidence

## Search within scope

Start with the question, eligibility rules, permitted sources and budget. A closed collection stays closed, including during citation and novelty checks. For “latest” without a date range, start with the 24 months ending on the search date. Identify earlier foundational studies separately. Explain any expansion of an inferred window. Respect explicit limits. State the actual date range, date criterion and versions used.

For current reviews, search synonyms and related terms across complementary indexes and primary venues where available. Consider PubMed and Europe PMC for biomedical topics, and arXiv and conference proceedings for machine learning. Use citation trails, corrections, supplements and official documentation to address specific gaps. If live retrieval is unavailable, limit conclusions to inspected material and label any proposed search as a plan.

Keep a compact log of actual queries, sources, dates, filters, coverage, access failures and the reason for any follow-up. Record counts only when observed. Distinguish results returned, records examined and studies included.

### When to stop

- For an ordinary review, check whether the questions have support, key baselines and recent studies are covered, and material contradictions and counterexamples have been examined. Stop when those needs are met. If targeted follow-ups yield only duplicates or no evidence that changes the answer, report what remains unresolved. Search yield alone cannot establish completeness.
- At an access or budget limit, identify unfinished work and its effect. Never silently widen the permitted source set.
- For systematic work, the agreed protocol determines completion. Freeze the structured question, sources, eligibility, dates and analyses before screening. Track exclusions, uncertain decisions, adjudication, risk of bias and record versus study counts. Report deviations or incomplete steps. A flow diagram alone cannot establish PRISMA compliance.

## Preserve identity and verify claims

Match by normalized DOI, arXiv ID, PMID/PMCID or database identifiers. Strip URL prefixes and lowercase DOIs for matching. Retain exact arXiv versions for evidence. Use title, first author and year only to flag candidates for manual confirmation. Group related preprints, publications, supplements and corrections under a stable study ID after checking the relationship. Keep distinct studies separate. Mark withdrawals and retractions.

For each material claim, inspect the supporting source and record the precise section, table, figure or page. A verified citation establishes bibliographic identity only. For a supplied excerpt or abstract, attribute only what is explicit and record the access level. Do not infer missing numbers, protocols or uncertainty. Use null for unknown values and explain why.

Track three independent properties for each claim or result.

- **Verification** — `verified` after checking the relevant primary passage, `reported_only` for an explicit value in a supplied extract or abstract without full verification, `unverified` when support is missing. Mark a field `not_reported` only after checking the relevant material. Use `not_applicable` for irrelevant fields.
- **Origin** — reported by the source or calculated from identified inputs. For calculations retain the formula, units, denominator and input IDs.
- **Disagreement** — link conflicting items and check version, cohort, protocol and corrections. Preserve both reported values. Explain which version applies and why, or leave the discrepancy unresolved. Never average conflicting reports to settle them.

## Pass evidence between stages

For multi-stage work, pass only the necessary study IDs, versioned sources, claims, results, conflicts and remaining questions. The example below uses fictional data. Reuse the structure when helpful and replace every example value. Follow the user's format and keep the handoff internal unless requested.

```json
{
  "study_id": "S1",
  "sources": [
    {"id": "V1", "version": "preprint v1", "url": null, "access": "supplied_excerpt"}
  ],
  "claims": [
    {"id": "C1", "source_id": "V1", "locator": "Methods", "statement": "A held-out split was used.", "verification": "reported_only", "origin": "reported"}
  ],
  "results": [
    {"id": "R1", "source_id": "V1", "locator": "Table 2", "method": "A", "dataset": "X", "split": "test", "protocol": null, "metric": "accuracy", "value": 84, "unit": "%", "n": null, "verification": "reported_only", "origin": "reported"}
  ],
  "conflicts": [],
  "open_questions": ["Which test cases and scoring protocol were used?"]
}
```

Use unique IDs across the handoff. Include bibliographic metadata and persistent links when available. Connect a discrepancy to all affected IDs and record its status. Carry forward the relevant search log and limits. Do not send full documents, private records or secrets when excerpts and locators suffice.
