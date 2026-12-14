# AI use log

We used AI tools in this project. For every important use we record the prompt, what the AI gave us, what we changed and how we checked it.

---

## 1. Understanding the assignment and choosing a dataset

* **Tool:** Claude
* **Date:** 2026-12-01
* **Prompt (summary, originally in Turkish):** "Explain in detail what this project asks from us." Then: "Other groups chose these datasets, what could we choose?"
* **What the AI gave:** A summary of the handout and three dataset suggestions (Hotel Booking Demand, Default of Credit Card Clients, Bank Marketing) with licence and size information.
* **What we changed:** <!-- fill in -->
* **How we checked:** We opened the dataset's article (DOI 10.1016/j.dib.2018.11.126) and confirmed the licence (CC BY 4.0), the number of rows and the columns ourselves.

## 2. Model plan and data leakage

* **Tool:** Claude
* **Date:** 2026-12-01
* **Prompt (summary):** "How do we build the model, does it fit this dataset?"
* **What the AI gave:** A plan for Task 3 and a warning that `ReservationStatus`, `ReservationStatusDate` and `AssignedRoomType` leak the target.
* **What we changed:** <!-- fill in -->
* **How we checked:** <!-- e.g. we trained once with and once without these columns and compared the scores -->

## 3. Notebook 01_extract.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** "Let's finish the project step by step." (Task 1)
* **What the AI gave:** The repository structure, README and the notebook `01_extract.ipynb` (copy with SHA-256 check, load as text, profile function).
* **What we changed:** <!-- fill in -->
* **How we checked:** We ran the notebook on the real files, compared the row counts with the paper (40,060 and 79,330) and opened a few raw rows to confirm the placeholder values the profile reported.

## 4. Notebook 02_transform.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** We sent the profile tables from `01_extract` and asked for the cleaning notebook (Task 2).
* **What the AI gave:** The notebook `02_transform.ipynb`: stacking H1 and H2, stripping spaces, placeholders to NaN (`Undefined` in `Meal` mapped to `SC` as defined in the paper), type conversion, duplicate and invalid-row removal, the curated table without leaking columns, six data checks and the row-count table.
* **What we changed:** <!-- fill in -->
* **How we checked:** <!-- e.g. we compared the row-count table with the profile, checked the paper's definition of Meal = Undefined/SC, and looked at the removed rows with df[guests == 0] -->

**Update (same day):** our own data check `assert not cur.duplicated().any()` failed on the real data. Rows that differed only in dropped columns (e.g. the agent ID) became identical in the curated table. We asked Claude about the error; it added a step that removes these rows too and logs them in the row-count table.

## 5. Notebook 03_model.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** "Now Task 3, the model."
* **What the AI gave:** The notebook `03_model.ipynb`: stratified train/test split before any fitting, preprocessing inside a scikit-learn Pipeline (median imputation, one-hot encoding with rare categories grouped), a most-frequent baseline and a random forest, metrics (accuracy, precision, recall, F1, ROC-AUC), confusion matrices, a train/test gap check and a short demonstration of target leakage with `ReservationStatus`.
* **What we changed:** <!-- fill in -->
* **How we checked:** <!-- e.g. the baseline's ROC-AUC is exactly 0.5 and its recall is 0, as expected; the leakage demo gives F1 ≈ 1.0 with ReservationStatus -->

## 6. Notebook 04_explain.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** We sent our model results and asked for Task 4 (explanations).
* **What the AI gave:** The notebook `04_explain.ipynb`: the same model rebuilt with the same seed, permutation importance on the original columns (F1 drop), a SHAP summary plot, and SHAP waterfall plots for three test bookings (correct cancelled, correct not cancelled, one false alarm). It also gave the list of limitations of these methods.
* **What we changed:** <!-- fill in -->
* **How we checked:** The rebuilt model gives the same test F1 as in 03_model. The notebook checks that base value + sum of SHAP values equals the model's predicted probability for each of the three bookings. <!-- add your own checks -->

## 7. Interpreting the SHAP results (Task 4 comment)

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** We sent our permutation importance, SHAP summary and the three waterfall plots and asked what a waterfall plot is and how to read ours.
* **What the AI gave:** An explanation of waterfall plots, an interpretation of our three cases, the note that the base value is 0.5 because of `class_weight="balanced"`, and a draft of the comment section in 04_explain.
* **What we changed:** <!-- fill in -->
* **How we checked:** <!-- e.g. df.groupby("DepositType")["IsCanceled"].mean() to confirm that most non-refundable bookings were cancelled -->

## 8. Notebook 05_ethics.ipynb

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** "Now Task 5."
* **What the AI gave:** The notebook `05_ethics.ipynb`: per-country metrics (F1, FPR, predicted cancel rate) for the five largest countries, the same model trained without `Country`, k-anonymity on ten quasi-identifiers with two generalisation levels, suppression counts for k = 5, the effect of generalisation on F1 / ROC-AUC, and a KVKK section.
* **What we changed:** <!-- fill in -->
* **How we checked:** <!-- e.g. the overall F1 at the start equals 03_model; we counted one unique booking by hand with df.groupby(QI).size() -->

## 9. Comments for 05_ethics and documentation files

* **Tool:** Claude
* **Date:** 2026-12-14
* **Prompt (summary):** We sent `ethics_results.md` and asked what to write in the comment section; then asked for the threat map, datasheet and model card (no templates were available, so standard formats were used).
* **What the AI gave:** A draft comment for 05_ethics (fairness, effect of removing Country, k-anonymity), `docs/threat_map.md`, `docs/datasheet.md` (based on Gebru et al.) and `docs/model_card.md` (based on Mitchell et al.) filled with our results.
* **What we changed:** <!-- fill in -->
* **How we checked:** We compared every number in the model card with our notebook outputs and `docs/ethics_results.md`. <!-- add more -->
