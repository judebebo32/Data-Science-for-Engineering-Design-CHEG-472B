# Individual Projects (2)

**Weight:** 20 % (two projects) · **Rubric:** 0 / 5 / 10 · Each student works on a problem aligned with their own interests: chemical, civil, mechanical, electrical, environmental, biomedical, materials or another area.

| | Individual Project 1 · Engineering Data Analysis | Individual Project 2 · Predictive Model for an Engineering Decision |
|---|---|---|
| Builds on | Weeks 2–6 (Python, pandas, statistics, cleaning, EDA) | Weeks 6–9 (EDA, regression and/or classification) |
| Proposal | Week 6 (one proposal covers both projects) | Week 6 |
| Work time | Weeks 5–7 | Weeks 7–9 (Project Studio in Week 9) |
| Deliverable | Notebook + 4-page report + AI log | Notebook/code + engineering report + AI log + 5-min presentation |

*The instructor may adjust the split. Some students will run one dataset through both projects: Project 1 analyses it, and Project 2 models it.*

## Proposal (due Week 6)
One page, written by you:
1. **Title and engineering question** (one sentence: who needs what decision, and why).
2. **Dataset(s):** the source and URL, licence, size, the columns that matter (with units), and the known quality issues.
3. **Objectives:** what you will analyse (Project 1) and predict or classify (Project 2), and how you will measure success. Name a baseline.
4. **Planned methods** and the main risks (not enough data, leakage, imbalance).
5. **Ethics or safety note:** any people, privacy or safety aspects.

## Where to find data
- Course datasets: [Datasets page](../datasets.md)
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/) · [Kaggle Datasets](https://www.kaggle.com/datasets) · [Hugging Face Datasets](https://huggingface.co/datasets)
- [Our World in Data](https://ourworldindata.org/) (energy, emissions) · [NOAA data](https://www.ncei.noaa.gov/) · [OpenAQ](https://openaq.org/) (air quality)
- [Materials Project](https://next-gen.materialsproject.org/) · [NREL data catalog](https://data.nrel.gov/) · [NASA prognostics data repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)
- [awesome-chemistry-datasets](https://github.com/kjappelbaum/awesome-chemistry-datasets) · your own lab, internship or research data (check permission)

## Report template (Project 2; Project 1 uses sections 1–5 and 8–9)
1. Executive summary (≤150 words)
2. Engineering problem and stakeholders
3. Data: source, data dictionary, quality issues, cleaning decisions
4. EDA: key figures and insights
5. Methods: features, split, models, validation
6. Results: metrics vs. the baseline with uncertainty; parity plot or confusion matrix
7. Error analysis and engineering interpretation
8. Limitations, ethics and safety
9. Recommendation and next steps
10. References · AI Engineering Log

## Peer + AI review (Week 9)
See [Week 9](../weeks/week-09.md). Include a table of the AI's critique points and your verdict on each (*valid and important / valid but minor / not applicable*), with reasons.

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
