# Hi, I'm Christopher 👋

**Self-taught developer in Houston. I build software and AI tools that real teams use, and I check the AI's work instead of trusting it.**

I ask a lot of questions, own my mistakes, and I'd rather be useful than impressive.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white)
![Google Workspace](https://img.shields.io/badge/Google_Workspace-4285F4?style=flat&logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

---

## How I work

1. **Learn the work first.** I sit with the people doing it before I build anything.
2. **Build what fits.** Plain code where rules must be exact, AI where it helps, a person wherever a mistake would be costly.
3. **Check it against the source.** A number isn't right because a program produced it. It's right once it's been checked.
4. **Hand it off.** Training, plain-language guides, and a runbook, so the tool doesn't depend on me.

---

## What I've built

### 📦 Distribution & intake app for a Houston nonprofit
**[focus-houston-internal-tool](https://github.com/Zarco-ai/focus-houston-internal-tool)**

**The problem:** A nonprofit serving mothers and babies tracked every distribution with tally marks on paper and built its monthly funder report by hand.

**What changed:** The center now uses the app on every distribution day and for intakes. Staff count donated goods on a phone, and the monthly report fills itself into the organization's own spreadsheet in the format its funders already know. No mother's name is ever stored.

**My role:** Volunteer developer. I ran discovery with the center director, scoped it, built it with Claude Code, trained both directors in person and on video, and wrote the handoff docs.

**Under the hood:** Python · Flask · PostgreSQL · Alembic · Google sign-in with roles · Google Sheets and Forms integration · Render · 600+ automated tests. Prices are frozen onto each record when it's approved, so past reports never change.

> This repo is a portfolio copy. The version the organization runs stays private to protect its data.

### ⚖️ Statutory Agent: AI answers about Texas computer-crime law
**[Computer-Crimes-Agent](https://github.com/Zarco-ai/Computer-Crimes-Agent)**

**The problem:** AI answers about the law sound confident even when they're wrong.

**What changed:** Every answer cites the exact section of the statute behind it. A verifier checks each citation against what the system actually looked up, and if a claim can't be backed up, it refuses instead of guessing.

**Under the hood:** OpenAI tool calling · Pinecone · Streamlit · a 42-question evaluation, including 14 questions it should refuse · 95 tests that run offline.

### 🔍 Data pipeline audit: Harris County business data
**[Harris-CBP-2023-Audit](https://github.com/Zarco-ai/Harris-CBP-2023-Audit)**

**The problem:** An AI-generated data pipeline produced numbers that looked right and weren't.

**What changed:** I traced the cause (nested categories counted twice), replaced 41 test checks that could never fail, and verified the results row by row against the Census Bureau's own API, with zero mismatches.

---

## 📚 Currently learning
- AWS Cloud Practitioner
- System design, through the FOCUS build
- Writing Python by hand, without AI
- Computer science classes, starting this spring

---

## 📬 Let's talk
Hiring for a software or solutions role, or need a tool built for your team? I'd like to hear about it.

📧 **zarco2457@gmail.com** · 💼 [LinkedIn](https://www.linkedin.com/in/christopher-zarco-41359a41b/)
