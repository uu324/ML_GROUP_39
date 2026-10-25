# Plan: finish the homework from the teammates' notebooks (Option B)

Deadline: 26.10.2026 17:59. Deliverables: notebook set named `Homework_Group39`, plus a 2-page PDF.
Rules from `CLAUDE.md` still apply: vanilla scikit-learn only, nothing fitted on `test.csv`, validation in time order, `ID` untouched, notebooks run top to bottom.

Order of work: model first (Phase 1), then fix the upstream notebooks (Phase 2), then re-run and write up (Phases 3 and 4).

## Phase 0. Environment (before anything else)

- The saved `outputs/*.joblib` files were written with a different pandas version and do not load here (pandas 2.3.3).
- Re-run 02 and then 03 locally to regenerate both files, then check the shapes match the notebook text (97 features, 3 folds).

## Phase 1. Notebook `04_Modelling.ipynb`

Input: `outputs/feature_selection_data.joblib`. Output: `outputs/model_results.joblib` and `submission.csv`.

1. Load and sanity-check: three feature sets (Full, Majority, Unanimous), three expanding folds, and the final train/test matrices with the same columns.
2. Metrics, with a short justification: ROC AUC as the main score, balanced accuracy at the chosen threshold, and the majority-class baseline for reference. No F1 on the positive class, because it favours predicting everyone positive (classes are about 56% positive).
3. Models, all vanilla scikit-learn:
   - Logistic regression with `StandardScaler` inside a `Pipeline`. The saved matrices are unscaled, and the scaler must be fitted per training fold.
   - Random forest.
   - `HistGradientBoostingClassifier`.
   - A soft-vote ensemble of the above if it helps in validation.
4. Experiment grid: model x feature set (Full, Majority, Unanimous), scored per fold and averaged. Show the table and one figure, no decorative plots.
5. Light tuning of the best one or two models. Use a time-ordered search on the same folds, with a small grid.
6. Threshold: pick it on out-of-fold validation predictions by balanced accuracy. Report the chosen value and the score with and without it.
7. Final fit on all of train using the final feature list from notebook 03, predict `test.csv`, and write `submission.csv` in the `sample_submission.csv` format (`ID`, `repeat_purchase_90d`, 0/1 labels). Assert the IDs and row count match the sample file and that there are no NaNs.
8. Compare the validation AUC with the existing `homework/` pipeline (`results.json`). If the new pipeline is clearly worse, we find out why before Phase 2.

Open question for you: should the first version use the feature sets exactly as notebook 03 produced them? I assume yes, so that Phase 2 changes show up as a measured difference.

## Phase 2. Fixes upstream (after model feedback)

| # | Fix | Notebook |
|---|---|---|
| 1 | Test `random_noise` explicitly (Spearman and KS test), report it, and drop it from the predictors | 01, 02 |
| 2 | Add missing-indicator columns for the structural-missingness history features, before median imputation | 02 |
| 3 | Decide on `postal_area` and `municipality` (near-unique per customer, so identifier-like): drop them or justify keeping them with a validation comparison | 02, 03 |
| 4 | Look at skew in the money columns (log1p or keep as is), and compare it in validation | 02 |
| 5 | Clean stale text: "146 predictors", "four folds", "RFE budget 46, 46", the duplicated 5.3 text, and the empty-rows table row | 02, 03 |
| 6 | Make 02 and 03 run cleanly from `Notebooks 2/` with relative paths | all |

After each fix, re-run 04 and note the AUC change, so the report can say which decisions mattered.

## Phase 3. Packaging

- Rename and order the notebooks as `Homework_Group39` (one zip with 01, 02, 03, 04).
- Decide the language of `Clientes_*` (currently Portuguese) and make it consistent with the rest.
- Keep rejected experiments in the notebooks but commented out, as the course asks.
- A final top-to-bottom run of every notebook from a clean state.

## Phase 4. 2-page PDF (`report.tex`)

- A schematic of the stages: cleaning, customer join, time-ordered folds, encoding, feature selection by three methods and voting, model, threshold, prediction.
- Short rationale for each step, and every number taken from a run.
- Plain prose, no em dashes, as in the existing report. Put it in the same folder as the notebooks, or reuse `homework/report/` as the template.

## Risks

- The time limit is two days, so Phase 1 comes first and Phase 2 is ordered by expected impact.
- Notebook 03 chooses the features per fold, so a feature set can differ between folds. Models must be refit per fold and never share a fitted selector.
- If the new pipeline scores below the old `homework/` one, we fall back to Option A for the submission file and keep the notebooks as the documented work.
