# Week 11 · Group Project Launch and Reproducible Engineering Data Science

**Topics:** Git and GitHub; repositories; README; commits; version control; collaborative coding; documenting datasets; reproducible notebooks; sharing models; an introduction to Hugging Face and other repositories.

## 🚀 Group project launch
Teams of 3–4 **choose their own engineering design project**, based on their interests, majors or other courses. Read the [**Final Group Project brief**](../projects/final-group-project.md), which includes a list of real open-source GitHub projects to get inspired by.

## 🧪 In-class: Git and GitHub lab (60 min)
1. One team member creates a **public** repo from GitHub's web interface, with a README, a `.gitignore` (Python) and an MIT licence. Then add teammates as collaborators.
2. Each member clones it in Colab or VS Code, creates a **branch**, adds their own section to the README, commits with a meaningful message, pushes, and opens a **pull request**. A teammate **reviews and merges** it.
3. Create the standard structure:
```
project/
├── README.md          # problem, data, how to run, results, limitations
├── data/              # small raw data or a download script; NEVER secrets
├── notebooks/         # 01_eda.ipynb, 02_model.ipynb …
├── src/               # reusable .py functions
├── app/               # Streamlit app (optional)
├── requirements.txt
├── ETHICS.md          # Week 13 Deon checklist
└── LICENSE
```
4. Add an **"Open in Colab" badge** to the README. In a Colab notebook, opening a GitHub notebook uses **File → Open notebook → GitHub**.
5. **Hugging Face tour (15 min):** browse [datasets](https://huggingface.co/datasets), [models](https://huggingface.co/models) and [Spaces](https://huggingface.co/spaces). Create an account and a Space from the Streamlit template.

> **Never commit API keys, passwords or confidential data.** If you do by mistake, rotate the key immediately; deleting the commit is not enough.

## 🗣️ Debate 9
> *Should engineering data, models and code be open-source? When should they remain proprietary?*

## 📝 Due
- **Group project proposal**: problem + data + roles + preliminary EDA + proposed ML/design approach ([template](../projects/final-group-project.md#milestone-1-proposal-week-11))
- [**HW 8 — Reproducible Repository**](../homework/hw-08-reproducible-repository.md)

## 🎥 Videos
| Video | Channel | Length |
|---|---|---|
| [Git and GitHub for Beginners — Crash Course](https://www.youtube.com/watch?v=RGOj5yH7evk) | freeCodeCamp.org | 1:08:30 |
| [Build and Deploy a Machine Learning App in 2 Minutes](https://www.youtube.com/watch?v=3bSVKNKb_PY) | Hugging Face | 2:12 |
| [Deploy Any Machine Learning App on Hugging Face Spaces](https://www.youtube.com/watch?v=fXUT87PzKKs) | iNeuronix AI | 5:58 |

## 📚 Additional reading (free)
- [*Pro Git*](https://git-scm.com/book/en/v2), chapters 1–3
- [GitHub Skills: Introduction to GitHub](https://skills.github.com/) (an interactive course)
- Hugging Face docs: [Spaces overview](https://huggingface.co/docs/hub/spaces)
- [Streamlit documentation: Get started](https://docs.streamlit.io/get-started)
