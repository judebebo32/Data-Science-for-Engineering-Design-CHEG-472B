# Week 10 · Generative AI and AI-Assisted Engineering Coding

**Topics:** LLM fundamentals; prompting; generating Python; explaining unfamiliar code; debugging; refactoring; documentation; hallucinations; verifying calculations; using AI to explore alternative solutions; appropriate AI disclosure.

## 🃏 Tutorial flashcards
- [🃏 Generative AI and AI-Assisted Coding (16 cards, 10 quiz questions) — flashcards + quiz](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/flashcards.html?d=w10-generative-ai-coding)
- [🖨️ Printable flashcards (PDF)](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/pdf/w10-generative-ai-coding.pdf) · [🎮 Kahoot import file (.xlsx)](https://github.com/judebebo32/Data-Science-for-Engineering-Design-CHEG-472B/raw/main/activities/kahoot/kahoot-w10-generative-ai-coding.xlsx)

## 🧩 In-class activities
1. [🧩 Trust, Verify or Never Delegate? 12 tasks](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/sort.html?a=w10-ai-trust-sort) (10 min, then debate the borderline cards)
2. **Human vs. AI Coding Challenge (50 min).** Half the pairs code **without AI**; half **with AI**. Then swap tasks.
   - *Task A:* Write `lmtd(Th_in, Th_out, Tc_in, Tc_out, flow="counter")` for a heat exchanger, including parallel flow and the ΔT₁ = ΔT₂ edge case. Test it on a textbook example.
   - *Task B:* From `household_power_3weeks.csv`, produce an hourly load profile (mean ± std by hour of day) with the outage handled properly.
   - Score each solution on accuracy (tests passed), time, assumptions stated, readability and engineering reasoning. Tabulate the results for the whole class.
3. **Spot the hallucination (10 min).** The instructor shows three AI answers to engineering questions. Each contains a plausible error: a wrong exponent in a correlation, a nonexistent pandas argument, or a made-up citation. Teams race to find each one.

## 🗣️ Debate 8
> *Is AI a calculator, a coding assistant, a collaborator, or an engineer? Where should the boundary be?*

## 📝 Assignment
[**HW 7 — AI Code Audit**](../homework/hw-07-ai-code-audit.md)

## 🎥 Videos
| Video | Channel | Length |
|---|---|---|
| [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) | 3Blue1Brown | 7:58 |
| [Transformers, the tech behind LLMs (Deep Learning Ch. 5)](https://www.youtube.com/watch?v=wjZofJX0v4M) | 3Blue1Brown | 27:14 |
| [[1hr Talk] Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) | Andrej Karpathy | 59:48 |
| [Prompt Engineering Tutorial — Master ChatGPT and LLM Responses](https://www.youtube.com/watch?v=_ZvnD73m40o) | freeCodeCamp.org | 41:36 |

## 📚 Additional reading (free)
- Vaswani et al. (2017), [*Attention Is All You Need*](https://arxiv.org/abs/1706.03762): read the abstract and Figure 1
- Microsoft [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners): lessons 1–5 (fundamentals, prompting, responsible use)
- DeepLearning.AI short course: [ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/) (free)
- **Optional next step:** Microsoft [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) (18 lessons on building tool-using agents), set up as a [self-directed module](self-directed-ai-agents.md) with suggested paths and a mini-challenge
- [Course policy on generative AI](../course-information.md#generative-ai-policy) (this book)
