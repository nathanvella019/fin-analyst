# RD2 Task 6 · Model card and student exchange

**Revised 18 December 2026.** Nathan confirmed the two-way review was complete. The [revised March card](../../model_card.md) at commit `088e3b1` is attached to `models:/sec-standard-tag-mapper/2`. The [attachment receipt](model-card-attachment.json) identifies both the [original card](https://github.com/nathanvella019/fin-analyst/blob/4783d80/docs/model_card.md) and its revision. [Version and rollback record](registry-results.json)

## What the peer found

The peer read the card once without a walkthrough. The comments below summarise the feedback Nathan supplied on 18 December. This date records when the feedback was supplied here.

| Reader | Peer feedback | Change to the card |
|---|---|---|
| Manager | Strong overview. Could an analyst tell when all five suggestions were wrong? Which row was the baseline? | Labelled the baseline. Explained that the registered output supplies ranks only and that the analyst can leave a case unresolved. |
| Regulator | The exclusions and timing were ambiguous. Performance by statement type was missing. | Clarified which company and tag pairs were new, counted filings after exclusion and broke down all 345 test cases. |
| On-call engineer | Weakest section. The peer could rehearse a switch but could not decide when to make one. They requested a decision table, pass criteria, training steps, an explanation of quarterly uncertainty and named run IDs. | Added four decision rows, a Q4 example, release checks, a candidate procedure and named variables in the rehearsal. |

## Main change for the diary

The old card said “Nathan decides whether to promote or roll back after checking the evidence and CI.” The new table specifies what the engineer should do if a version fails to load or cannot reproduce its saved rankings. Check for a shared environment or data fault first. Roll back only after confirming a version-specific failure and verifying the fallback.

February found 191 expected tags and March found 201 on the same 345 cases. A low quarterly score alone gives no evidence that reverting would help. Q4 had 70 cases, compared with 190 in Q2 and 85 in Q3. The [measured quarterly intervals](task-5.md) support investigating a single low score before retraining. The peer's illustrative frequency of chance alerts was not measured here.

The peer suggested promoting above 201 hits and letting the engineer switch versions. The revised card keeps [Nathan's existing authority](../../decisions/0015-quarterly-mapper-monitoring.md). It requires a separate candidate assessment because a later training window can overlap the 2016 test. A higher score on reused training cases would be misleading.

## Checks behind the clarification

- **Rollback readiness.** On 18 December, both version 1 and version 2 loaded directly from the local registry. All 345 rankings for each matched that version's saved fingerprint. The champion remained version 2 throughout. Nathan covers both roles locally. [AWS rollback guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/ops_mit_deploy_risks_plan_for_unsucessful_changes.html) supports documenting and testing the recovery procedure. [MLflow alias behaviour](https://mlflow.org/docs/latest/ml/model-registry/workflow/) explains why a client must load through the alias to pick up a switch.

- **Filings.** Using the company split from [Task 1](task-1.md) and the date and standard-line filters from [the registry fit](../../../src/sec_analyst/rd2_registry.py), count distinct Q1 filing IDs before and after excluding the 486 companies. The count fell from 6,532 to 6,022. Of the 278 companies in the forward set, 218 had eligible Q1 lines. The first-seen quarter belongs to each company and custom tag pair.
- **Statement results.** In March run `433508d40ff64b7a9beff45d995f7f96` at commit `32d16c6`, use `rankings.csv`. Match its rows to the frozen CSV, verify the ordered rankings against the [saved fingerprint](registry-results.json), then group by `stmt` and count rows where `stag` matches any of `rank_1` through `rank_5`. The five groups account for 201 hits across 345 cases.

## Decisions after review

- **Promotion.** Both versions must be tested on identical fresh cases after their training windows. Nathan requires higher top-five accuracy, passing CI and a verified fallback. He reviews new errors and uncertainty in the difference before deciding. The [original 182/345 release check](../../decisions/0012-forward-mapper-gate.md) remains in place for the fixed 2016 comparison.
- **Manual rejection.** An analyst can reject the entire shortlist after checking the filing. This is a manual procedure. The [registered model](../../../src/sec_analyst/registered_mapper.py) returns only five ranked names.
- **API integration.** The [financial service](../../../src/sec_analyst/api.py) still builds a separate mapper and [selects one suggestion](../../../src/sec_analyst/custom_map.py) for custom income-statement lines. Loading the champion through the API and verifying a switch through served predictions are future project work. This exercise verified the local registry.

## Verification

At card commit `088e3b1`, local `make ci` passed lint, all 14 tests, both data fingerprints, four-quarter validation and the release gate. MLflow run `bc24f75b2ee74a6ca630d4ab462eb421` recorded 97.35% original answer accuracy, 60.40% company-split top-five, 58.26% forward top-five and zero wrong verified figures.

The version 2 description and the file downloaded from the March training run matched the committed Markdown byte for byte. The original artifact was also verified and retained. The champion remained version 2.
