# Model card · SEC standard-tag mapper, version 2

**Owner:** Nathan Vella · **Registry:** `models:/sec-standard-tag-mapper/2` · **Training cutoff:** 31 March 2016

## What a research manager can use it for

When a company invents its own accounting tag, an analyst needs to know which standard tag might describe the same thing. This mapper reads the custom tag name, the company's line label and the type of financial statement. It returns five standard tags in ranked order. The supplied TF-IDF method compares words and pairs of words with taxonomy labels and lines used by other filers.

Use the list to narrow a search. The analyst reads the cited statement and checks what the line includes before approving a mapping or releasing a figure. For example, sales of goods can be just one part of total sales. Similar wording alone cannot settle that distinction.

| Question an analyst might ask | Result on 345 later cases |
|---|---:|
| How often was the first suggestion the expected tag? | 115/345 (33.33%) |
| How often did the five suggestions include it? | 201/345 (58.26%), 95% interval 52.66–63.77% |
| **Baseline** — How often did taxonomy names and labels alone find it in the first five? | 150/345 (43.48%) |

**When to reject all five.** The expected tag was missing in 144 of 345 cases (41.74%). The registered mapper returns five names without a confidence score or a “none of these” flag. If the filing supports none of them, reject the list manually and leave the mapping unresolved for further investigation.

**How the service differs.** The financial-question API builds its own mapper and [uses only the first suggestion](../src/sec_analyst/custom_map.py) for custom income-statement lines. In 86 of the 345 test cases the expected tag ranked second to fifth. A first-choice workflow would miss those matches. Every proposed financial figure requires analyst review. We measure [answer accuracy separately](evidence/rd2/task-3-measurement.md#service-results-by-question-type).

## What a regulator or reviewer can trace

We set aside 486 of the 972 companies with inferred matches across 2016. Removing their lines left **6,022 January–March filings** with eligible standard lines for the vocabulary and search index.

The April–December test covered 345 **company and custom tag pairs** that first appeared in those quarters. They came from 278 of the excluded companies. Of those, 218 already had eligible standard lines in Q1. Excluding them prevented the mapper from learning their wording. To infer the expected tag, we looked for the same company's figure for the same period and statement type under a standard tag in another filing. These matches can be mistaken and cover only cases with such evidence.

| Statement type | Expected tag in the first five |
|---|---:|
| Balance sheet | 148/249 (59.44%) |
| Cash flow | 31/55 (56.36%) |
| Income | 16/28 (57.14%) |
| Equity | 6/12 (50.00%) |
| Comprehensive income | 0/1 |

These are [labelled test cases](evidence/rd2/task-6.md), a subset of the lines counted for input monitoring. One comprehensive-income case tells us very little about performance on that statement type.

We resampled whole companies 10,000 times to estimate the interval. The evidence covers the 2016 filing mix and taxonomy. Performance on later taxonomy releases requires fresh evaluation. This version supports company-filing research. Automatic publication of figures and individual credit decisions fall outside its evaluated use.

Training commit `32d16c6`, MLflow training run `433508d40ff64b7a9beff45d995f7f96`, evaluation run `704dd329ca6c47e1a2d2c58caeefeac5`. The registry record contains the full training and holdout fingerprints. [Version evidence](evidence/rd2/registry-results.json) · [Evaluation and intervals](evidence/rd2/task-3-measurement.md)

## What the on-call engineer does

Nathan Vella covers both the on-call and owner roles in this individual project. Only Nathan may move the local MLflow `champion` alias. The financial-question API loads its mapper separately, so a registry switch leaves the API unchanged. From the project root, run `python -m sec_analyst.rd2_monitoring` to replay the 2016 quarterly alerts.

| Signal | Action | Owner |
|---|---|---|
| Statement mix shifts by ≥10% from Q1, or quarterly top-five falls below 52.66% | Investigate missed tags, new filers, label coverage and taxonomy changes. Keep the current version during review if it passes integrity checks. | On-call engineer |
| Two consecutive quarters score below 52.66% | Train a candidate. A missing score prompts a label check and breaks the sequence. | On-call engineer |
| A candidate is ready | Require higher top-five accuracy on the same fresh cases, passing CI and a verified fallback. Review new errors and uncertainty before approving a switch. Record the decision. | Nathan Vella |
| Version 2 fails to load or cannot reproduce its saved rankings on unchanged inputs | Check the registry, data and environment first. Roll back only if the fault is specific to version 2 and version 1 passes verification. If neither verifies, suspend mapper use and refer cases to an analyst. | Nathan Vella |

**Why investigate first?** The 52.66% floor comes from all 345 forward cases. Q4 had just 70 cases, with 36 hits (51.43%) and a 95% interval of 39.13–63.89%. That interval spans the floor. Q4's 10.45% drift and low score called for investigation. A second low quarter would give stronger evidence of persistent loss. February scored 191/345 against March's 201/345, so a low score alone gives no reason to revert. [Monitoring results](evidence/rd2/task-5.md)

**Training.** To reproduce March, run `python -m sec_analyst.rd2_registry fit march`. The current command supports only February and March 2016. For a new window, record the cutoff before scoring, adapt the training window and keep test companies out of fitting. Freeze a test period later than both training windows. Log both versions' results, data fingerprints and code revision in MLflow.

**Promotion.** Score both versions on those same new cases. Inspect the cases the candidate gets wrong that the champion got right. Estimate uncertainty in the top-five difference by resampling whole companies together for both versions. If the gain is too uncertain to justify the switch or the new errors are unacceptable, retain the champion and document why. A single extra hit on the old 345 cases cannot establish improvement on new filings.

Run `make ci` for the [existing release checks](evidence/rd2/task-3-measurement.md#release-gate-evidence). These require lint, tests and data validation to pass, original answer accuracy ≥93.4%, company-split top-five ≥56.8%, at least 182/345 forward hits, some verified answers for each wording and zero incorrect verified figures. CI rebuilds the reference fits. A new candidate still needs its own comparison and a documented reason to replace the champion.

**Rollback rehearsal only.** In the local RD2 environment this drill switches to March, then February, then restores March. It checks all 345 ordered lists at each step. Do not use the drill to leave February selected.

```bash
february_v1=7544afb5e79542c0907469a0bfda8024
march_v2=433508d40ff64b7a9beff45d995f7f96
march_repeat=9e9bc1fbf997480ba1be2e4189404a4b
python -m sec_analyst.rd2_registry demo "$february_v1" "$march_v2" "$march_repeat"
```

**Incident rollback.** Load version 1 directly and check all 345 ordered lists against February's [saved fingerprint](evidence/rd2/registry-results.json). If they match and the rollback conditions above hold, use the project's local MLflow client to call `client.set_registered_model_alias("sec-standard-tag-mapper", "champion", 1)`. Confirm the alias points to 1, reload `models:/sec-standard-tag-mapper@champion` and repeat the check before resuming use. Record the fault, switch and verification result. [Tested rollback and registry setup](evidence/rd2/task-4.md)
