# HW 2 — Engineering Data Analysis (Weeks 3–4)

**Released:** Week 3 · **Due:** before Week 5\
**Notebooks:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/02_NumPy_and_Pandas_with_Real_Engineering_Data.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/03_Statistics_and_Uncertainty_for_Engineers.ipynb)

## Goal
Take a **real, imperfect** sensor or lab dataset, turn raw measurements into engineering quantities, and state your conclusions **with uncertainty**.

## Choose ONE role and dataset
| Role | Dataset | Your engineering question (pick one or propose your own) |
|---|---|---|
| **Air-quality engineer** for a city | [`beijing_pm25.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/beijing_pm25.csv): hourly PM2.5 and weather, 2010–2014 | How many days per year exceed the WHO 24-h guideline? Is winter worse than summer, by how much, and with what 95 % CI? |
| **Energy auditor** for a homeowner | [`household_power_3weeks.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/household_power_3weeks.csv): one reading per minute, `?` = missing | Daily kWh and peak demand. What share goes to the water heater/AC (sub-meter 3)? What is the uncertainty from the outage? |
| **Climate-data analyst** | [`co2_mauna_loa_raw.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/co2_mauna_loa_raw.csv): NOAA monthly CO₂, a broken header and sentinels | Growth rate in ppm/yr by decade, with uncertainty. Is the 2010s growth rate significantly higher than the 1990s? |
| **HVAC design engineer** | [`melbourne_daily_min_temp.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/melbourne_daily_min_temp.csv): 10 years of daily minimum temperature | The design (1st percentile) winter temperature with a bootstrap CI. Has it changed between the first and second five years? |
| **Concrete QC engineer** | [`concrete_strength.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/concrete_strength.csv): 1,030 lab tests | Do mixes with fly ash reach the same 28-day strength as mixes without? Is any difference *engineering*-significant for a 30 MPa spec? |

## Required parts
1. **Import and inspect** (`info`, `describe`, missing-value counts). List every data-quality issue you find.
2. **Fix types and units:** timestamps, sentinel values → NaN, and conversion to SI where needed.
3. **Engineering quantities:** compute at least **two** derived quantities from the raw columns (e.g., kWh from kW, exceedance days, a growth rate).
4. **Summaries:** `groupby` and/or `resample` tables that answer your question.
5. **Uncertainty:** a 95 % confidence interval (t-based or bootstrap) for your key number, **and** one propagation of uncertainty (analytical or Monte Carlo) through a formula.
6. **Significance:** one hypothesis test. Then discuss **statistical vs. engineering significance** in 3–4 sentences of your own.
7. **Three figures**, each with units and a takeaway sentence.
8. **AI coding challenge reflection:** paste one AI-generated code cell you used or rejected, and explain what it got right and wrong.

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
