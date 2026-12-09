# Steel Fatigue Strength Prediction using ML

A Machine Learning model to predict the fatigue strength of steels directly from their chemical composition and heat treatment, to avoid long fatigue tests (10^7 cycles).

## Project Overview

* **Objective:** Predict the fatigue strength of a steel from its composition and heat treatment, to help choose a steel before doing the slow and expensive fatigue tests.
* **Dataset:** NIMS MatNavi fatigue database, from Kaggle ([Steel Fatigue Strength Prediction](https://www.kaggle.com/datasets/chaozhuang/steel-fatigue-strength-prediction), Agrawal et al. 2014). It has 437 fatigue tests on 155 different steels, in 3 families: normalized, hardened and tempered, and carburized.
* **Task Type:** Supervised regression (25 inputs → 1 output).
* **Features (X):** 25 inputs in 3 groups:
  * chemical composition: C, Si, Mn, P, S, Ni, Cr, Cu, Mo
  * heat treatment: temperatures, times and cooling rates of normalizing, hardening, carburizing, diffusion, quenching and tempering
  * reduction ratio and inclusions: RedRatio, dA, dB, dC
* **Target (Y):** Rotating bending fatigue strength at 10^7 cycles (MPa).
* **Method:**
  * The data are split train / validation / test (70 / 15 / 15) by steel and stratified by family, to avoid data leakage.
  * The baseline is a linear regression.
  * 7 models are tuned with GridSearchCV and GroupKFold.
  * The final model is tested once on the test set.
* **Result:** the final model is an SVR. Its test error is 29.3 MPa (5.3% of the mean, R² = 0.968), against 42.9 MPa for the baseline.

## Repository Structure

```text
ML_Project/
├── requirements.txt                    # Package dependencies
├── notebooks/
│   ├── week2_data_preparation_baseline.ipynb   # (data preparation, baseline)
|   |── week3_model_development.ipynb   # model selection
|   ├── week4_final_evaluation.ipynb    # final evaluation
│   ├── Kaggledata.csv                  # Raw dataset
│   └── fatigue_clean.csv               # Cleaned dataset (created by the notebook)
├── report/
│   └── ML_Project_Final_Report.pdf           # Technical report
├── ai_governance/
│   ├── CONTRIBUTIONS.md                # Team ownership matrix
│   ├── PROMPT_LOG.md                   # Prompt engineering log
│   └── AI_AUDIT.md                     # AI error audit log
└── README.md                           # Project overview
```

## AI Governance

Located in `/ai_governance`:

* `CONTRIBUTIONS.md`: Pipeline module ownership per group member.
* `PROMPT_LOG.md`: Log of the LLM prompts used.
* `AI_AUDIT.md`: Audit of AI use, caught AI errors and verified fixes.
