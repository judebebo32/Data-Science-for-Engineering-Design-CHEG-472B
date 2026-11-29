# Week 13 · Ethics Toolkit and Readings

## 1. The Deon checklist (primary framework)
[Deon](https://deon.drivendata.org/) is a command-line tool by DrivenData that adds an ethics checklist to a data-science project. Its 21 items are grouped in five sections that follow the project lifecycle:

| Section | Items |
|---|---|
| **A. Data collection** | A.1 Informed consent · A.2 Collection bias · A.3 Limit PII exposure · A.4 Downstream bias mitigation |
| **B. Data storage** | B.1 Data security · B.2 Right to be forgotten · B.3 Data retention plan |
| **C. Analysis** | C.1 Missing perspectives · C.2 Dataset bias · C.3 Honest representation · C.4 Privacy in analysis · C.5 Auditability |
| **D. Modeling** | D.1 Proxy discrimination · D.2 Fairness across groups · D.3 Metric selection · D.4 Explainability · D.5 Communicate limitations |
| **E. Deployment** | E.1 Monitoring and evaluation · E.2 Redress · E.3 Roll back · E.4 Unintended use |

**Use it in your project:**
```bash
pip install deon
deon -o ETHICS.md          # Markdown checklist for your repo
deon -f jupyter -o ethics.ipynb   # or as a notebook
```
Or use the [**interactive version**](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/deon.html), which saves your notes and exports `ETHICS.md`.
Deon's site also has [real-world examples](https://deon.drivendata.org/examples/) of what goes wrong for each item. Read three of them before class.

**How to use it well:** a checklist is a **conversation starter, not a box-ticking exercise**. For each item, link the evidence (a GitHub issue, a PR or a notebook section) or the action you will take. Revisit it at every milestone.

## 2. Engineering codes of ethics
- **NSPE Code of Ethics for Engineers**: [full text](https://www.nspe.org/career-growth/nspe-code-ethics-engineers). Canon 1: engineers shall hold paramount the safety, health and welfare of the public.
- **AIChE Code of Ethics**: [aiche.org](https://www.aiche.org/about/governance/policies/code-ethics) (for chemical engineers)
- **ACM Code of Ethics and Professional Conduct**: [acm.org/code-of-ethics](https://www.acm.org/code-of-ethics) (for computing professionals; relevant to software and ML work)

## 3. AI-governance frameworks
- **NIST AI Risk Management Framework (AI RMF 1.0)**: [nist.gov](https://www.nist.gov/itl/ai-risk-management-framework). Four functions: **Govern, Map, Measure, Manage**.
- **EU Artificial Intelligence Act**: [overview and full text](https://artificialintelligenceact.eu/). Risk-based categories: unacceptable, high, limited and minimal risk.
- **Model cards** ([Mitchell et al. 2019](https://arxiv.org/abs/1810.03993)) and **datasheets for datasets** ([Gebru et al. 2021](https://arxiv.org/abs/1803.09010)) are documentation standards you should use in your final project.

## 4. Engineering failure scenarios
Teams receive one card and trace the failure through **data → model → validation → engineering decision**. For each step: what went wrong, who could have caught it, which Deon item and NSPE canon apply, and what would have prevented it.

| # | Hypothetical AI-supported design | What happened |
|---|---|---|
| 1 | **Reactor runaway predictor.** A neural network trained on 3 years of plant data predicts runaway risk and relaxes a temperature interlock when risk is "low". | A new catalyst supplier changed the kinetics. The model, never retrained, said "low risk" during an exotherm. |
| 2 | **Bridge-inspection drone CNN.** It flags cracks from drone photos, so manual inspections were cut by 70 %. | Trained on summer photos only. In winter, frost and low sun angles hid cracks, and a bearing failure was missed. |
| 3 | **Water-main break predictor** used to prioritise pipe replacement. | Training data came from customer complaints, which are under-reported in low-income areas, so those neighbourhoods were deprioritised and saw more breaks. |
| 4 | **AI-designed lightweight bracket** (generative design + an ML stress surrogate) for a drone. | The surrogate was accurate inside its training range, but the bracket's real load case was outside it. Fatigue failure occurred after 40 flights. |
| 5 | **Smart-building HVAC optimiser** that minimises energy. | It hit its energy target by reducing ventilation; CO₂ levels in classrooms exceeded guidelines, and nobody was monitoring air quality. |
| 6 | **LLM-written pump-sizing script** used by a junior engineer. | The script used the wrong friction-factor branch for viscous fluids. The pump was undersized by 3×, and the code was never independently verified. |

## 5. Readings
### Required (pick any two)
- Deon: [checklist and examples](https://deon.drivendata.org/)
- [NSPE Code of Ethics](https://www.nspe.org/career-growth/nspe-code-ethics-engineers)
- NIST [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework): read the overview and the four core functions
- Mitchell et al., [*Model Cards for Model Reporting*](https://arxiv.org/abs/1810.03993)

### Further reading (free)
- Rachel Thomas, fast.ai: [*Practical Data Ethics*](https://ethics.fast.ai/) (a free online course)
- Gebru et al., [*Datasheets for Datasets*](https://arxiv.org/abs/1803.09010)
- Report of the Presidential Commission on the Space Shuttle *Challenger* Accident (Rogers Commission), [NASA History Office](https://history.nasa.gov/rogersrep/genindex.htm), especially Chapter V and Feynman's Appendix F
- [Fairlearn user guide: fairness in machine learning](https://fairlearn.org/main/user_guide/fairness_in_machine_learning.html)
- [CodeCarbon](https://codecarbon.io/) (measuring the environmental cost of computation)
- Microsoft [Data Science for Beginners: Data ethics lesson](https://github.com/microsoft/Data-Science-For-Beginners)

### Books (library or purchase; not posted here)
- Cathy O'Neil, *Weapons of Math Destruction* (2016)
- Kearns and Roth, *The Ethical Algorithm* (2019)

## 6. Videos
| Video | Channel | Length |
|---|---|---|
| [Space Shuttle Challenger Disaster: Ethics Case Study No. 1](https://www.youtube.com/watch?v=QbtY_Wl-hYI) | ASCE | 20:29 |
| [Weapons of Math Destruction (Talks at Google)](https://www.youtube.com/watch?v=TQHs8SA1qpk) | Cathy O'Neil | 58:22 |
| [Mastering AI Risk: NIST's Risk Management Framework Explained](https://www.youtube.com/watch?v=0oeD2Wf25wY) | IBM Technology | 8:49 |
| [Introduction to Data Ethics](https://www.youtube.com/watch?v=l-k_1RQmmVY) | Odyssey Learning Project | 3:24 |
