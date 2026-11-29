# Final Group Project — Engineering Design with Data Science

**Weight:** 15 % team project + part of the 5 % GitHub repository · **Teams:** 3–4 students\
**Timeline:** launch Week 11 → studio and red-team Week 12 → ethics Week 13 → **Design Expo Week 14**

## Choosing your project
**You choose the project**, based on your interests, your major or a problem from another course, an internship or a research lab. It must:
1. answer a real **engineering design or operating decision** (not only "predict X");
2. use real data (public, collected by you, or from a lab, with permission);
3. include ML **and** an engineering analysis (physics check, sensitivity, optimisation or cost);
4. deliver a usable tool: a Streamlit or Hugging Face Spaces app, a dashboard, or a well-documented notebook for a stakeholder.

### Need inspiration? Real open-source projects by area
All links verified; browse the README and notebooks of each. **Do not copy**: use them to see what a complete project looks like, then design your own question, and cite anything you reuse.

| Area | Repository | What to learn from it |
|---|---|---|
| Predictive maintenance | [umbertogriffo/Predictive-Maintenance-using-LSTM](https://github.com/umbertogriffo/Predictive-Maintenance-using-LSTM) | Remaining useful life on NASA turbofan data |
| Predictive maintenance | [Azure/AI-PredictiveMaintenance](https://github.com/Azure/AI-PredictiveMaintenance) | End-to-end architecture for failure prediction |
| Batteries | [rdbraatz/data-driven-prediction-of-battery-cycle-life-before-capacity-degradation](https://github.com/rdbraatz/data-driven-prediction-of-battery-cycle-life-before-capacity-degradation) | Feature engineering from cycling data (Severson et al., *Nature Energy* 2019) |
| Process control and fault detection | [camaramm/tennessee-eastman-profBraatz](https://github.com/camaramm/tennessee-eastman-profBraatz) | The classic chemical-process fault-detection benchmark |
| Physics-informed / equation discovery | [dynamicslab/pysindy](https://github.com/dynamicslab/pysindy) | Learning governing equations from data |
| Materials | [hackingmaterials/matminer](https://github.com/hackingmaterials/matminer) · [materialsproject/pymatgen](https://github.com/materialsproject/pymatgen) | Featurising materials and predicting properties |
| Chemistry / molecules | [chemprop/chemprop](https://github.com/chemprop/chemprop) · [deepchem/deepchem](https://github.com/deepchem/deepchem) | Property prediction for molecules |
| Solar energy | [pvlib/pvlib-python](https://github.com/pvlib/pvlib-python) · [openclimatefix/Open-Source-Quartz-Solar-Forecast](https://github.com/openclimatefix/Open-Source-Quartz-Solar-Forecast) | PV physics models and ML solar forecasting |
| Power systems | [PyPSA/PyPSA](https://github.com/PyPSA/PyPSA) | Energy-system optimisation |
| Buildings and HVAC | [intelligent-environments-lab/CityLearn](https://github.com/intelligent-environments-lab/CityLearn) · [NREL/BuildingsBench](https://github.com/NREL/BuildingsBench) | Building energy control and load forecasting |
| Energy data | [owid/energy-data](https://github.com/owid/energy-data) | A clean, documented open dataset |
| Air quality | [openaq/openaq-python](https://github.com/openaq/openaq-python) | Pulling live sensor data via an API |
| Weather and climate | [google-research/weatherbench2](https://github.com/google-research/weatherbench2) | Benchmarking forecast models properly |
| Transportation / civil | [gboeing/osmnx](https://github.com/gboeing/osmnx) | Street-network analysis for routing and planning |
| Autonomous vehicles | [autorope/donkeycar](https://github.com/autorope/donkeycar) · [f1tenth/f1tenth_gym](https://github.com/f1tenth/f1tenth_gym) · [duckietown/gym-duckietown](https://github.com/duckietown/gym-duckietown) | Self-driving small cars: a natural follow-on from Test 1 |
| Robotics + ML | [huggingface/lerobot](https://github.com/huggingface/lerobot) | Learning robot policies from data |
| Streamlit apps | [streamlit/demo-self-driving](https://github.com/streamlit/demo-self-driving) | A polished interactive ML demo |
| Time-series tools | [unit8co/darts](https://github.com/unit8co/darts) · [sktime/sktime](https://github.com/sktime/sktime) | Forecasting libraries with good examples |
| Explainability and fairness | [shap/shap](https://github.com/shap/shap) · [fairlearn/fairlearn](https://github.com/fairlearn/fairlearn) | Explaining models and auditing fairness |
| Causal inference | [py-why/dowhy](https://github.com/py-why/dowhy) | Moving from correlation toward causation |
| Sustainability of ML | [mlco2/codecarbon](https://github.com/mlco2/codecarbon) | Measuring the carbon footprint of your training runs |
| Learning resources | [ageron/handson-ml3](https://github.com/ageron/handson-ml3) · [rasbt/machine-learning-book](https://github.com/rasbt/machine-learning-book) · [microsoft/ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners) | End-to-end notebooks to borrow techniques from |

**Example project questions:** *Which operating schedule minimises a dorm's peak electricity demand?* · *Can a low-cost sensor network predict when a stream violates the turbidity standard?* · *What mix design hits 35 MPa at minimum CO₂?* · *When should a campus pump be serviced?* · *Can a Donkey Car learn a lap faster than the hand-tuned Test 1 controller?*

## Milestone 1: Proposal (Week 11)
Two pages plus a repo link:
1. Team name, members and **roles** (data lead, modelling lead, app/visualisation lead, verification and ethics lead; everyone codes).
2. The engineering design question, stakeholders and the decision supported.
3. Data: sources, size, licence, access plan, and a data dictionary draft.
4. **Preliminary EDA:** 2–3 figures and the main data-quality issues.
5. Proposed approach: baseline, ML models, the engineering analysis (physics check, sensitivity or optimisation), and success metrics.
6. Timeline to Week 14, and the main risks with mitigations.

## Milestone 2: Progress review and AI red-team (Week 12)
A runnable draft repository; model comparison with CV; GitHub Issues opened for every red-team finding; at least 3 meaningful commits per member.

## Milestone 3: Final Design Expo (Week 14)
### Deliverables
1. **GitHub repository** (public unless the data are confidential): README, Colab badge, `requirements.txt`, data dictionary, notebooks, `src/`, `ETHICS.md` (Deon), licence, release `v1.0`.
2. **Notebook/code** that runs from scratch.
3. **App or dashboard** (Streamlit on Hugging Face Spaces or Streamlit Community Cloud), or a stakeholder-ready notebook.
4. **Report** (8–12 pages, written by the team without generative AI): problem → data → methods → results with uncertainty → sensitivity and optimisation → **design recommendation** → limitations, ethics and safety → references. Include a **model card**.
5. **Presentation and demo** (10 min + 5 min of questions). Defend your **decisions**, not just your accuracy.
6. **AI Engineering Log** (team) and an **individual contribution statement** (each member, ½ page, cross-referenced with commits).

### Final project rubric (each criterion scored 0 / 5 / 10)
| Criterion | What a 10 looks like |
|---|---|
| Engineering question and design decision | Clear stakeholder and decision; constraints and objectives stated quantitatively |
| Data quality and preparation | Provenance documented; issues found and handled with justification; no leakage |
| Modelling and validation | Baseline + ≥2 models; proper CV; metrics with uncertainty; error analysis |
| Engineering analysis | Physics sanity checks; sensitivity analysis; optimisation or cost trade-off; a recommendation that follows from the evidence |
| Reproducibility and repository | Runs from scratch; clean structure; meaningful commits from everyone; documented |
| Communication | A clear report and presentation for technical **and** non-technical audiences; honest limitations |
| Responsible AI | Deon checklist with evidence; AI use logged and verified; safety and fairness considered |
| Teamwork | Balanced, documented contributions |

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
