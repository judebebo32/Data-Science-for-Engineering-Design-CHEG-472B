# HW 5 — EDA and Engineering Data Story

**Released:** Week 6 · **Due:** before Week 7

> *The syllabus schedule skips the number HW 5. This assignment fills that slot and accompanies Week 6.*

## Goal
Explore a dataset thoroughly and communicate **one clear engineering insight** to a non-specialist decision-maker.

## Choose ONE audience and dataset
| Audience | Dataset | Prompt |
|---|---|---|
| **City council** | [`beijing_pm25.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/beijing_pm25.csv) | Which weather conditions drive the worst pollution episodes, and when should alerts be issued? |
| **Plant manager** | [`concrete_strength.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/concrete_strength.csv) | Which mix ingredients matter most for strength, and where are the diminishing returns? |
| **Energy minister** | [`energy_mix_8_countries.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/energy_mix_8_countries.csv) | Which countries decarbonised their grid fastest since 2000, and what changed in their mix? |
| **Winemaker** | [`wine_quality_red.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/wine_quality_red.csv) + white | What chemistry separates high- from low-rated wines, and what is correlation only? |
| **Homeowner** | [`household_power_3weeks.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/household_power_3weeks.csv) | When and where is the energy used, and what single change saves the most? |

## Deliverables
1. **EDA notebook:** distributions of every variable, missing-value map, correlation heatmap, at least two bivariate plots, and at least one plot that is **stratified by a third variable** (look out for Simpson's paradox).
2. **One-page data story** (a PDF exported from a Markdown cell or a doc) written **by you**: title as a claim → context → **3 figures maximum** → insight → recommended next step → limitations. At least one figure must show **uncertainty**.
3. **One "bad chart, good chart" pair:** deliberately make a misleading version of one of your figures, then fix it, and explain the difference in two sentences.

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
