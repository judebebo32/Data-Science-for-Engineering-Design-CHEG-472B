# HW 8 — Reproducible Repository

**Released:** Week 11 · **Due:** before Week 12

> *The syllabus schedule skips the number HW 8. This assignment fills that slot. It supports the **GitHub Repository** grade (5 %) and the group project.*

## Goal
Publish your **individual project** as a public, reproducible GitHub repository that a stranger could run in Colab in 5 minutes.

## Requirements checklist
- [ ] A public repo with a clear name, description and topics
- [ ] `README.md`: problem, data source and licence, **how to run** (an "Open in Colab" badge), key results (one figure), limitations, an AI-use statement
- [ ] `data/`: a small dataset or a **download script** (no files > 50 MB; no confidential data; **no API keys**)
- [ ] `notebooks/` that run top to bottom after **Restart and run all**, with fixed random seeds
- [ ] `requirements.txt` with package versions (`pip freeze | grep -E "pandas|numpy|scikit|matplotlib|seaborn"`)
- [ ] A data dictionary (a table in the README or `data/README.md`): column, description, units, type, % missing
- [ ] At least **8 meaningful commits** over at least 3 days (no single "upload files" commit)
- [ ] A licence (MIT or CC BY 4.0) and a tagged **release** `v1.0`
- [ ] **Optional (bonus):** a Streamlit app deployed on Hugging Face Spaces or Streamlit Community Cloud, linked from the README

## Peer test
Swap repo links with a classmate. They must be able to run your notebook **without asking you anything**. Record their feedback (what failed, what was unclear) and fix it before submission.

## Submit
The repo URL and release tag on Moodle, plus the peer's feedback and what you changed.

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
