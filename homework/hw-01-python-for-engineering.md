# HW 1 — Python for Engineering

**Released:** Week 2 · **Due:** before Week 3 class · **Weight:** one of 10 HWs (15 % total)\
**Starter:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/01_Getting_Started_with_Python_in_Colab.ipynb) (reuse its functions)

## Goal
Build a small, **tested** Python engineering calculator for one real-life scenario, and use it to make a design decision.

## Choose ONE scenario
| # | Scenario | What you compute | Design question |
|---|---|---|---|
| A | **Campus chilled-water loop**: water at 7 °C, 40 L/s, 300 m of steel pipe | Re, f (laminar/turbulent), ΔP, pump power, annual electricity cost | Which standard pipe diameter minimises **10-year cost** (pipe cost of $/m given by you + energy)? |
| B | **Compressed-air tank safety**: 0.5 m³ receiver | Ideal-gas vs. van der Waals pressure as T rises from 20 to 80 °C | At what temperature does the tank exceed its 10 bar rating? How large is the ideal-gas error? |
| C | **Counter-flow heat exchanger** heating process water | LMTD, duty Q, required area A = Q/(U·LMTD) | Area needed for 3 outlet-temperature targets; when does parallel flow become impossible? |
| D | **E-bike battery pack**: 18650 cells | Series/parallel count, pack voltage, energy (Wh), range for a given Wh/km | The cheapest pack that gives a 50 km range with a 20 % reserve |
| E | **Rooftop solar for a dorm** | Panel output vs. irradiance and temperature (a simple temperature-coefficient model), daily kWh | How many panels to cover 60 % of a 400 kWh/day load in June? |
| F | **Your own idea** from a lab, an internship or another course | (approve with the instructor) | |

## Requirements
1. **Functions:** at least **3** documented functions (docstring with units) that compute your quantities.
2. **Hand check:** compute one case by hand (a photo or typed Markdown) and show that Python matches it, using `assert abs(py - hand) < tol`.
3. **Design table:** loop over at least **6** design options and build a `pandas` DataFrame of the results.
4. **Plot:** at least one labelled figure (with units) that shows the trade-off, plus a one-sentence takeaway.
5. **Recommendation:** 3–5 sentences, written by you, stating your recommended design and its main assumption.
6. **Data touch:** load **one** real file (**your own Individual Project 1 app CSV** (recommended), [`nyc_airquality.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/nyc_airquality.csv) or [`household_power_3weeks.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/household_power_3weeks.csv)) and use one real number from it in your scenario (e.g., the mean summer temperature or a peak household load). Report how many missing values the column had.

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
