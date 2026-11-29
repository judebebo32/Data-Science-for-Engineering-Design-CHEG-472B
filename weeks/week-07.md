# Week 7 · Predictive Modeling (Regression)

**Topics:** the ML workflow; features and targets; supervised vs. unsupervised learning; regression vs. classification; training/test data; baseline models; linear, multiple and polynomial regression; residuals; MAE, RMSE and R²; decision trees; random forests; cross-validation; hyperparameters; over- and underfitting; bias/variance; comparing models; feature importance; generalisation.

## 🃏 Tutorial flashcards
- [🃏 Predictive Modeling (17 cards, 10 quiz questions) — flashcards + quiz](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/flashcards.html?d=w07-predictive-modeling)
- [🖨️ Printable flashcards (PDF)](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/pdf/w07-predictive-modeling.pdf) · [🎮 Kahoot import file (.xlsx)](https://github.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/raw/main/activities/kahoot/kahoot-w07-predictive-modeling.xlsx)

## 🧩 In-class activities
1. [📉 **Overfitting Explorer**](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/overfitting.html) (15 min). Drag the polynomial degree from 0 to 15 and watch training error fall while test error turns back up. Discuss the prompts on the page.
2. [🧩 Diagnose the Model: underfit, good fit, overfit or leakage?](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/sort.html?a=w07-fit-diagnosis) (10 min)
3. **Prediction Challenge (45 min, teams).** Each team gets one target to predict:

| Target | Dataset | Baseline to beat |
|---|---|---|
| Concrete 28-day strength (MPa) | `concrete_strength.csv` | predict the mean |
| Wine quality score | `wine_quality_red.csv` | predict the mean |
| Next-hour household power (kW) | `household_power_3weeks.csv` | "same as the last hour" |
| Daily PM2.5 from weather | `beijing_pm25.csv` | the monthly average |
| Grid carbon intensity from the generation mix | `energy_mix_8_countries.csv` | predict the mean |

Rules: 5-fold CV on the training set only, then **one** final look at the test set. Report MAE, RMSE and R² against the baseline, a parity plot, and the top 3 features with an **engineering** explanation. Winner: the best test RMSE relative to the baseline, but only if the features make physical sense.

**Starter code:**
```python
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.ensemble import RandomForestRegressor
from sklearn.linear_model import LinearRegression
df = pd.read_csv("https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/concrete_strength.csv")
X, y = df.drop(columns="strength"), df["strength"]
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2, random_state=42)
for model in [LinearRegression(), RandomForestRegressor(random_state=42)]:
    cv = cross_val_score(model, X_tr, y_tr, cv=5, scoring="neg_root_mean_squared_error")
    print(type(model).__name__, "CV RMSE = %.2f ± %.2f MPa" % (-cv.mean(), cv.std()))
```

## 🗣️ Debate 5
> *Would you trust a highly accurate ML model more than an established engineering correlation?* (For example: a random forest for pressure drop vs. Darcy–Weisbach with the Colebrook equation.)

## 📝 Assignment
[**HW 4 — Your First Engineering ML Model**](../homework/hw-04-first-ml-model.md)

## 🎥 Videos
| Video | Channel | Length |
|---|---|---|
| [Linear Regression, Clearly Explained](https://www.youtube.com/watch?v=7ArmBVF2dCs) | StatQuest | 27:27 |
| [Machine Learning Fundamentals: Bias and Variance](https://www.youtube.com/watch?v=EuBBz3bI-aA) | StatQuest | 6:36 |
| [Machine Learning Fundamentals: Cross Validation](https://www.youtube.com/watch?v=fSytzGwwBVw) | StatQuest | 6:05 |
| [Decision and Classification Trees, Clearly Explained](https://www.youtube.com/watch?v=_L39rN6gz7Y) | StatQuest | 18:08 |
| [Random Forests Part 1 — Building, Using and Evaluating](https://www.youtube.com/watch?v=J4Wdy0Wc_xQ) | StatQuest | 9:54 |

## 📚 Additional reading (free)
- James, Witten, Hastie, Tibshirani and Taylor, [*An Introduction to Statistical Learning with Applications in Python*](https://www.statlearning.com/): Ch. 2 (statistical learning), Ch. 3 (linear regression), Ch. 5 (resampling), Ch. 8 (tree-based methods)
- scikit-learn User Guide: [Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html) · [Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html) · [Common pitfalls (data leakage)](https://scikit-learn.org/stable/common_pitfalls.html)
- Google ML Crash Course: [Linear regression and generalisation](https://developers.google.com/machine-learning/crash-course)
- Microsoft [ML For Beginners](https://github.com/microsoft/ML-For-Beginners): the regression lessons
