# AI use log

We used AI tools in this project. For every important use we record the prompt, what the AI gave us, what we changed and how we checked it.

---

## 1. Understanding the assignment and choosing a dataset

* **Tool:** Claude
* **Date:** 2026-12-01
* **Prompt (summary, originally in Turkish):** "Explain in detail what this project asks from us." Then: "Other groups chose these datasets, what could we choose?"
* **What the AI gave:** A summary of the handout and three dataset suggestions (Hotel Booking Demand, Default of Credit Card Clients, Bank Marketing) with licence and size information.
* **What we changed:** We chose Hotel Booking Demand from the three suggestions and registered the DOI link of the original article instead of a Kaggle copy, so that we work with the two original files.
* **How we checked:** We downloaded the files from the article's supplementary material and confirmed in `01_extract` that the row counts match the paper (40,060 and 79,330).

## 2. Model plan and data leakage

* **Tool:** Claude
* **Date:** 2026-12-01
* **Prompt (summary):** "How do we build the model, does it fit this dataset?"
* **What the AI gave:** A plan for Task 3 and a warning that `ReservationStatus`, `ReservationStatusDate` and `AssignedRoomType` leak the target.
* **What we changed:** Nothing; we followed the plan and removed the leaking columns in `02_transform`.
* **How we checked:** The leakage demonstration in `03_model` gives F1 = 1.000 with `ReservationStatus` and 0.374 without it.

## 3. Notebook 01_extract.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** "Let's finish the project step by step." (Task 1)
* **What the AI gave:** The repository structure, README and the notebook `01_extract.ipynb` (copy with SHA-256 check, load as text, profile function).
* **What we changed:** We put the CSV files directly into `data/raw/` instead of `downloads/`. On Colab the `docs/` folder did not exist in our repository, so the notebook was changed to create it.
* **How we checked:** We ran the notebook on the real files; the row counts match the paper (40,060 and 79,330) and both files have the same 31 columns.

## 4. Notebook 02_transform.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** We sent the profile tables from `01_extract` and asked for the cleaning notebook (Task 2).
* **What the AI gave:** The notebook `02_transform.ipynb`: stacking H1 and H2, stripping spaces, placeholders to NaN (`Undefined` in `Meal` mapped to `SC` as defined in the paper), type conversion, duplicate and invalid-row removal, the curated table without leaking columns, six data checks and the row-count table.
* **What we changed:** Nothing at first. When we ran it, our own check `assert not cur.duplicated().any()` failed; we sent the error and the notebook was changed (see the update above).
* **How we checked:** After the fix all six checks passed. The row-count table (`docs/row_counts.md`) shows each removed group: 31,994 duplicates, 166 bookings with 0 guests, 2 price outliers and 1,267 new duplicates, leaving 85,961 rows.

**Update (same day):** our own data check `assert not cur.duplicated().any()` failed on the real data. Rows that differed only in dropped columns (e.g. the agent ID) became identical in the curated table. We asked Claude about the error; it added a step that removes these rows too and logs them in the row-count table.

## 5. Notebook 03_model.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** "Now Task 3, the model."
* **What the AI gave:** The notebook `03_model.ipynb`: stratified train/test split before any fitting, preprocessing inside a scikit-learn Pipeline (median imputation, one-hot encoding with rare categories grouped), a most-frequent baseline and a random forest, metrics (accuracy, precision, recall, F1, ROC-AUC), confusion matrices, a train/test gap check and a short demonstration of target leakage with `ReservationStatus`.
* **What we changed:** We kept the code and settings; we added our own comment in section 9 based on our results.
* **How we checked:** The baseline has recall 0 and ROC-AUC 0.500, as expected for a model that always predicts the majority class. Training F1 (0.743) and test F1 (0.690) are close. The leakage demo gives F1 = 1.000 with `ReservationStatus`.

## 6. Notebook 04_explain.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** We sent our model results and asked for Task 4 (explanations).
* **What the AI gave:** The notebook `04_explain.ipynb`: the same model rebuilt with the same seed, permutation importance on the original columns (F1 drop), a SHAP summary plot, and SHAP waterfall plots for three test bookings (correct cancelled, correct not cancelled, one false alarm). It also gave the list of limitations of these methods.
* **What we changed:** We did not change the code.
* **How we checked:** The rebuilt model gives the same test F1 as in 03_model (0.690). The notebook checks that base value + sum of SHAP values equals the model's predicted probability for each of the three bookings, and the two lines matched.

## 7. Interpreting the SHAP results (Task 4 comment)

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** We sent our permutation importance, SHAP summary and the three waterfall plots and asked what a waterfall plot is and how to read ours.
* **What the AI gave:** An explanation of waterfall plots, an interpretation of our three cases, the note that the base value is 0.5 because of `class_weight="balanced"`, and a draft of the comment section in 04_explain.
* **What we changed:** We added the draft comment to section 6 of `04_explain`.
* **How we checked:** We compared the numbers in the comment with our own plots (e.g. `Country_PRT` +0.11 in case 1, parking space −0.15 in case 2, probability 0.904 in the wrong case).

## 8. Notebook 05_ethics.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** "Now Task 5."
* **What the AI gave:** The notebook `05_ethics.ipynb`: per-country metrics (F1, FPR, predicted cancel rate) for the five largest countries, the same model trained without `Country`, k-anonymity on ten quasi-identifiers with two generalisation levels, suppression counts for k = 5, the effect of generalisation on F1 / ROC-AUC, and a KVKK section.
* **What we changed:** The first draft of the comment had a placeholder for the overall F1 without `Country`; we took the value (0.640, ROC-AUC 0.845) from our own output.
* **How we checked:** The overall F1 at the start of the notebook (0.690) equals 03_model, and all numbers in the comment match `docs/ethics_results.md`.

## 9. Comments for 05_ethics and documentation files

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** We sent `ethics_results.md` and asked what to write in the comment section; then asked for the threat map, datasheet and model card (no templates were available, so standard formats were used).
* **What the AI gave:** A draft comment for 05_ethics (fairness, effect of removing Country, k-anonymity), `docs/threat_map.md`, `docs/datasheet.md` (based on Gebru et al.) and `docs/model_card.md` (based on Mitchell et al.) filled with our results.
* **What we changed:** We added our names to the model card and our names and student numbers to the README.
* **How we checked:** We compared every number in the model card with our notebook outputs and `docs/ethics_results.md`.

## 10. Report

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** "Write the 2-page report with the six required headings."
* **What the AI gave:** A draft of the report based on our results, plus the contribution statement.
* **What we changed:** We gave the real row counts from `docs/row_counts.md` and our contributions. The first version was 4 pages as a PDF, so we asked for it to be shortened twice until the report fit on 2 pages.
* **How we checked:** We exported the report as a PDF and checked that the report itself is 2 pages (the contribution statement is on page 3) and that the numbers match our notebook outputs.
