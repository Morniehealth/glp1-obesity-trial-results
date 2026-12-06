---
license: cc-by-4.0
language:
- en
pretty_name: GLP-1 Obesity Trial Results (Semaglutide 2.4 mg and Tirzepatide)
size_categories:
- n<1K
tags:
- glp-1
- semaglutide
- tirzepatide
- obesity
- clinical-trials
- tabular
configs:
- config_name: results
  default: true
  data_files:
  - split: train
    path: mornie-glp1-trial-results-2026-12.csv
- config_name: trials
  data_files:
  - split: train
    path: mornie-glp1-trials-2026-12.csv
---

# GLP-1 Obesity Trial Results (Semaglutide 2.4 mg and Tirzepatide)

Results of the main randomized trials behind Wegovy (semaglutide 2.4 mg) and Zepbound (tirzepatide), taken from the primary publications and kept exactly as published: body weight change, the share of participants reaching weight-loss thresholds, cardiovascular, sleep apnea and heart failure outcomes, and the adverse event and discontinuation figures the papers report.

- **Version:** 2026.12, released 2026-12-06
- **Coverage:** 15 trials (STEP 1, 2, 3, 4, 5 and 8, SELECT, STEP-HFpEF, SURMOUNT-1 to 5 and the two SURMOUNT-OSA trials), 163 result rows
- **Sources:** each trial's peer-reviewed publication (DOI, PubMed ID and ClinicalTrials.gov number in `trials`). Values come from the abstract unless `source_section` says otherwise. Read 2026-12-06.
- **Publisher:** Mornie Health Inc ([mornie.health](https://mornie.health/)). More open data: [mornie.health/research/glp-1-data](https://mornie.health/research/glp-1-data)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for this compilation. Credit "Mornie Health Inc" and cite the original publications.

> **Important.** These trials studied semaglutide and tirzepatide made by Novo Nordisk and Eli Lilly, now sold as the FDA-approved medicines Wegovy and Zepbound. Compounded semaglutide and tirzepatide are not FDA-approved and were not studied in these trials, so these results may not apply to them. This dataset is for research and reference, not medical advice. Mornie sells compounded semaglutide and tirzepatide.

## Configurations

| Config | File | Rows | What one row is |
|---|---|---|---|
| `results` (default) | `mornie-glp1-trial-results-2026-12.csv` | 163 | One reported figure: trial, arm (or comparison), measure, value, unit, 95% CI, participant counts, timepoint, estimand, where in the paper it is reported |
| `trials` | `mornie-glp1-trials-2026-12.csv` | 15 | One trial: design, arms, population, type 2 diabetes status, participants randomized, treatment length, primary end points, citation (DOI, PMID, NCT) |

```python
from datasets import load_dataset
results = load_dataset("Morniehealth/glp1-obesity-trial-results", "results", split="train")
trials = load_dataset("Morniehealth/glp1-obesity-trial-results", "trials", split="train")
```

## Measures

| Measure | Meaning | Unit |
|---|---|---|
| `body_weight_change` | Mean change in body weight from baseline (or over the period in `timepoint`); negative means weight loss | % |
| `body_weight_difference` | Estimated difference between two arms in `body_weight_change` | percentage points |
| `reached_5pct_weight_loss` (also 10, 15, 20) | Share of participants who lost at least that percentage of body weight | % |
| `reached_5pct_additional_weight_loss` | SURMOUNT-3: share who lost at least 5% more after the lifestyle lead-in | % |
| `kept_80pct_of_lead_in_weight_loss` | SURMOUNT-4: share who kept at least 80% of the weight lost in the lead-in | % |
| `major_adverse_cardiovascular_events`, `mace_hazard_ratio` | SELECT primary end point: cardiovascular death, nonfatal heart attack or nonfatal stroke | %, hazard ratio |
| `ahi_change`, `ahi_difference`, `baseline_ahi` | SURMOUNT-OSA: apnea-hypopnea index | events per hour |
| `kccq_css_change`, `kccq_css_difference` | STEP-HFpEF: Kansas City Cardiomyopathy Questionnaire clinical summary score (higher is better) | points |
| `six_minute_walk_change`, `six_minute_walk_difference` | STEP-HFpEF: 6-minute walk distance | m |
| `waist_circumference_change` | SURMOUNT-5 | cm |
| `any_adverse_event`, `gi_adverse_events`, `serious_adverse_events` | Share of participants with the event, as reported | % |
| `discontinued_due_to_adverse_events`, `discontinued_due_to_gi_events`, `discontinued_treatment_any_reason` | Share who stopped treatment, as reported | % |
| `n_randomized` | Participants randomized to the arm | participants |

## How the data was collected

- One row per figure as printed in the source: no rounding, no recalculation, no figures from press releases or summaries. A weight reduction reported as a positive number (for example "25.3% reduction") is stored as a negative change (-25.3).
- `estimand` is filled in only where the source names it (treatment-regimen or efficacy). Other rows use the estimand of the paper's primary analysis.
- `participants` and `denominator` are filled in only where the source gives the count.
- Trials report different measures, so empty cells mean "not reported in the source used", not zero.
- Trials differ in population, length, lead-in design and background lifestyle program; compare across trials with care.

## Citation

```
Mornie Health Inc. (2026). GLP-1 Obesity Trial Results, version 2026.12 [Data set]. Hugging Face. https://huggingface.co/datasets/Morniehealth/glp1-obesity-trial-results
```

Corrections: care@mornie.health, with a link to the source that shows the correct figure.
