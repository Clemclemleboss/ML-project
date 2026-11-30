# Tensile Response Prediction using ML

A Machine Learning surrogate model to predict the tensile mechanical response (breaking load/stress) of round structural steel specimens directly from geometric parameters and material constants. 

## 📌 Project Overview

* **Objective:** Predict tensile failure response directly from specimen geometry and material constants to replace time-consuming physical testing.
* **Dataset:** EPFL RESSLab Database (~350 uniaxial tensile tests across 11 structural steel grades).
* **Task Type:** Supervised Regression ($X \in \mathbb{R}^7 \to Y$).
* **Features ($X$):** Specimen diameter ($d$), slenderness ratio ($L_0/d$), shoulder radius ($R$), Young's Modulus ($E$), yield strength ($\sigma_y$), isotropic hardening parameter ($Q$), isotropic hardening rate ($b$).
* **Target ($Y$):** Rupture stress / force ($\hat{y}$).

## 📁 Repository Structure

```text
Group_XX_DS_Project/
├── requirements.txt            # Package dependencies
├── notebooks/
│   └── project_pipeline.ipynb  # Main project notebook (data engineering, baseline & models)
├── report/
│   └── Report_Group_XX.pdf     # Technical report
├── ai_governance/
│   ├── CONTRIBUTIONS.md        # Team ownership matrix
│   ├── PROMPT_LOG.md           # Prompt engineering log
│   └── AI_AUDIT.md             # AI error audit log
└── README.md                   # Project overview
```

## 🛡 AI Governance

Located in `/ai_governance`:

* `CONTRIBUTIONS.md`: Pipeline module ownership per group member.
* `PROMPT_LOG.md`: Log of constrained LLM prompts used.
* `AI_AUDIT.md`: Audit of caught AI logic errors and verified fixes.