# 05 | Evaluation and operations

## Build the benchmark

[09-Benchmark.csv](09-Benchmark.csv) reserves 30 single-restaurant Reels, 15 roundups, 20 promotions, 10 menu pages, 10 news articles, 10 ambiguous examples and 5 expired offers. Assign one primary category per item. The proposed split reserves 20 for a final check. Keep reposts and the same underlying campaign in one split. Do not tune using holdout results.

1. Record the permitted reference, evidence date, local evaluation date and expected outcome before running extraction. Use resolve, review or abstain. Never infer a branch from a chain name alone.
2. In [10-Claims.csv](10-Claims.csv), add one row per claim with the corresponding item ID. For a roundup, add each branch separately. Use cents for USD, local time for schedules, an explicit timezone and evidence pointers for every label.
3. Record predicted results separately from expected labels. Match by item, branch and claim. Record missing and extra predictions. A second reviewer should check uncertain examples before freezing labels.
4. Record the dataset, code and model versions for each run. Compare against the same examples after each change. Report counts alongside percentages. Five expired examples provide a regression check, not a population guarantee.

## Proposed targets

| Measure | Definition | Goal |
|---|---|---|
| Restaurant identification | Correctly identified venues / all identifiable labeled venues | ≥95% |
| Branch identification | Correct branch matches / all branch-resolvable examples | ≥90% |
| Deal precision | Correct emitted deals / all emitted deals, including required restrictions | ≥95% |
| Duplicate rate | Redundant place rows / all created place rows | <2% |
| Attribution | Displayed claims linked to supporting evidence / displayed claims | 100% |
| Expired offers | Expired test offers surfaced as active | 0 |
| Unit cost | Total variable processing cost including retries / distinct processed posts | <$0.05 |

Track recall and abstentions alongside precision. Mark zero denominators as unavailable. Report intake latency separately from the longer-term aspiration of a searchable result in 30 seconds.

## Deal policy

Use **verified** for recent direct restaurant evidence, **reported** for secondary claims, **possibly outdated** for stale or unclear evidence, and **expired** once the window closes. Display the source and last check. The prototype’s 30-day cutoff is provisional. A promotion’s explicit end takes precedence. Require eligibility details for student discounts, codes, purchase minimums, branch restrictions and recurring local hours. Never guarantee limited inventory. A new temporary offer should not erase a regular menu price.

## Failure handling

| Symptom | Response |
|---|---|
| Invalid signature | Reject before parsing. Count failures without retaining private payloads. |
| Unrecognized valid event | Quarantine minimal authorized evidence, add a redacted regression fixture and replay after a parser fix. |
| Rate limit or transient outage | Respect retry instructions, back off with jitter and cap retries. Escalate exhausted jobs. |
| Ambiguous location or missing evidence | Retain the user’s intent, request clarification or put the item in review. |
| Stale feed | Inspect last success, cursor, permission and source changes. Pause if access is revoked. |

Monitor daily intake, unique useful discoveries, caption and media availability, failures by connector, duplicate rate, queue age, processing latency, review backlog and cost. Avoid personal identifiers in telemetry. Treat external text as untrusted input. Define retention and deletion rules per source before enabling live capture, including derived copies and replay fixtures.
