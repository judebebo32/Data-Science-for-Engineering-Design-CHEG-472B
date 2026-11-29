# Week 2 · Getting Started with Python in Google Colab

**Topics:** what Python is; how to access it (Google Colab, Anaconda, Jupyter/JupyterLab, VS Code); IDE vs. notebook; creating and running notebooks and scripts; variables; data types; operators; lists; arrays; functions.

## 💻 The notebook (start here)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/01_Getting_Started_with_Python_in_Colab.ipynb) **Week 2 · Getting Started with Python in Google Colab**

Adapted from Dr. Okolie's *Data Science in Chemical Engineering* Colab notes, with new engineering and real-data sections:
- Part 0: Colab in 5 minutes (running cells, runtime, `!pip`, Drive, files)
- Part 1–2: variables, types, operators, lists, loops, functions and NumPy (Exercises 2.1–2.5)
- **Part 3: Python Engineering Lab.** Reynolds number, friction factor, Darcy–Weisbach pressure drop and pump power as reusable functions, plus a pipe-size design table. **Your turn:** a mixing-tank material balance and a glycerol check.
- **Part 4: your first real, messy dataset.** NYC daily air quality, with missing ozone readings, ambiguous dates and US units.
- **Part 5 (stretch):** one reading per minute from a household smart meter, with `?` for missing values and a multi-day outage to find.

> **Before class:** sign in to Google, open the notebook and click **File → Save a copy in Drive**. If you have never used Colab, watch the 3-minute video below.

## 🧪 In-class: Python Engineering Lab (hand calculation vs. Python)
1. In teams, compute Re, f, ΔP and pump power **by hand** (calculator) for the 50 mm pipe at 6 L/s.
2. Run Part 3 of the notebook. Do the answers agree to 3 significant figures? If not, find out who is wrong.
3. Change one input at a time and record what changes most. That is your first **sensitivity analysis**.

## 🗣️ Debate 2
> *Why learn programming when generative AI can write code?*

Before the debate, ask an AI tool to write the `pressure_drop` function. Compare it line by line with the notebook version. Did it pick the right friction-factor correlation? Are the units consistent? Does it handle laminar flow?

## 🃏 Review deck
[🃏 Python, Pandas and Statistics Essentials (Weeks 2–4) — flashcards + quiz](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/flashcards.html?d=w02-04-python-pandas-stats) · [🖨️ Printable flashcards (PDF)](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/pdf/w02-04-python-pandas-stats.pdf) · [🎮 Kahoot import file (.xlsx)](https://github.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/raw/main/activities/kahoot/kahoot-w02-04-python-pandas-stats.xlsx)

## 📝 Assignment
**Bring your Individual Project 1 CSV to class:** Part 6 of the notebook loads the data from your own App Inventor app. Finish that analysis for the project, which is due at the end of this week.

[**HW 1 — Python for Engineering**](../homework/hw-01-python-for-engineering.md) (due before Week 3) · [**Test 1 — Build and Automate**](../assessments/test-1-build-and-automate.md) is announced this week.

## 🎥 Videos
| Video | Channel | Length |
|---|---|---|
| [Get started with Google Colaboratory](https://www.youtube.com/watch?v=inN8seMm7UI) | TensorFlow | 3:10 |
| [Google Colab for Python Beginners — Visually Explained](https://www.youtube.com/watch?v=5sgJsCah9bs) | Visually Explained | 7:46 |
| [Python Tutorial for Beginners 8: Functions](https://www.youtube.com/watch?v=9Os0o3wzS_I) | Corey Schafer | 21:48 |
| [Python for Beginners – Full Course (reference, watch in parts)](https://www.youtube.com/watch?v=eWRfhZUzrAc) | freeCodeCamp.org | 4:40:00 |

## 📚 Additional reading (free)
- [Colab welcome notebook](https://colab.research.google.com/) (open it and run every cell)
- *Python Data Science Handbook*, [Preface and IPython/Jupyter chapter](https://jakevdp.github.io/PythonDataScienceHandbook/)
- [The official Python tutorial](https://docs.python.org/3/tutorial/): sections 3–5 (numbers, strings, lists, control flow, functions)
- [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html)
