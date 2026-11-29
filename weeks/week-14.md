# Week 14 · Final Engineering Design Expo and Course Synthesis

**Topics:** communicating models and uncertainty; technical vs. non-technical audiences; limitations; recommendations; the future of engineering data science.

## Learning outcomes
By the end of the week you can:
- defend an engineering recommendation built on data, including its uncertainty and its limits
- explain the same result to a technical panel and to a non-technical decision-maker
- reflect on how your use of AI tools changed over the semester, and what you verified yourself

## 🏁 Final Design Expo
Teams **defend their engineering decisions, not just their ML accuracy.** The deliverables and rubric are in the [**Final Group Project brief**](../projects/final-group-project.md#milestone-3-final-design-expo-week-14).

### Run sheet (per team, 15–18 min)
| Segment | Time | What the panel looks for |
|---|---|---|
| Problem and stakes | 2 min | Who decides, what it costs if wrong, which constraints matter |
| Data | 2 min | Source, size, cleaning decisions, what is missing |
| Model and validation | 3 min | Baseline vs. final model, cross-validation, uncertainty, operating envelope |
| **Design recommendation** | 2 min | A specific decision, with the evidence behind it and its main assumption |
| Live demo | 2–3 min | The app or notebook running on a new input |
| Ethics and limitations | 1 min | The top Deon risks and what you did about them |
| Panel questions | 3–5 min | Answers grounded in the data, not guesses |

### Panel roles
Classmates and invited guests rotate through three roles and ask at least one question each:
- **Client:** "Will this save us money or time, and how sure are you?"
- **Regulator:** "What happens when the model is wrong? Who is accountable?"
- **Plant manager:** "What will my operators actually do differently on Monday?"

### Peer evaluation
Every student scores each other team (except their own) on four criteria, 1–5 each: clarity of the recommendation, quality of validation, honesty about limitations, and the demo. The averaged scores are shared with the instructor as one input to the presentation grade.

## 🧠 Course synthesis activity (30 min)
1. **Workflow map (10 min):** in teams, draw the course workflow on one page (problem → data → cleaning → EDA → model → validation → decision → ethics) and mark where your project struggled most.
2. **Gallery walk (10 min):** post the maps around the room; each student adds one sticky note to another team's map with something they would do differently.
3. **Final discussion (10 min):** *What skills become **more** important for engineers as AI becomes more capable?*

Each student then writes one paragraph, in their own words, to close their AI Engineering Log for the course.

## 📝 Due
**Final group project:** repository + notebook/code + report + presentation + AI Engineering Log + **individual contribution statement**.

## 📚 Final exam review (open book; bring a laptop)
- Rework the flashcard decks for every week: [**all in-class activities and flashcards**](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/).
- Re-run the four Colab notebooks from a fresh copy and make sure you can explain each output.
- Revisit the interactive explorers: [Anscombe](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/anscombe.html), [overfitting](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/overfitting.html), [threshold](https://judebebo32.github.io/Data-Science-for-Engineering-Design-CHEG-472B/threshold.html).
- Know how to choose a metric for an engineering cost, read a confusion matrix, spot data leakage and explain extrapolation risk.
