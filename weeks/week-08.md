# Week 8 · Classification and Engineering Decision-Making

**Topics:** logistic regression; decision trees and random forests for classification; the confusion matrix; accuracy, precision, recall and F1; class imbalance; false positives and negatives; the consequences of classification errors.

## 🃏 Tutorial flashcards
- [🃏 Classification (16 cards, 10 quiz questions) — flashcards + quiz](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/flashcards.html?d=w08-classification)
- [🖨️ Printable flashcards (PDF)](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/pdf/w08-classification.pdf) · [🎮 Kahoot import file (.xlsx)](https://github.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/raw/main/activities/kahoot/kahoot-w08-classification.xlsx)

## 🧩 In-class activities
1. [🧩 TP, FP, FN or TN? Engineering edition](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/sort.html?a=w08-confusion-matrix-sort) (10 min)
2. [🚨 **Leak-Detector Threshold Explorer**](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/threshold.html) (20 min). Move the threshold, the class balance and the costs. Find the minimum-cost threshold, and notice that it is rarely 0.5.
3. **Classification Challenge (45 min, teams):**

| Engineering category | Dataset | Note |
|---|---|---|
| Oil spill vs. no spill in satellite radar images | `oil_spill_satellite.csv` | Only **4 %** are spills. Accuracy is a trap |
| Glass type from oxide composition (forensics, recycling) | `glass_identification.csv` | 6 classes, small *n* |
| "Premium" wine (quality ≥ 7) from chemistry | `wine_quality_white.csv` | Imbalanced, about 20 % positive |
| "Unhealthy air" day (PM2.5 > 35.4 µg/m³ daily mean) from weather | `beijing_pm25.csv` | Needs feature engineering |

Every team reports a confusion matrix, precision, recall and F1, and the **business or safety cost** of each error type. Then they choose and **defend** a threshold.

## 🗣️ Debate 7
> *Who is responsible when an AI-supported engineering classification is wrong?* The model developer, the engineer who signed off, the company, or the vendor?

## 📝 Assignment
[**HW 6 — Engineering Classification**](../homework/hw-06-classification.md)

## 🎥 Videos
| Video | Channel | Length |
|---|---|---|
| [Logistic Regression](https://www.youtube.com/watch?v=yIYKR4sgzI8) | StatQuest | 8:48 |
| [Machine Learning Fundamentals: The Confusion Matrix](https://www.youtube.com/watch?v=Kdsp6soqA7o) | StatQuest | 7:13 |
| [Machine Learning Fundamentals: Sensitivity and Specificity](https://www.youtube.com/watch?v=vP06aMoz4v8) | StatQuest | 11:47 |
| [ROC and AUC, Clearly Explained](https://www.youtube.com/watch?v=4jRBRDbJemM) | StatQuest | 16:17 |
| [Machine Learning Crash Course: Logistic Regression](https://www.youtube.com/watch?v=72AHKztZN44) | Google for Developers | 3:25 |

## 📚 Additional reading (free)
- *ISLP* [Ch. 4 Classification](https://www.statlearning.com/)
- Google ML Crash Course: [Classification: accuracy, precision, recall, ROC and AUC](https://developers.google.com/machine-learning/crash-course)
- scikit-learn: [Classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics) and [Tuning the decision threshold](https://scikit-learn.org/stable/modules/classification_threshold.html)
- Kubat, Holte and Matwin (1998), *Machine Learning for the Detection of Oil Spills in Satellite Radar Images*, Machine Learning 30, 195–215. This is the source of the oil-spill dataset; read the abstract and the class-imbalance discussion.
