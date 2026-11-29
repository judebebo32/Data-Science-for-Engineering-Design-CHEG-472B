# Week 12 · Group Engineering Design Project Studio

**Topics:** advanced preprocessing; feature selection; model comparison; validation; sensitivity analysis; optimisation; engineering interpretation; uncertainty; visualisation; design recommendations.

## 🧪 In-class: AI red-team exercise (60 min)
Each team is paired with a "red team".
1. **Brief (5 min):** the blue team presents its problem, data, model and current design recommendation.
2. **Red team + AI attack (25 min):** the red team gets read access to the repo and uses an AI tool to look for weaknesses, prompting for questionable assumptions, data leakage, untested operating ranges, unit errors, unfair or unsafe failure modes, and overclaimed accuracy. The red team then **checks** each AI claim before reporting it.
3. **Report (10 min):** the red team presents its top 5 findings, each rated **Critical / Major / Minor**, with evidence.
4. **Response plan (10 min):** the blue team opens a GitHub **Issue** for each accepted finding and replies to each rejected one with a justification.
5. Swap roles.

## Studio checklist for this week
- [ ] Model comparison with cross-validation (at least one baseline plus two models)
- [ ] **Sensitivity analysis**: how does the prediction or design change when each key input varies by ±10 %?
- [ ] Uncertainty on the final recommendation (CV spread, prediction intervals or Monte Carlo)
- [ ] An optimisation or decision step: which design or operating point do you recommend, and under which constraints?
- [ ] An app or dashboard skeleton (Streamlit, or Hugging Face Spaces)

## 📝 Due
- **Group project progress review / draft repository.** The repo should be runnable with a README draft. Each member must have at least 3 meaningful commits.
- [**HW 10 — Model Card and Datasheet**](../homework/hw-10-model-card-datasheet.md) (due before Week 13; it feeds the Deon checklist)

## 🎥 Videos
| Video | Channel | Length |
|---|---|---|
| [Build and Deploy a Machine Learning App in 2 Minutes](https://www.youtube.com/watch?v=3bSVKNKb_PY) | Hugging Face | 2:12 |

## 📚 Additional reading (free)
- scikit-learn: [Permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html) and [Partial dependence](https://scikit-learn.org/stable/modules/partial_dependence.html)
- [SHAP documentation](https://shap.readthedocs.io/) (explaining individual predictions)
- NIST *e-Handbook*: [Chapter 4: Process modeling](https://www.itl.nist.gov/div898/handbook/pmd/pmd.htm)
