# HW 10 — Model Card and Datasheet for Your Group Project

**Released:** Week 12 · **Due:** before Week 13 · **Weight:** one of 10 HWs (15 % total)

> *The syllabus lists 10 homeworks but its schedule names only nine. HW 10 fills the open Week 12 slot. It feeds directly into the Week 13 ethics work and the Final Design Expo.*

## Goal
Write the two documents that professional ML teams publish alongside a model: a **datasheet** for the data you used and a **model card** for the model you built. Writing them forces you to state, in plain language, what your model is for, what it was tested on and where it should **not** be trusted.

## Choose your subject
| Option | Use when |
|---|---|
| **A. Your group-project model** (recommended) | Your team already has a trained model, even a draft one |
| **B. Your individual Project 2 model** | Your group model is not ready yet |
| **C. A public model** (e.g., a Hugging Face model or a published process-ML paper) | With instructor approval only; you must still run it on at least one test case yourself |

## Part A: datasheet for the dataset (about 1 page)
Answer, in your own words, using the headings of Gebru et al., *Datasheets for Datasets*:
1. **Motivation:** why was this data collected, and by whom?
2. **Composition:** rows, columns, units, time span, sampling rate, % missing per key column, class balance (for classification).
3. **Collection process:** sensors, lab procedure, survey or simulation; known calibration or drift issues.
4. **Preprocessing:** every cleaning step you applied (link the notebook cells), including rows you dropped and why.
5. **Uses:** what the data is appropriate for, and one use it is **not** appropriate for.
6. **Distribution and licence:** where it came from, the licence, and any privacy or confidentiality limits.

## Part B: model card (about 1–2 pages)
Use the headings from Mitchell et al., *Model Cards for Model Reporting*:
| Section | What to include |
|---|---|
| Model details | Model type, inputs (with units), output, version, date, team |
| Intended use | The engineering decision it supports; intended users; **out-of-scope uses** |
| Training data | Link to your datasheet; train/validation/test split and how you split it (random, by time, by batch) |
| Metrics | The metric(s) you chose and **why** they match the engineering cost of errors |
| Results | Test-set performance **with uncertainty** (CV spread or bootstrap interval) against a simple baseline |
| Operating envelope | The input ranges covered by the training data; what happens outside them (show one extrapolation test) |
| Failure analysis | The 5 worst predictions: what do they have in common? |
| Ethical and safety considerations | Who is affected if it is wrong; link to the relevant Deon items |
| Caveats and recommendations | What a user must check before acting on a prediction |

## Requirements
- Commit both documents to your repository as `DATASHEET.md` and `MODEL_CARD.md`, and link them from the README.
- Every number in the model card must be reproducible from a notebook cell in the repo (cite the cell).
- Include at least **one figure**: predicted vs. actual (regression) or a confusion matrix at your chosen threshold (classification), plus the extrapolation test.
- The writing must be your own. AI may help you check formatting only, and that use must be logged.

## Scenarios and datasets if you choose Option B
| Dataset | Model card focus |
|---|---|
| [`concrete_strength.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/concrete_strength.csv) | Safe operating envelope: which mixes are outside the training range? |
| [`oil_spill_satellite.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/oil_spill_satellite.csv) | Imbalanced classes: why accuracy is misleading; cost of a missed spill |
| [`wine_quality_red.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/wine_quality_red.csv) / [`wine_quality_white.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/wine_quality_white.csv) | Does a model trained on red wine transfer to white? (a distribution-shift test) |
| [`beijing_pm25.csv`](https://raw.githubusercontent.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/main/data/beijing_pm25.csv) | Time-based split vs. random split; seasonal failure modes |

## How to submit
Upload the repository URL and the commit hash to Moodle, plus a PDF export of both documents.

## Grading
### Grading (0 / 5 / 10)
| Score | Meaning |
|---|---|
| **10 — Excellent** | Accurate and complete; deep understanding; creative approach; clear, error-free presentation with useful, labelled figures; tools used effectively |
| **5 — Satisfactory** | Mostly complete and partly accurate; basic understanding; standard methods; organised but with minor errors or unclear figures |
| **0 — Needs improvement** | Inaccurate or incomplete; little understanding; poorly organised or confusing; tools not used effectively |

Also assessed: honesty about limitations, a clear operating envelope, and metrics that match the engineering stakes.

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

## Reading
- Mitchell et al. (2019), [*Model Cards for Model Reporting*](https://arxiv.org/abs/1810.03993)
- Gebru et al. (2021), [*Datasheets for Datasets*](https://arxiv.org/abs/1803.09010)
- Hugging Face: [Model cards guide](https://huggingface.co/docs/hub/model-cards)
