# Week 13 · Responsible Data Science, AI Ethics and Engineering Practice

**Topics:** bias; explainability; transparency; privacy; intellectual property; sustainability; safety; reproducibility; professional responsibility; AI disclosure; the limits of automation; responsible deployment.

This week centres on the **[Deon](https://deon.drivendata.org/) data science ethics checklist**, supported by engineering codes and AI-governance frameworks. Full guide: [**Week 13 · Ethics toolkit and readings**](week-13-ethics-toolkit.md).

## Learning outcomes
By the end of the week you can:
- apply all five sections of the Deon checklist (data collection, storage, analysis, modeling, deployment) to your own project
- trace an engineering failure through **data → model → validation → decision** and identify where it should have been caught
- connect a data-science risk to the relevant **NSPE canon**, **NIST AI RMF** function (Govern, Map, Measure, Manage) or **EU AI Act** risk level
- write an honest limitations and AI-disclosure statement for a technical report

## 📖 Before class (about 45 minutes)
1. Skim the [Deon checklist](https://deon.drivendata.org/) (10 min) and note the two items you think your group project is weakest on.
2. Read the [NSPE Code of Ethics](https://www.nspe.org/career-growth/nspe-code-ethics-engineers), Section I (Fundamental Canons) (10 min).
3. Read your team's **HW 10 model card**: the "Operating envelope" and "Failure analysis" sections are your starting evidence for today (10 min).
4. Watch one of the case-study videos below (15–20 min).

## Class plan (150 min)
| Time | Activity |
|---|---|
| 0–15 | Flashcard warm-up or Kahoot on Responsible Data Science |
| 15–30 | Sorting activity: map 12 failures to Deon sections |
| 30–60 | Interactive Deon checklist on your own group project |
| 60–100 | Engineering Failure Scenario (team analysis + 2-minute report-back) |
| 100–140 | Capstone debate |
| 140–150 | Exit ticket: one change your team will make before the Expo |

## 🃏 Tutorial flashcards
- [🃏 Responsible Data Science and Deon (17 cards, 10 quiz questions) — flashcards + quiz](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/flashcards.html?d=w13-ethics-deon)
- [🖨️ Printable flashcards (PDF)](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/pdf/w13-ethics-deon.pdf) · [🎮 Kahoot import file (.xlsx)](https://github.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/raw/main/activities/kahoot/kahoot-w13-ethics-deon.xlsx)

## 🧩 In-class activities
1. [🧩 Where Does It Belong? Map 12 failures to Deon sections](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/sort.html?a=w13-deon-sections-sort) (15 min)
2. [✅ **Interactive Deon Checklist**](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/deon.html) (30 min). Teams work through all 21 items for **their own group project** and download `ETHICS.md` to commit to their repo.
3. **Engineering Failure Scenario (40 min).** Each team gets one hypothetical AI-supported design that failed (scenario cards are in the [ethics toolkit](week-13-ethics-toolkit.md)). Trace the failure through **data → model → validation → engineering decision**: at which step should it have been caught, by whom, and with which Deon item or NSPE canon?

## 🗣️ Capstone debate
> *Should professional engineers approve designs substantially developed using AI? What level of verification should be required?*

**Format (40 min):** two teams argue *for* and *against* (8 min each), then 5 min of rebuttals each, then an open floor. Everyone else acts as a licensing board and votes, with a one-line reason, on a minimum verification standard (for example, an independent hand calculation, a physics-based cross-check, a validation test outside the training data, or a signed review by a second engineer).

## 📝 Assignment
[**HW 9 — Responsible AI and Engineering Ethics Reflection**](../homework/hw-09-ethics-reflection.md). Written entirely by you, with no generative AI.

## 🎥 Videos
| Video | Channel | Length |
|---|---|---|
| [Space Shuttle Challenger Disaster: Ethics Case Study No. 1](https://www.youtube.com/watch?v=QbtY_Wl-hYI) | ASCE | 20:29 |
| [Weapons of Math Destruction (Talks at Google)](https://www.youtube.com/watch?v=TQHs8SA1qpk) | Cathy O'Neil | 58:22 |
| [Mastering AI Risk: NIST's Risk Management Framework Explained](https://www.youtube.com/watch?v=0oeD2Wf25wY) | IBM Technology | 8:49 |
| [Introduction to Data Ethics](https://www.youtube.com/watch?v=l-k_1RQmmVY) | Odyssey Learning Project | 3:24 |

## 📚 Additional reading
The full annotated reading list (Deon, NSPE, NIST AI RMF, the EU AI Act, model cards, datasheets, engineering case studies and books) is in the [**Week 13 · Ethics toolkit and readings**](week-13-ethics-toolkit.md).
