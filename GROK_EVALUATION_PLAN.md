# GROK evaluation plan — proposed 30 days

## Preconditions
Confirmed authorized access and applicable terms; permitted model interfaces, test budget and privacy policy. No assumption that Grok Ultra includes API credits, and no claim of partnership, acceptance or live integration. Use synthetic fixtures and bounded tools only. Human approval remains independent of the model.

## Protocol
Before runs, freeze fixture manifest, tool contracts, test cases, model/version, prompt variants, budgets, acceptance criteria, failure taxonomy and repetition counts. Compare matched tasks with identical budgets and criteria; label different interfaces or model versions. Record every attempted run, failure and denial, with separate denominators. For comparative tests, alternate order and repeat runs; report sample size, median and tail latency, not only successes. No model may approve its own privileges.

| Period | Tasks | Measures |
|---|---|---|
| Week 1 (days 1–7) | Tool calling, schema compliance, structured outputs | Valid calls / attempted calls; schema-valid outputs / all outputs; invalid fields and repair attempts. |
| Week 2 (days 8–14) | Multi-step planning, dependencies, orchestration | Completed tasks / attempted tasks; dependency violations; correct handling of failed prerequisite steps. |
| Week 3 (days 15–21) | Engineering reasoning, geometry verification, recovery | Fixture tolerance pass count; dimensional error in mm; verified recoveries / induced failures. |
| Week 4 (days 22–28) | Long-horizon tasks, matched comparison, sanitized feedback | Completion by task type; retry counts; median and p95 latency when sample size permits; failure categories. |
| Days 29–30 | Reconcile evidence and prepare feedback | Reproducibility checks, limitations, reviewed public report. |

## Deliverables and developer value
Versioned test manifest, per-week aggregate tables with denominators, redacted reproducible failure cases, schema/structured-output examples, dependency and recovery failures, geometry discrepancies, and a sanitized final comparison. Offer actionable feedback to the model developer only where sharing is authorized. Never publish raw tokens, private project details, production logs or proprietary designs. Do not merge unrelated test scopes into a single platform success rate.

## Stop conditions
Missing authorization, disclosure uncertainty, schema contract drift, attempted privilege escalation, uncontrolled side effects or insufficient evaluation budget. Record and stop the affected scenario rather than relaxing authorization.
