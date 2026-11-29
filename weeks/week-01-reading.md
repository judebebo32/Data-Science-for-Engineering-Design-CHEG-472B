# What Is Data Science? A Reader for Engineering Design

*CHEG 472B · Week 1 reference reading · about 20 minutes*

## 1. A working definition

**Data science is the practice of turning data into decisions.** It combines three things:

1. **Computing**: code that can load, clean and analyse far more data than a spreadsheet can.
2. **Statistics**: ways to summarise data, quantify uncertainty, and tell a real effect from noise.
3. **Domain knowledge**: for us, engineering. It tells us which questions matter, which numbers are physically possible, and what a result means for a design.

Take any one of the three away and things go wrong. Computing without statistics gives confident nonsense. Statistics without computing cannot handle a plant historian with ten million rows. Both without engineering knowledge produce a model that predicts negative flow rates or recommends a reactor temperature above the vessel's rating.

## 2. Why engineers in particular

Modern engineered systems produce data continuously: smart meters, PLC and SCADA logs, lab instruments, drones, satellites and phone sensors. Some uses that are already routine in industry:

| Area | Data | Decision supported |
|---|---|---|
| Process plants | Temperatures, pressures, flows every second | Detect faults early, optimise yield and energy |
| Civil infrastructure | Strain gauges, inspection images | Prioritise bridge maintenance |
| Energy | Smart-meter and weather data | Forecast demand, size batteries and solar |
| Materials | Composition and test results | Design stronger, cheaper mixes and alloys |
| Environment | Air- and water-quality sensors | Siting, compliance, public health alerts |
| Manufacturing | Machine vibration, camera images | Predictive maintenance, automated QC |
| Robotics and vehicles | Distance, IR, IMU and camera streams | Autonomous navigation and control |

Engineering design is iterative: propose, analyse, test, refine. Data science shortens each loop. A validated model can test thousands of design options in seconds before any prototype is built.

## 3. The language of engineering design

Every engineering data project can be described with the same vocabulary. Learn it now, because you will use it in every assignment.

- **Inputs (given conditions)**: things the world hands you and you cannot choose, such as weather, feed composition or site geology.
- **Design variables (decision variables)**: things you choose, such as pipe diameter, catalyst loading or motor speed.
- **Constraints**: limits that must be satisfied, such as maximum pressure, budget, codes and standards, or safety margins.
- **Objectives and performance metrics**: what "better" means, as a number. Examples are cost per unit, efficiency, reliability, or prediction error (RMSE).
- **Outputs (responses)**: what the system does, which you measure or predict.

In a machine-learning model, inputs and design variables usually become **features**, and the output you want to predict becomes the **target**.

## 4. Experimental vs. operational data

- **Experimental data** comes from planned tests. You control the conditions, so cause-and-effect conclusions are stronger, but data are expensive and often few.
- **Operational data** comes from systems running normally. It is plentiful and cheap, but messy. Variables move together (they are confounded), sensors drift, and unusual conditions are rare.

Much of this course is about getting trustworthy conclusions from imperfect operational data.

## 5. Data-driven vs. physics-based models

| | Physics-based (mechanistic) | Data-driven (empirical / ML) |
|---|---|---|
| Built from | Conservation laws, transport, thermodynamics | Examples of inputs and outputs |
| Strengths | Extrapolates; interpretable; needs little data | Captures complex behaviour that no one has modelled; fast to build when data exist |
| Weaknesses | Slow to build; needs simplifying assumptions | Fails outside its training range; needs good data; can learn spurious patterns |
| Example | Darcy–Weisbach pressure drop | Random forest predicting concrete strength |

The best engineering practice is often **hybrid**: use physics to choose features and check plausibility, and use data to calibrate and to capture what the physics misses.

## 6. Four kinds of analytics

1. **Descriptive**: what happened? Example: average energy use per building last month.
2. **Diagnostic**: why did it happen? Example: the compressor trips correlate with humidity.
3. **Predictive**: what will happen? Example: forecast tomorrow's load.
4. **Prescriptive**: what should we do? Example: choose operating conditions that minimise cost subject to constraints.

Value, and difficulty, increase from 1 to 4.

## 7. The data science lifecycle

**Question → Collect → Clean → Explore → Model → Evaluate → Communicate → Deploy and monitor → (new questions)**

In practice, 50–80 % of the effort goes into collecting and cleaning data. Evaluation must use data the model has never seen. Communication must state **uncertainty and limitations**. Deployed models must be **monitored**, because the world changes: new feedstock, a replaced sensor, a new season.

## 8. Python, machine learning and AI in one picture

- **Python** is the language we use: free, readable, with libraries for everything (NumPy, pandas, matplotlib, scikit-learn).
- **Machine learning (ML)** is a family of algorithms that learn patterns from examples: regression, decision trees, random forests, neural networks.
- **Artificial intelligence (AI)** is the broader goal of machines doing tasks that seem to need intelligence. **Generative AI** (large language models such as ChatGPT, Claude or Gemini) can now write code too.

AI can write code, so why learn it? Because the engineer remains **accountable**. You must be able to read the code, test it, notice when it is wrong, and explain the result to a client, a regulator or a jury. That is why every assignment in this course includes an **AI Engineering Log**: ASK, USE, VERIFY, CORRECT, REFLECT.

## 9. Common traps

- **Garbage in, garbage out.** Bad or biased data give bad models, however sophisticated the algorithm.
- **Correlation is not causation.** Hot weather drives both ice-cream sales and drownings.
- **Overfitting.** A model that memorises the training data fails on new data.
- **Data leakage.** Information from the answer sneaks into the inputs, giving fake-good results.
- **Ignoring units and physics.** Always ask: is this number physically possible?
- **Forgetting people.** Privacy, fairness and safety are part of engineering, not an add-on (Week 13).

## 10. Questions to discuss before Week 2

1. Name one system you have worked with (a lab, an internship, a car, a phone) that produces data. What decision could that data improve?
2. For that system, list one input, one design variable, one constraint, one objective and one output.
3. Would you use a physics-based model, a data-driven model, or both? Why?
4. What could go wrong if the model were deployed without monitoring?

---
*Further reading:* the readings list for Week 1 in the course book includes free sources: Berkeley's *Computational and Inferential Thinking* (Chapter 1), *Python Data Science Handbook* (Preface), and Google's *Machine Learning Crash Course* introduction.
