<h1 align="center">Ruhann</h1>

<p align="center">
  Final-year B.Tech Computer Science (Data Science) student at VIT Chennai · Graduating June 2027
</p>

<p align="center">
  I build applied AI systems: multi-agent workflows and ML fairness tooling.<br>
  I care most about measuring why models fail, not just whether they work.
</p>

<p align="center">
  <a href="https://linkedin.com/in/ruhann-pn"><img src="https://img.shields.io/badge/LinkedIn-ruhann--pn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:ruhann0729@gmail.com"><img src="https://img.shields.io/badge/Email-ruhann0729@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#projects">Projects</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#certifications">Certifications</a> ·
  <a href="#contact">Contact</a>
</p>

---

## About

| | |
|---|---|
| **Education** | B.Tech, Computer Science and Data Science, VIT Chennai (June 2027) |
| **Currently** | Finishing my B.Tech final project on AegisML |
| **Looking for** | Applied AI / ML Engineer and Data Scientist roles |
| **Focus areas** | Multi-agent systems, ML governance, fairness and drift monitoring |

---

## Projects

| Project | What it does | Key result |
|---|---|---|
| [**AegisML**](https://github.com/ruhannpn/AegisML) | Governed multi-agent AutoML platform | Every model passes fairness gates and human approval before shipping |
| [**Bias Drift Detection**](https://github.com/ruhannpn/bias-drift-detection) | Detects and explains fairness drift in deployed models | Disparate Impact 0.71 → 0.97 without retraining |

<br>

### [AegisML](https://github.com/ruhannpn/AegisML): Governed Multi-Agent AutoML Platform

A 6-node LangGraph workflow with a FastAPI backend that automates model training under governance controls, so every model that ships has passed fairness checks and human approval.

| Area | Design |
|---|---|
| **Constrained LLM use** | Only the Planner Agent (Groq) calls an LLM. The Data Agent uses deterministic keyword-matched functions, keeping most of the pipeline reproducible and auditable. |
| **Models** | RandomForest, XGBoost and Logistic Regression ensembles |
| **Fairness gates** | Disparate Impact ≥ 0.80 and Demographic Parity Difference ≤ 0.10 enforced before a model can proceed |
| **Human-in-the-loop** | Interrupt/resume governance gate with dropdown-based rejection routing |
| **Crash durability** | SqliteSaver checkpointing resumes an interrupted run where it stopped |
| **Audit trail** | Two separate SQLite stores: `pipeline_state.db` for execution resumption, `audit_log.db` for the governance record |
| **Drift monitoring** | Integrates the Bias Drift Detection work as a governance layer |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

<br>

### [Bias Drift Detection System](https://github.com/ruhannpn/bias-drift-detection)

A fairness monitoring framework that detects when a model's behaviour drifts over time and traces the cause.

| Area | Design |
|---|---|
| **Drift detection** | PSI, Kolmogorov-Smirnov test, Mann-Kendall trend test and CUSUM, run on 1.3M+ LendingClub records |
| **Root-cause tracing** | SHAP attributions identify which features drive the drift |
| **Mitigation** | Disparate Impact improved from 0.71 to 0.97 without retraining the model |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-6A5ACD?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)

---

## Tech Stack

| Category | Tools |
|---|---|
| **Languages** | Python, Java, C++, R, SQL |
| **ML / AI** | Scikit-learn, TensorFlow, PyTorch, LightGBM, XGBoost, SHAP |
| **LLM / Agents** | LangGraph, Groq API, Llama 3.3 |
| **Data** | Pandas, NumPy, Matplotlib, Plotly |
| **Backend / Web** | FastAPI, Flask, React, REST APIs |
| **Databases** | SQLite, SQL |
| **Tools** | Git, Jupyter, VS Code |

---

## Certifications

- Machine Learning Foundations, SmartBridge × Google

---

## Contact

- LinkedIn: [linkedin.com/in/ruhann-pn](https://linkedin.com/in/ruhann-pn)
- Email: [ruhann0729@gmail.com](mailto:ruhann0729@gmail.com)
