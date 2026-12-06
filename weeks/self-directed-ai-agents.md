# Optional Self-Directed Module · Building AI Agents

**Optional · not graded · work at your own pace**\
**Course:** *AI Agents for Beginners* by Microsoft (free, open-source, MIT licence)\
**Start here:** [github.com/microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) · course site: [aka.ms/ai-agents-beginners](https://aka.ms/ai-agents-beginners)

## 🧭 What this is
In Week 10 you used generative AI as a **coding assistant**: you asked, it answered, and you checked. An **AI agent** goes one step further. It is a program built around a language model that can **plan, call tools (your Python functions, databases, web services) and act on the results**, often in several steps, with little prompting from you.

Microsoft's course is an **18-lesson, beginner-friendly introduction to building agents**. Each lesson has a written version with Python code samples, and Lessons 1–13 also have a short video. The lessons stand on their own, so you can take only the ones you need.

This module is for you if you want to go beyond the course, for example to build a smarter tool for your **final group project**, to understand what agentic AI systems are before you meet them in industry, or just because you are curious.

## 🎯 Why it matters for an engineer
- Engineering work is already a loop of *plan → look up data → calculate → check → report*. Agents automate pieces of that loop, so you need to know where they help and where they fail.
- Every agent that calls a tool is a place where an error can be **silently trusted**. The skills from this course (verify, test, state assumptions, disclose AI use) matter *more* with agents, not less.
- Employers are asking about agentic workflows. Being able to say "I built a small one, tested it and can tell you its limits" is a strong, honest statement.

## 🔗 How it connects to this course
| Course element | Link to the agents course |
|---|---|
| [Week 10 · Generative AI and AI-Assisted Coding](week-10.md) | Lessons 1–4 extend "AI as an assistant" to "AI as a tool-using system" |
| [HW 7 · AI Code Audit](../homework/hw-07-ai-code-audit.md) | Audit an agent's tool calls the same way: what did it run, what did it assume, what did it get wrong? |
| [Week 11 · Git and GitHub](week-11.md), [HW 8 · Reproducible Repository](../homework/hw-08-reproducible-repository.md) | You will fork and clone the course repository, and you must keep keys and secrets out of your repo |
| [Week 13 · Responsible Data Science and Ethics](week-13.md), [HW 10 · Model Card and Datasheet](../homework/hw-10-model-card-datasheet.md) | Lessons 6 and 18 (trustworthy and secure agents) are the agent version of the Deon checklist |
| [Final Group Project](../projects/final-group-project.md) | A small, well-tested tool-using agent can be one component of a project, if you document its limits |

## ✅ Before you start
- You are comfortable with the Python from Weeks 2–4 (functions, lists and dictionaries, running a notebook or script).
- You have a **GitHub account** (you need one from Week 11) and can fork a repository.
- Read the course's own setup page first: `00-course-setup/README.md` in the repository. Parts of the course use **Microsoft Foundry** (formerly Azure AI Foundry), which needs an **Azure account**, and some samples can use other OpenAI-compatible model providers. Check the setup page for what is free and what could cost money **before** you sign up for anything. You never need to enter payment details for this optional module.
- 🔐 **Never paste an API key into a notebook, a commit or a public repository.** Use environment variables or the `.env` approach the course describes, and add `.env` to `.gitignore`.

## 🗺️ The 18 lessons
Lesson titles are from the course. The last column is our suggestion for why the lesson matters to an engineer.

| # | Lesson | Why it matters to you |
|---|---|---|
| 1 | Intro to AI Agents and Agent Use Cases | Vocabulary and realistic use cases |
| 2 | Exploring AI Agentic Frameworks | The landscape of tools; pick one and stick with it |
| 3 | Understanding AI Agentic Design Patterns | A common language for how agents are structured |
| 4 | Tool Use Design Pattern | The core idea: the model calls *your* verified Python function instead of guessing a number |
| 5 | Agentic RAG | Answering from your own documents (standards, datasheets) |
| 6 | Building Trustworthy AI Agents | Reliability, safety and transparency |
| 7 | Planning Design Pattern | Breaking a task into steps (and checking the plan) |
| 8 | Multi-Agent Design Pattern | Several specialised agents working together |
| 9 | Metacognition Design Pattern | Agents that review their own work |
| 10 | AI Agents in Production | What changes when a prototype meets real users |
| 11 | Using Agentic Protocols (MCP, A2A and NLWeb) | Standard ways for agents to reach tools and each other |
| 12 | Context Engineering for AI Agents | What the model sees, and why it changes the answer |
| 13 | Managing Agentic Memory | What an agent should and should not remember |
| 14 | Exploring Microsoft Agent Framework | Hands-on with Microsoft's framework |
| 15 | Building Computer Use Agents (CUA) | Agents that operate a screen or browser |
| 16 | Deploying Scalable Agents | Running agents beyond your laptop |
| 17 | Creating Local AI Agents | Models that run on your own machine (privacy, cost) |
| 18 | Securing AI Agents | Prompt injection, permissions and misuse |

## 🛤️ Suggested paths
**Starter (about 3–4 hours): "What is an agent?"**\
Lessons 1, 3 and 4. Read each lesson, watch its video, and run the Lesson 4 code sample.

**Engineer's path (about 8–10 hours): "A tool I can trust"**\
Lessons 1, 3, 4, 5, 6 and 18. You end with a small agent that calls an engineering function and with notes on how you would check it.

**Deep dive: "From prototype to practice"**\
Add Lessons 7–13, then choose among 14–17 for the framework or deployment style that fits your project.

## 🧪 Mini-challenge (optional)
Build a tiny agent with **one tool**, a Python function you already wrote and tested (for example your `lmtd()` function from Week 10, or a unit-conversion helper). Then:
1. Ask the agent five questions that need the tool. Record whether it called the tool and whether it used the right inputs.
2. Ask two questions it *should refuse or flag* (missing data, impossible values). Record what it did.
3. Compare its answers with the function called directly. Where did they differ, and why?
4. Write a half-page note: **what the agent does well, where you would not trust it, and what you would test before relying on it.**

Add the note to your **AI Engineering Log** (see [Course information](../course-information.md)). It is a good record of what you learned and an honest AI-use disclosure.

## 🎥 Videos, community and extras
- Lessons 1–13 each link to a short video from the course page. Lessons 14–18 are text and code only.
- Each lesson has an "Extra Learning" link to Microsoft Learn material.
- Questions about the *course itself* can go to Microsoft's community: the Microsoft Foundry [Discord](https://aka.ms/foundry/discord) and [developer forum](https://aka.ms/foundry/forum).
- The course is translated into many languages, so you can switch the language of the lessons.

## ⚠️ Notes
- This is a third-party course. It changes over time (lesson names, tools and setup steps may move), so follow the repository's current instructions if they differ from this page.
- Agent frameworks are young and change quickly. Learn the **design patterns** (Lessons 3, 4, 7, 8 and 9); they will outlast any single library.
- Check the [course policy on generative AI](../course-information.md#generative-ai-policy) before using agents or AI services in graded work, and disclose any use.
