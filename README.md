# 🇦🇪 UAE Tech Internships & Early-Career Opportunities

[![Auto-Sync Tech Listings](https://github.com/Kavyasree-351/UAE-Tech-internship/actions/workflows/auto_sync.yml/badge.svg)](https://github.com/Kavyasree-351/UAE-Tech-internship/actions/workflows/auto_sync.yml)
![Active Opportunities](https://img.shields.io/badge/Active%20Positions-361-brightgreen)
![Target Region](https://img.shields.io/badge/Region-Dubai%20%7C%20Abu%20Dhabi%20%7C%20UAE-blue)
![Last Synchronized](https://img.shields.io/badge/Last%20Updated-2026-12-18-orange)

> **Curated directory of Software Engineering, AI/ML, Data Science, Quantitative Trading, and Associate Product Management (APM) opportunities for university students and fresh graduates (0–2 years) across the United Arab Emirates.**

---

## 📊 Live Market Dashboard

| Metric | Count | Highlight Disciplines & Levels |
| :--- | :--- | :--- |
| **Total Active Opportunities** | **`361`** | Across Dubai, Abu Dhabi, Sharjah & UAE-Remote |
| 🎓 **Internships** | `50` | Summer, Winter, Off-Cycle, and Co-op placements |
| 🚀 **Graduate Schemes / Traineeships** | `90` | Structured rotational & graduate cohorts |
| 💼 **Early Career (0–2 yrs)** | `221` | Junior / Associate entry-level roles |
| 💻 **Software Engineering** | `114` | Backend, Frontend, Full Stack, Mobile, DevOps, SRE |
| 🤖 **AI & Data Science** | `173` | Machine Learning, GenAI, Data Analytics |
| 📱 **Product Management (APM)** | `55` | Associate PM, Technical Product Analyst |
| 📈 **Quantitative Trading** | `19` | Quant Dev, Algo Trading, Financial Engineering |

**Top Hiring Employers in UAE:**  
`Jobgether`, `Bybit`, `TALENTMATE`, `Binance`, `ByteDance`, `Revolut`, `Deliveryhero`, `Crewlia`

---

## ⚡ Featured & Recent Openings

| Company | Role Title | Category | Discipline | Location | Apply |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Moonward Capital** | Quantitative Developer, Crypto Market-Making | `Early Career (0-2 yrs)` | Quant | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4501686368) |
| **MedTourEasy Jaipur** | Data Analytics Trainee | `Graduate Program` | AI & Data | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4484538597) |
| **MedTourEasy Singapore** | Data Analytics Trainee | `Graduate Program` | AI & Data | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4483058536) |
| **MedTourEasy AP** | Data Analyst Trainee | `Graduate Program` | AI & Data | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4484595902) |
| **Vertiv** | API Developer | `Early Career (0-2 yrs)` | Software Engineering | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4452350341) |
| **Deliveryhero** | Product Manager - talabat pro (Acquisition) | `Early Career (0-2 yrs)` | Product Management (APM) | Dubai, UAE | [Apply ↗](https://jobs.smartrecruiters.com/deliveryhero/744000167862719) |
| **Point72** | Cubist Quantitative Researcher | `Early Career (0-2 yrs)` | Quant | Dubai, London, Paris, Hong Kong, Sydney, Toronto | [Apply ↗](https://boards.greenhouse.io/point72/jobs/7318012002?gh_jid=7318012002) |
| **Mdtresy Medical Travel Pvt Ltd** | Data Analyst Trainee | `Graduate Program` | AI & Data | United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4484188633) |
| **Hunter Bond** | Quant Developer - Up to $300k Base + Bonus | `Early Career (0-2 yrs)` | Quant | Abu Dhabi, Abu Dhabi Emirate, United Arab Emirates | [Apply ↗](https://www.linkedin.com/jobs/view/4495484825) |
| **Bybit** | Database Reliability Engineer Intern | `Internship` | AI & Data | Abu Dhabi, UAE; Hong Kong SAR; Kuala Lumpur, Malaysia | [Apply ↗](https://job-boards.eu.greenhouse.io/bybit/jobs/5084234101) |

👉 **[Browse Full Searchable Directory (361 Roles) in INTERNSHIPS.md →](./INTERNSHIPS.md)**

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
