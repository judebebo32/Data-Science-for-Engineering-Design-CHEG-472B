# Week 5 · Data Preprocessing and Engineering Judgment

**Topics:** missing values; duplicates; erroneous measurements; inconsistent units; outliers; normalisation; standardisation; categorical variables; measurement uncertainty; feature engineering; an introduction to data leakage.

## 💻 Notebook: Messy Engineering Data Challenge
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/blob/main/notebooks/04_Messy_Engineering_Data_Challenge.ipynb)

A concrete supplier's "two years of lab records" (`w5_messy_concrete_lab_records.csv`), **deliberately corrupted from the real UCI concrete dataset**. It contains at least **eight kinds** of problems: missing values, strength stored as text with units, "N/A" strings, negative ages, a unit error (kg vs. g), mixed date formats, inconsistent lab labels, duplicated rows and messy column names. Students:
1. **Diagnose** each problem in a table: what, where, how many rows, how detected.
2. **Treat** it with one reproducible `clean(df)` function, proven with `assert` statements.
3. **Compare** with the instructor's clean original, to see how much each decision moved the results.

## 🧪 In-class challenge format (50 min)
- 0–5 min: teams of 3. Every team gets the same file.
- 5–30 min: hunt for problems. A team scores 1 point per correctly diagnosed problem type, and 1 bonus point for a problem no other team found.
- 30–45 min: write `clean()` and show that the asserts pass.
- 45–50 min: each team defends **one** judgement call. Did you delete or impute the missing cement values? Is a 40,000 kg/m³ cement value an error or real?

## 🗣️ Debate 3
> *Should AI automatically clean engineering data? Could an "outlier" actually be an important physical phenomenon?*

Examples to seed the debate: the ozone hole was first dismissed as instrument error; the "outliers" in a pump's vibration log are often the failure you are trying to predict.

## 📝 Assignment
[**HW 3 — Data Cleaning and Feature Engineering**](../homework/hw-03-data-cleaning.md)

## 🎥 Videos
| Video | Channel | Length |
|---|---|---|
| [Pandas Tutorial (Part 9): Cleaning Data — Casting Datatypes and Handling Missing Values](https://www.youtube.com/watch?v=KdmPHEnPJPs) | Corey Schafer | 31:54 |
| [Boxplots are Awesome](https://www.youtube.com/watch?v=fHLhBnmwUM0) | StatQuest | 2:33 |

## 📚 Additional reading (free)
- Kaggle Learn: [Data Cleaning](https://www.kaggle.com/learn/data-cleaning) (5 short lessons)
- scikit-learn User Guide: [Preprocessing data](https://scikit-learn.org/stable/modules/preprocessing.html) and [Imputation](https://scikit-learn.org/stable/modules/impute.html)
- Wickham, H. (2014), *Tidy Data*, Journal of Statistical Software, [open access](https://www.jstatsoft.org/article/view/v059i10)
- *Python Data Science Handbook*: [Handling missing data](https://jakevdp.github.io/PythonDataScienceHandbook/03.04-missing-values.html)
