# HW 3 — Data Cleaning and Feature Engineering

**Released:** Week 5 · **Due:** before Week 6 · **Notebook:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/04_Messy_Engineering_Data_Challenge.ipynb)

## Goal
Write a **defensible, reproducible** cleaning pipeline, and engineer features that a model could use.

## Part A (required for everyone): the corrupted concrete lab records
Using [`w5_messy_concrete_lab_records.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/w5_messy_concrete_lab_records.csv):
1. Complete the **diagnosis table** (problem, column, number of rows, detection method, fix, justification) for **at least 8** problem types.
2. Write `clean(df) -> df` with **assert** statements that prove: no duplicates; numeric dtypes; positive ages; plausible cement range; standardised lab labels; parsed dates.
3. Compare your cleaned summary statistics with the uncorrupted [`concrete_strength.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/concrete_strength.csv). Which decision changed the means the most?

## Part B (choose ONE): a second messy real-world dataset
| Scenario | Dataset | Cleaning challenge |
|---|---|---|
| Smart-meter data for a utility | [`household_power_3weeks.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/household_power_3weeks.csv) | A multi-day outage and minute gaps: decide **drop vs. interpolate vs. flag** and quantify the effect on daily kWh |
| City air-quality monitoring | [`beijing_pm25.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/beijing_pm25.csv) | 2,067 missing PM2.5 hours: compare dropping, forward-filling and seasonal-median imputation |
| NYC ozone compliance | [`nyc_airquality.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/nyc_airquality.csv) | Missing ozone and solar readings; ambiguous dates; US units |
| Climate record | [`co2_mauna_loa_raw.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/co2_mauna_loa_raw.csv) | A header that doesn't match the rows; -9.99/-0.99 sentinels |

## Part C: feature engineering (on Part A or B)
Create **at least 3** physically meaningful features and explain each one, e.g.:
- the **water/cement ratio** and the binder total (cement + slag + ash) for concrete;
- **hour of day, weekday/weekend and rolling 3-h means** for time series;
- one-hot encoding of categorical columns (wind direction, lab).

Then scale numeric features (standardisation or min–max) and check for multicollinearity (correlation heatmap or VIF). Finally, write two sentences on how you avoided **data leakage**: fit scalers and imputers on training data only.

### How to submit
1. Work in Google Colab: **File → Save a copy in Drive**, then rename it `HWx_LastName.ipynb`.
2. Before submitting, run **Runtime → Restart session and run all**. The notebook must run top to bottom without errors.
3. Download the `.ipynb` file (**File → Download**) and also export a PDF (**File → Print → Save as PDF**). Upload both to **Moodle**.
4. Every figure needs a title, axis labels **with units** and a one-sentence takeaway underneath it.

### Grading (0 / 5 / 10)
| Score | Meaning |
|---|---|
| **10 — Excellent** | Accurate and complete; deep understanding; creative approach; clear, error-free presentation with useful, labelled figures; tools used effectively |
| **5 — Satisfactory** | Mostly complete and partly accurate; basic understanding; standard methods; organised but with minor errors or unclear figures |
| **0 — Needs improvement** | Inaccurate or incomplete; little understanding; poorly organised or confusing; tools not used effectively |

### AI Engineering Log (required)
Add this table at the end of every submission. *"I did not use AI for this assignment"* is an acceptable entry.

| Step | What to write |
|---|---|
| **ASK** | The exact prompt(s) you gave the AI tool |
| **USE** | Which parts of the output you used, and where |
| **VERIFY** | How you checked it: a hand calculation, a known test case, units, a plot |
| **CORRECT** | What was wrong, missing or inefficient, and how you fixed it |
| **REFLECT** | What you understand now that the AI did not do for you |

> Generative AI **may** be used to debug, generate code and brainstorm. It **may not** be used to write your explanations, reports or reflections.
