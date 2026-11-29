# HW 6 — Engineering Classification

**Released:** Week 8 · **Due:** before Week 9

## Goal
Build a classifier for an engineering decision, choose metrics that reflect the **cost of errors**, and select a threshold you can defend.

## Choose ONE scenario
| Scenario | Dataset | Classes | Challenge |
|---|---|---|---|
| **Coast-guard oil-spill screening** from satellite radar features | [`oil_spill_satellite.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/oil_spill_satellite.csv) | spill (1) vs. no spill (0) | Severe imbalance (41/937). A missed spill is far costlier than a false alarm |
| **Glass recycling and forensics**: identify the glass type from its oxides | [`glass_identification.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/glass_identification.csv) | 6 types | Multiclass and small *n*: report a k × k confusion matrix and macro-F1 |
| **Premium wine screening** before expensive sensory testing | [`wine_quality_white.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/wine_quality_white.csv) | quality ≥ 7 vs. < 7 | About 20 % positive. Decide the cost of each error |
| **Air-quality alert system** | [`beijing_pm25.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/beijing_pm25.csv) | unhealthy day (daily PM2.5 > 35.4) vs. not | Build daily features from hourly data. A missed alert affects public health |
| **Your own engineering category** | (instructor approval) | e.g., equipment condition, water-quality compliance | |

## Required parts
1. **Framing:** what the positive class is, who acts on the prediction, and the **estimated cost** of an FP and of an FN (justify the numbers).
2. **Stratified** train/test split; CV on the training set only.
3. **Models:** logistic regression (with scaling) and a random forest or decision tree. Handle imbalance where relevant (`class_weight`, resampling).
4. **Metrics:** confusion matrix, accuracy, precision, recall and F1 (macro for multiclass), plus a ROC **and** a precision–recall curve.
5. **Threshold selection:** plot precision, recall and expected cost against the threshold. Choose a threshold and **defend it** using your cost estimates. (Hint: compare with the [Threshold Explorer](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/threshold.html).)
6. **Error analysis:** look at 5 misclassified cases. What do they have in common?
7. **Responsibility paragraph (your own words):** if this classifier makes a costly mistake in deployment, who is responsible, and what safeguards would you add?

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
