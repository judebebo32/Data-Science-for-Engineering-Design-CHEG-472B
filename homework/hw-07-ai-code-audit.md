# HW 7 — AI Code Audit

**Released:** Week 10 · **Due:** before Week 11

## Goal
Practise the core professional skill of this course: **using AI-generated code responsibly**. Generate, audit, verify, correct and reflect.

## Choose ONE engineering task
| # | Task to give the AI | How you can verify it |
|---|---|---|
| A | "Write a Python function for the Darcy friction factor using the **Colebrook** equation (solved iteratively), and plot a Moody chart." | Compare with Swamee–Jain and published Moody-chart values; check laminar flow (64/Re) |
| B | "Write code that computes the **LMTD and the F-correction** for a 1-shell/2-tube-pass heat exchanger." | Textbook example; the edge case ΔT₁ = ΔT₂; physically impossible temperature inputs |
| C | "Load `household_power_3weeks.csv` and compute **daily energy (kWh)** and the peak 15-minute demand." | Manual calculation for one day; how it handled `?` and the outage |
| D | "Fit a model predicting concrete strength and report test performance." | Check for leakage (scaling before splitting), the random seeds, and whether a baseline is included |
| E | "Compute a **95 % confidence interval and a Monte Carlo uncertainty** for the Reynolds number." | Compare with the Week 4 notebook; check ddof, the t vs. z value and the units |

## Required parts
1. **Prompt and raw output:** paste your exact prompt(s) and the AI's unedited code.
2. **Audit checklist:** go through each item and record ✓ / ✗ with evidence:
   - Runs without error? · Correct equations and constants (cite a source)? · Units consistent? · Edge cases (zero, negative, laminar, missing data)? · Inputs validated? · Hidden assumptions? · Readability and comments? · Efficiency (vectorised)? · Reproducibility (seeds, paths)? · Any functions or arguments that don't exist (hallucinations)? · Licensing concerns?
3. **Independent verification:** at least **3 test cases** (a hand calculation, a published value, an edge case) written as `assert` statements.
4. **Corrected solution:** your fixed version, with comments marking each change.
5. **Comparison table:** AI vs. your corrected version on accuracy, assumptions, readability and time spent.
6. **Reflection (≈300 words, written by you, no AI):** what did the AI do well? What would have gone wrong if you had trusted it blindly? Where should the boundary be?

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
