# Tirzepatide and the Risk of Atherosclerotic Cardiovascular Events


# Supplementary Analysis Code

This repository contains illustrative code related to the study of **atherosclerotic cardiovascular events** among patients treated with **tirzepatide** or **sitagliptin as a placebo proxy** in clinical practice.

**ClinicalTrials.gov IDs**: [NCT07203677]

---

## 🧪 About the Analysis

Primary analyses were conducted on the **Aetion Evidence Platform**, a validated system for generating regulatory-grade real-world evidence and trial emulations. The platform has been benchmarked against FDA Sentinel workflows and evaluated in the RCT-DUPLICATE initiative.

The code provided here is **not sufficient to replicate study results**, as it:
- Does **not include source data** (privacy and data-use restrictions)
- Supplements the Aetion-based analysis by illustrating downstream steps:
  - Post-processing of exported results
  - Plotting and figure generation
  - Follow-up time summaries

> **Outcome focus:** Unless otherwise specified in a given script, MI refers to **myocardial infarction**.

---

## 📁 Contents

| Script | Purpose |
|--------|---------|
| `Cumulative_Incidence_Curve.ipynb` | Plots cumulative incidence curves for **MI** from matched cohorts. |
| `Forest_plots.ipynb` | Generates forest plots from summary tables of **treatment effects** across databases. |
| `Mean_FUP.ipynb` | Summarizes **mean/median follow-up**. |

---

## 📦 Dependencies

These scripts require:

- `pandas`
- `numpy`
- `matplotlib`
- `lifelines`
- `seaborn` *(optional; used in some visualizations)*

Install via:

```bash
pip install -r requirements.txt
