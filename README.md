# Hi 👋, I'm Ruhann

🎓 Final-year B.Tech student in Computer Science (Data Science) at VIT Chennai, graduating June 2027
🧠 I build applied AI systems: multi-agent workflows and ML fairness tooling. I care most about measuring why models fail, not just whether they work.
🚀 Currently finishing my B.Tech final project on AegisML
📬 Open to Applied AI / ML Engineer and Data Scientist roles

---

## 🚀 Projects

### 🛡️ [AegisML](https://github.com/ruhannpn/AegisML): Governed Multi-Agent AutoML Platform
A 6-node LangGraph workflow with a FastAPI backend that automates model training under governance controls, so every model that ships has passed fairness checks and human approval.

**How it works**
- **Constrained LLM use:** only the Planner Agent (Groq) calls an LLM. The Data Agent uses deterministic keyword-matched functions, so most of the pipeline is reproducible and auditable.
- **Models:** RandomForest, XGBoost and Logistic Regression ensembles.
- **Fairness gates:** automated checks enforce Disparate Impact ≥ 0.80 and Demographic Parity Difference ≤ 0.10 before a model can proceed.
- **Human-in-the-loop:** an interrupt/resume governance gate requires approval, with dropdown-based rejection routing.
- **Crash durability:** SqliteSaver checkpointing lets an interrupted run resume where it stopped.
- **Separate audit trail:** two SQLite stores, `pipeline_state.db` for execution resumption and `audit_log.db` for the governance record, keep the audit log independent of execution state.
- **Bias drift monitoring:** integrates the drift detection work below as a governance layer.

**Stack:** Python · LangGraph · FastAPI · Groq · scikit-learn · XGBoost · SQLite

---

### ⚖️ [Bias Drift Detection System](https://github.com/ruhannpn/bias-drift-detection)
A fairness monitoring framework that detects when a model's behaviour drifts over time and traces the cause.

- **Drift detection suite:** PSI, Kolmogorov-Smirnov test, Mann-Kendall trend test and CUSUM, run on **1.3M+** LendingClub records.
- **Root-cause tracing:** SHAP attributions identify which features are driving the drift.
- **Mitigation:** improved Disparate Impact from **0.71 → 0.97** without retraining the model.

**Stack:** Python · SHAP · scikit-learn · pandas

---

## 🔧 Tech Stack

- 💻 **Languages:** Python, Java, C++, R, SQL
- 🤖 **ML / AI:** Scikit-learn, TensorFlow, PyTorch, LightGBM, XGBoost, SHAP
- 🧩 **LLM / Agents:** LangGraph, Groq API, Llama 3.3
- 📊 **Data:** Pandas, NumPy, Matplotlib, Plotly
- 🌐 **Backend / Web:** FastAPI, Flask, React, REST APIs
- 🛢️ **Databases:** SQLite, SQL
- 🛠️ **Tools:** Git, Jupyter, VS Code

---

## 📜 Certifications

- 🏅 Machine Learning Foundations: SmartBridge × Google

---

## 📫 Connect with Me

- 💼 LinkedIn: [linkedin.com/in/ruhann-pn](https://linkedin.com/in/ruhann-pn)
- 📧 Email: ruhann0729@gmail.com
