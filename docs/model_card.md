# Model card: Hotel booking cancellation classifier

Format based on *Model Cards for Model Reporting* (Mitchell et al., 2019).

## Model details
* **Type:** random forest classifier (scikit-learn), 200 trees, `max_depth=20`, `min_samples_leaf=5`, `class_weight="balanced"`, `random_state=42`.
* **Preprocessing (inside the pipeline):** median imputation for numbers; most-frequent imputation and one-hot encoding for categories (categories with fewer than 50 training rows grouped together).
* **Developed by:** Muhammed Taşdemir and Selim Can Kirli for AIDE2107, Istanbul University, December 2026. Code: `notebooks/03_model.ipynb`.

## Intended use
* **Purpose:** predict whether a hotel booking will be cancelled (`IsCanceled`), as a course project.
* **Intended users:** students and instructors of the course.
* **Out of scope:** real decisions about guests (deposits, overbooking, refusing bookings); any use that treats guests differently because of their nationality.

## Factors
* **Relevant groups:** guest nationality (`Country`) – our sensitive variable; hotel type (resort / city).

## Metrics
* **Main metric:** F1 for the cancelled class, because the classes are unbalanced (27.6 % cancelled in the curated data).
* Also reported: accuracy, precision, recall, ROC-AUC, and per-group F1 and false positive rate.
* **Decision threshold:** 0.5 on the predicted probability.

## Training and evaluation data
* Curated Hotel Booking Demand table (see `datasheet.md`), split 80 % / 20 %, stratified by the target, `random_state=42`. Test set: 17,193 bookings.

## Quantitative results (test set)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Baseline (most frequent) | 0.724 | 0.000 | 0.000 | 0.000 | 0.500 |
| **Random forest** | 0.798 | 0.598 | 0.815 | **0.690** | **0.888** |

Training F1 0.743 vs. test F1 0.690 (small gap).

**By country (random forest, with `Country`):**

| Group | n | F1 | False positive rate |
|---|---|---|---|
| Other | 5,536 | 0.674 | 0.247 |
| PRT | 5,324 | 0.741 | 0.213 |
| GBR | 2,101 | 0.645 | 0.160 |
| FRA | 1,766 | 0.578 | 0.162 |
| ESP | 1,397 | 0.714 | 0.194 |
| DEU | 1,069 | 0.622 | 0.200 |

**Without `Country`:** F1 0.640, ROC-AUC 0.845. F1 gap between groups 0.163 → 0.095, but FPR gap 0.087 → 0.198 (false alarms move from Portuguese to foreign guests).

**With privacy generalisation (L2, k = 9):** F1 0.689, ROC-AUC 0.889 – practically no loss.

## Explanations
* Most important features (permutation importance and SHAP): `Country` (especially Portugal), `MarketSegment`, `LeadTime`, `TotalOfSpecialRequests`, `CustomerType`, `RequiredCarParkingSpaces`. See `notebooks/04_explain.ipynb`.

## Ethical considerations
* The model relies strongly on nationality. It over-predicts cancellations for all groups, and false alarms are not equally distributed across countries.
* Removing `Country` does not solve this, because other columns act as proxies.
* The training data can single out individual guests unless it is generalised (k = 1 in the original data).

## Caveats and recommendations
* Predicted probabilities are **not calibrated** (`class_weight="balanced"` moves the average prediction to about 0.5 while the real rate is 0.28); do not read them as real probabilities.
* Data from two Portuguese hotels, 2015–2017 only; the model may not work for other hotels or later years.
* Duplicates were removed because there is no booking ID; some real group bookings may have been removed too.
* If used at all, use as decision support with human review, re-check fairness regularly, and train on the generalised (L2) data.
