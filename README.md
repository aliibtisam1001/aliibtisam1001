
<!-- ==================== HEADER ==================== -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=12,20,24&amp;height=240&amp;section=header&amp;text=Ali%20Ibtisam&amp;fontSize=65&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=35&amp;desc=Data%20Science%20%7C%20Machine%20Learning%20%7C%20AI%20Security&amp;descSize=18&amp;descAlignY=58" width="100%" alt="Header"/>

<img src="./avatar.png" width="150" alt="Ali Ibtisam"/>

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;duration=3000&amp;pause=1000&amp;color=A855F7&amp;center=true&amp;vCenter=true&amp;width=750&amp;lines=Data+Science+Undergraduate;Junior+Machine+Learning+Engineer;AWS+Technical+Lead;Open+Source+%26+AI+Security+Contributor;Turning+Data+Into+Intelligent+Decisions" alt="Typing SVG"/>
</a>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=aliibtisam1001&color=8B5CF6&style=for-the-badge)
![Scholarship](https://img.shields.io/badge/Scholarship-Fully%20Funded-8B5CF6?style=for-the-badge)
![Location](https://img.shields.io/badge/Based%20in-Malaysia-7C3AED?style=for-the-badge)

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-A855F7?style=for-the-badge&logo=vercel&logoColor=white)](https://aliibtisam.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/aliibtisam1001)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:somierajput@gmail.com)

</div>

---

<!-- ==================== ABOUT ME ==================== -->

## 👨‍💻 About Me

I'm a Data Science undergraduate at **Albukhary International University, Malaysia**, studying on a fully funded scholarship.

I enjoy building end-to-end machine learning systems, developing intelligent applications, and solving real-world problems through data and AI.

My interests lie at the intersection of **Machine Learning, Generative AI, Business Intelligence, and AI Security.**

```python
class AliIbtisam:

    education = "BSc Data Science"
    university = "Albukhary International University"
    location = "Malaysia"
    scholarship = "Fully Funded"

    focus_areas = [
        "Machine Learning",
        "Data Science",
        "Generative AI",
        "Predictive Analytics",
        "AI Security"
    ]

    research_interests = [
        "Privacy-Preserving Generative AI",
        "Trustworthy AI",
        "AI Agent Security"
    ]

    open_to = [
        "Global Internships",
        "Entry-Level Opportunities",
        "Research Collaborations",
        "Open-Source Contributions"
    ]
```

> **Mission:** Building intelligent, reliable and secure systems that turn data into meaningful decisions.

---

<!-- ==================== OPEN SOURCE ==================== -->

## 🛡️ Open-Source Contributions

### Agent Tool Call Gate — AI Security Contributor

![Open Source](https://img.shields.io/badge/Open%20Source-Contributor-8B5CF6?style=flat-square)
![Security](https://img.shields.io/badge/Security-Responsible%20Disclosure-22C55E?style=flat-square)
![Release](https://img.shields.io/badge/Patched%20Release-v0.3.1-A855F7?style=flat-square)

Contributed to an open-source AI security project designed to protect AI agent tool calls.

- Identified a security vulnerability affecting custom credential checks.
- Responsibly disclosed the vulnerability through the project's security policy.
- Contributed a patch to address the issue.
- Credited as a co-author of the fix released in **v0.3.1**.

The maintainer reported that the existing benchmark results remained unchanged after the patch.

| Security Benchmark | Result |
| :--- | :---: |
| Attack leakage | 0 / 58 |
| Benign calls incorrectly denied | 0 / 34 |
| Patched release | v0.3.1 |

<!-- Uncomment the following line after adding the actual advisory URL. -->
<!-- [View GitHub Security Advisory](YOUR_ADVISORY_URL) -->

---

<!-- ==================== FEATURED PROJECTS ==================== -->

## 🚀 Featured Projects

### 01. DataPilot AI

**AI-Powered Business Intelligence Command Center**

An intelligent analytics platform that enables users to query databases using natural language and receive SQL-generated insights and interactive visualizations.

```mermaid
flowchart LR
    A["Natural Language"] --> B["LLM"]
    B --> C["SQL Validation"]
    C --> D[("Database")]
    D --> E["BI Dashboard"]

    style A fill:#A855F7,color:#fff,stroke:none
    style B fill:#8B5CF6,color:#fff,stroke:none
    style C fill:#7C3AED,color:#fff,stroke:none
    style D fill:#8B5CF6,color:#fff,stroke:none
    style E fill:#A855F7,color:#fff,stroke:none
```

**Project Benchmarks**

| Metric | Result |
| :--- | :---: |
| Security tests passed | 100 / 100 |
| SQL attacks blocked | 34 / 34 |
| Query speed | < 50 ms |

**Technology Stack**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-A855F7?style=for-the-badge&logo=streamlit&logoColor=white)](https://datapilot-ai-by-aliibtisam.streamlit.app/)

---

### 02. Reel Editor Skill

**Portable AI-Agent Skill for Video Editing**

A self-contained skill that lets coding agents turn talking-head videos into vertical reels with short captions, highlighted words, animated titles, progressive lists, and speech-timed punch-in zooms.

The agent interprets the speech and authors the edit. A local Python helper prepares the footage, checks the layout, and renders the final MP4. Install the standalone skill ZIP in a coding agent with local file and command access.

| Project Detail | Target / Coverage |
| :--- | :---: |
| Release | [v1.0.4](https://github.com/aliibtisam1001/reel-editor-skill/releases/tag/v1.0.4) |
| Video output target | 1080 x 1920, 30 fps |
| Speech loudness target | Near -14 LUFS |
| Regression CI | Linux and Windows; Python 3.10 and 3.12 |
| Regression tests | 76 per CI job; zero skips |

[![Tests](https://github.com/aliibtisam1001/reel-editor-skill/actions/workflows/tests.yml/badge.svg?branch=main&event=push)](https://github.com/aliibtisam1001/reel-editor-skill/actions/workflows/tests.yml)

**Technology Stack**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![HyperFrames](https://img.shields.io/badge/HyperFrames-A855F7?style=flat-square)
![GSAP](https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=gsap&logoColor=black)

[![View Repository](https://img.shields.io/badge/View%20Repository-A855F7?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aliibtisam1001/reel-editor-skill)
[![Download Skill](https://img.shields.io/badge/Download%20Skill-v1.0.4-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aliibtisam1001/reel-editor-skill/releases/download/v1.0.4/reel-editor-skill-1.0.4.zip)

[Setup and installation](https://github.com/aliibtisam1001/reel-editor-skill#readme) | [Demo walkthrough](https://github.com/aliibtisam1001/reel-editor-skill/blob/main/docs/DEMO_WALKTHROUGH.md)

---

### 03. Customer Churn Intelligence

**Explainable Machine Learning for Customer Retention**

A predictive analytics system that identifies customers at risk of leaving and explains the factors influencing each prediction using SHAP.

```mermaid
flowchart LR
    A["Customer Data"] --> B["Feature Engineering"]
    B --> C["XGBoost"]
    C --> D["SHAP Explainability"]
    D --> E["Prediction Dashboard"]

    style A fill:#A855F7,color:#fff,stroke:none
    style B fill:#8B5CF6,color:#fff,stroke:none
    style C fill:#7C3AED,color:#fff,stroke:none
    style D fill:#8B5CF6,color:#fff,stroke:none
    style E fill:#A855F7,color:#fff,stroke:none
```

**Model Performance**

| Metric | Result |
| :--- | :---: |
| Dataset size | 7,043 customers |
| ROC-AUC | 0.88 |
| Recall | 0.78 |
| Model | XGBoost |

**Technology Stack**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-017CEE?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-FF0051?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-A855F7?style=for-the-badge&logo=streamlit&logoColor=white)](https://customer-churn-prediction-by-ali-ibtisam.streamlit.app/)

---

<!-- ==================== TECHNICAL SKILLS ==================== -->

## 💻 Technical Skills

### Programming & Databases

<div align="left">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

### Machine Learning & Artificial Intelligence

![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-017CEE?style=for-the-badge)
![Random Forest](https://img.shields.io/badge/Random%20Forest-228B22?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-FF0051?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)

**Core Competencies:** Classification, Regression, Time-Series Forecasting, Feature Engineering, Anomaly Detection, Predictive Modeling and Model Evaluation.

### Data Analysis & Visualization

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

### Development & Deployment

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge)

---

<!-- ==================== RESEARCH ==================== -->

## 🔬 Research Interests

| Research Area | Focus |
| :--- | :--- |
| Privacy-Preserving Generative AI | Protecting sensitive information in LLM applications |
| AI Agent Security | Secure tool execution and trustworthy AI agents |
| Explainable AI | Interpretable and transparent machine learning models |
| Applied Machine Learning | Predictive modeling and real-world decision-making |
| Time-Series Forecasting | Learning patterns from temporal data |

I'm particularly interested in exploring how AI systems can become more secure, privacy-aware, reliable and practically deployable.

**Open to research collaborations with academics, research students and industry professionals.**

---

<!-- ==================== LEADERSHIP ==================== -->

## 💼 Leadership & Experience

| Position | Organization | Duration |
| :--- | :--- | :--- |
| Technical Team Lead | AWS SBG at AIU | Oct 2026 – Present |
| PR Lead | IEEE Student Branch AIU | Nov 2026 – Present |
| Campus Ambassador | Vecura | Nov 2026 – Present |
| Campus Ambassador | GeeksforGeeks | Jan – Jun 2026 |

### GeeksforGeeks — Community Impact

- Recruited and onboarded **60+ students** within three months.
- Exceeded regional recruitment targets by **20%**.
- Facilitated **3+ technical sessions** covering Data Science and Python/ML fundamentals.
- Analyzed engagement metrics to improve outreach and content strategies.

---

<!-- ==================== EDUCATION ==================== -->

## 🎓 Education

### Albukhary International University, Malaysia

**Bachelor's Degree in Data Science**

October 2025 – Expected December 2028

- Fully funded scholarship recipient.
- Focused on Machine Learning, Data Analytics and Artificial Intelligence.

### FAST National University of Computer and Emerging Sciences

**Previous Undergraduate Studies in Cyber Security**

August 2023 – August 2025

---

<!-- ==================== ACHIEVEMENTS ==================== -->

## 🏆 Achievements

- 🛡️ Open-Source Security Contributor — Agent Tool Call Gate v0.3.1
- 🎓 Fully Funded Scholarship — Albukhary International University
- 🥈 Second Place — FAST Problem Solving Challenge
- 🌍 Pakistan Delegate — International Paddy Field Festival, Malaysia

---

<!-- ==================== CERTIFICATIONS ==================== -->

## 📜 Certifications & Professional Learning

- Python Data Associate — DataCamp
- Google Cyber Security Professional Certificate
- Armenia LLM Summer School — Nebius AI / Yerevan State University
- Energy and Renewable: Machine Learning for the Power Grid

---

<!-- ==================== GITHUB STATS ==================== -->

## 📊 GitHub Statistics

<div align="center">

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=aliibtisam1001&amp;theme=radical" alt="GitHub Statistics"/>

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=aliibtisam1001&amp;theme=radical" alt="Languages by Repository"/>

<br/><br/>

<img width="70%" src="https://streak-stats.demolab.com?user=aliibtisam1001&amp;theme=radical&amp;hide_border=true&amp;background=0D1117&amp;ring=A855F7&amp;fire=A855F7&amp;currStreakLabel=A855F7" alt="GitHub Streak"/>

</div>

### Contribution Activity

<div align="center">

<img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=aliibtisam1001&amp;theme=radical" alt="Contribution Activity Graph"/>

<sub>Stats and activity cards by <a href="https://github.com/vn7n24fzkq/github-profile-summary-cards">GitHub Profile Summary Cards</a>.</sub>

</div>

### Contribution Snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aliibtisam1001/aliibtisam1001/output/github-contribution-grid-snake-dark.svg"/>
  <img width="100%" src="https://raw.githubusercontent.com/aliibtisam1001/aliibtisam1001/output/github-contribution-grid-snake-dark.svg" alt="GitHub Contribution Snake"/>
</picture>

</div>

---

<!-- ==================== OPPORTUNITIES ==================== -->

## 🌍 Open to Opportunities

I'm actively interested in opportunities related to:

- Data Science
- Machine Learning Engineering
- AI Engineering
- Data Analytics & Business Intelligence
- AI Security & Privacy-Preserving AI
- Research Assistantships

**Available for global internships, research collaborations, remote opportunities and open-source projects.**

---

<!-- ==================== CONTACT ==================== -->

## 🤝 Let's Connect

<div align="center">

Interested in collaborating on a project, discussing research, or exploring professional opportunities? Feel free to reach out.

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-A855F7?style=for-the-badge&logo=vercel&logoColor=white)](https://aliibtisam.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/aliibtisam1001)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:somierajput@gmail.com)

<br/><br/>

**Learn continuously. Build meaningfully. Contribute openly.**

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=12,20,24&amp;height=130&amp;section=footer" width="100%" alt="Footer"/>

</div>
