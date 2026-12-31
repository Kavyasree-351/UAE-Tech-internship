# 🇦🇪 UAE Tech Internships & Early-Career Opportunities

[![Auto-Sync Tech Listings](https://github.com/Kavyasree-351/UAE-Tech-internship/actions/workflows/auto_sync.yml/badge.svg)](https://github.com/Kavyasree-351/UAE-Tech-internship/actions/workflows/auto_sync.yml)
![Active Opportunities](https://img.shields.io/badge/Active%20Positions-339-brightgreen)
![Target Region](https://img.shields.io/badge/Region-Dubai%20%7C%20Abu%20Dhabi%20%7C%20UAE-blue)
![Last Synchronized](https://img.shields.io/badge/Last%20Updated-2026-12-31-orange)

> **Curated directory of Software Engineering, AI/ML, Data Science, Quantitative Trading, and Associate Product Management (APM) opportunities for university students and fresh graduates (0–2 years) across the United Arab Emirates.**

---

## 📊 Live Market Dashboard

| Metric | Count | Highlight Disciplines & Levels |
| :--- | :--- | :--- |
| **Total Active Opportunities** | **`339`** | Across Dubai, Abu Dhabi, Sharjah & UAE-Remote |
| 🎓 **Internships** | `41` | Summer, Winter, Off-Cycle, and Co-op placements |
| 🚀 **Graduate Schemes / Traineeships** | `79` | Structured rotational & graduate cohorts |
| 💼 **Early Career (0–2 yrs)** | `219` | Junior / Associate entry-level roles |
| 💻 **Software Engineering** | `106` | Backend, Frontend, Full Stack, Mobile, DevOps, SRE |
| 🤖 **AI & Data Science** | `151` | Machine Learning, GenAI, Data Analytics |
| 📱 **Product Management (APM)** | `60` | Associate PM, Technical Product Analyst |
| 📈 **Quantitative Trading** | `22` | Quant Dev, Algo Trading, Financial Engineering |

**Top Hiring Employers in UAE:**  
`Bybit`, `Jobgether`, `Binance`, `ByteDance`, `Crewlia`, `TALENTMATE`, `Revolut`, `HiredBuddy`

---

## ⚡ Featured & Recent Openings

| Company | Role Title | Category | Discipline | Location | Apply |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dicetek LLC** | Junior Data Analyst – Finance | `Early Career (0-2 yrs)` | AI & Data | Abu Dhabi, Abu Dhabi Emirate, United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4507542485) |
| **Crewlia** | Software Engineer, New Grad (Remote) | `Early Career (0-2 yrs)` | Software Engineering | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4501314496) |
| **Binance** | Content Product Manager（12 months contractor） | `Early Career (0-2 yrs)` | Product Management (APM) | Australia; Hong Kong; Malaysia; New Zealand; Singapore; Taiwan; United Arab Emirates | [Apply ↗](https://job-boards.eu.greenhouse.io/binance/jobs/5036521101) |
| **Mdtresy Medical Travel Pvt Ltd** | Data Analyst Trainee | `Graduate Program` | AI & Data | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4484188633) |
| **Crewlia** | Associate Forward Deployed Engineer (aFDE) | `Early Career (0-2 yrs)` | Software Engineering | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4505141987) |
| **Gini Talent** | Junior Software Engineer | `Early Career (0-2 yrs)` | Software Engineering | Dubai, United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4504592121) |
| **ByteDance** | AI Full-Stack Engineer Graduate (Corporate Service System - Frontend) - 2027 Start | `Graduate Program` | AI & Data | Dubai, Dubai, United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4474557154) |
| **ByteDance** | Enterprise Services AI Agent Engineer - Project Intern (CIS) - 2027 Start | `Internship` | AI & Data | Dubai, Dubai, United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4500037549) |
| **ByteDance** | Enterprise Services AI Agent Engineer Graduate (Corporate Service System - Global Travel) - 2027 Start | `Graduate Program` | AI & Data | Dubai, Dubai, United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4475398701) |
| **Lifescience Squad** | Frontend Developer | `Early Career (0-2 yrs)` | Software Engineering | Sharjah Emirate, United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4506526245) |

👉 **[Browse Full Searchable Directory (339 Roles) in INTERNSHIPS.md →](./INTERNSHIPS.md)**

---

## 🎯 Target Scope & Disciplines

This repository tracks early-career opportunities in the UAE:

1. **Software Engineering**:
   - Backend (Python, Go, Java, Node.js, C++)
   - Frontend & Mobile (React, TypeScript, iOS, Android, Flutter)
   - Systems, DevOps, Cloud Infrastructure, & SRE
2. **AI & Data Science**:
   - Machine Learning Engineers, Deep Learning, & GenAI/LLM developers
   - Data Analysts, BI Engineers, and Data Scientists
3. **Product Management (APM)**:
   - Associate Product Managers (APM), Technical Product Analysts, PM Interns
4. **Quantitative Engineering & Trading**:
   - Quantitative Researchers, Quant Developers, and Algorithmic Trading Analysts

---

## 🤖 Automated Architecture

```
┌─────────────────────────────────┐
│   Official ATS APIs & JobSpy    │
│  (Greenhouse, Lever, SmartRec,  │
│   LinkedIn / Indeed Dubai)      │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│   Gemini 2.5 Flash Agentic      │
│  - Filters out >2 yrs roles     │
│  - Verifies UAE physical/remote │
│  - Categorizes & classifies     │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│   GitHub Actions (Every 6 hrs)  │
│  - Prunes expired (>30 days)    │
│  - Auto-updates README.md &     │
│    INTERNSHIPS.md               │
└─────────────────────────────────┘
```

---

## 🛠️ Local Development & Manual Run

1. Clone this repository:
   ```bash
   git clone https://github.com/Kavyasree-351/UAE-Tech-internship.git
   cd interns-jobs
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run pipeline:
   ```bash
   export GEMINI_API_KEY="your_api_key_here"  # Optional: high-precision AI filter
   python main.py
   ```

---

## 🤝 Contributing & Submitting a Role

Know of a tech internship or graduate program in Dubai/UAE that should be listed?
- Feel free to open an **[Issue](https://github.com/Kavyasree-351/UAE-Tech-internship/issues)** or submit a **Pull Request**.
- If your company uses Greenhouse, Lever, or SmartRecruiters, add your board token to `src/fetchers.py`!

*Disclaimer: All job listings and trademarks belong to their respective corporate entities. Direct application links lead directly to official employer career portals.*
