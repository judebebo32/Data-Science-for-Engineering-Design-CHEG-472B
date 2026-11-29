# HW 4 — Your First Engineering ML Model (Regression)

**Released:** Week 7 · **Due:** before Week 8

## Goal
Build, validate and **interpret** a regression model that predicts an engineering quantity. Show that it beats a baseline and that its behaviour makes physical sense.

## Choose ONE prediction problem
| Scenario | Dataset | Target | Notes |
|---|---|---|---|
| Ready-mix plant wants to predict strength before pouring | [`concrete_strength.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/concrete_strength.csv) | `strength` (MPa) | Engineer the water/cement ratio; log(age) helps |
| Winery wants a lab-based quality estimate | [`wine_quality_red.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/wine_quality_red.csv) or white | `quality` (score) | Discuss whether this is really regression or ordinal classification |
| Utility wants next-hour household demand | [`household_power_3weeks.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/household_power_3weeks.csv) | next-hour mean `Global_active_power` (kW) | Use lag features; use a **time-based** split, not a random one |
| City wants tomorrow's PM2.5 | [`beijing_pm25.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/beijing_pm25.csv) | next-day mean PM2.5 | Weather + lag features; time-based split |
| Policy analyst: grid carbon intensity | [`energy_mix_8_countries.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/energy_mix_8_countries.csv) | `carbon_intensity_elec` | Small *n*: be careful about generalising across countries |
| Your own engineering dataset | (instructor approval) | | e.g., from your individual project |

## Required parts
1. **Problem framing:** features, target, units, and who would use the prediction.
2. **Split:** hold out a test set (random or time-based, and justify the choice). Use 5-fold CV on the training set only.
3. **Models:** a **baseline**, **linear regression** and a **random forest** (optionally ridge or gradient boosting). Tune at least one hyperparameter with CV.
4. **Metrics table:** MAE, RMSE and R² for CV (mean ± std) and test, in the target's units.
5. **Plots:** a parity plot (predicted vs. actual, with the y = x line), a residuals vs. predicted plot, and feature importance (permutation importance preferred).
6. **Overfitting check:** compare train and test scores. Is there a gap? What did you do about it?
7. **Engineering interpretation (your own words):** do the most important features make physical sense? Where (in which range of conditions) is the model least reliable? Would you deploy it?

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
