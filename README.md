<h1 align="center">Hi, I'm Syed Mohammad Fawaz</h1>

<p align="center">
  Final-year B.Tech CSE (AI/ML) student who builds and ships end-to-end: published browser extensions, data pipelines, dashboards and ML systems.
</p>

<p align="center">
  <a href="https://portfolioupdate-smfawaz24s-projects.vercel.app"><img src="https://img.shields.io/badge/Portfolio-portfolio.f4w4z.dev-181717?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/syed-mohammad-fawaz"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:syedmdfawaz@gmail.com"><img src="https://img.shields.io/badge/Email-syedmdfawaz@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## About

- B.Tech in Computer Science & Engineering (AI/ML specialization) at **SRM Institute of Science and Technology**, graduating **2027** (CGPA **8.69 / 10**)
- Interested in **software engineering, cloud/DevOps, data engineering and applied ML**
- Shipped a **Chrome Web Store extension** used by ~2,000 students on campus
- Languages: English, Hindi, Urdu (fluent) · German (basic)
- **Open to software engineering, cloud and data roles**

---

## Featured Projects

### [Chase Tracker](https://github.com/SMFawaz24/chase-tracker) — IPL Win Probability, Ball by Ball
XGBoost model trained on **122,857 chase deliveries** across all IPL seasons and tested on **16,166 unseen deliveries** from 2025 and 2026: Brier score **0.174** vs 0.248 for a constant guess, log-loss 0.576 vs 0.689. Replay any chase, jump to its turning points, or try your own scenario in the browser, with a FastAPI integration.
`Python` · `XGBoost` · `FastAPI` · `JavaScript`
[Live: chase.f4w4z.dev](https://chase-tracker-static.vercel.app)

### [Cricket Arcade](https://github.com/SMFawaz24/chase-tracker) — LLM-Written, SQL-Verified Trivia
Four IPL trivia games built from the same ball-by-ball data: quick quiz, higher or lower, guess the player and a chase predictor. An LLM proposes the questions, SQL (DuckDB) verifies every fact, and validators reject anything ungrounded or that leaks the answer, so a wrong answer never reaches a player. The question bank is built offline, so there is no runtime LLM cost.
`Python` · `DuckDB` · `LLM pipeline` · `sqlglot` · `JavaScript`
[Play: chase.f4w4z.dev/arcade](https://chase-tracker-static.vercel.app/arcade/)

### [SRM Auto Login](https://github.com/SMFawaz24/srm-auto-login)
Published Chrome extension (Manifest V3) that fills and submits the SRM campus network portal login when the session expires. Credentials stay on-device via the Chrome Storage API, and it serves **~2,000 active users**.
`JavaScript` · `Manifest V3` · `Chrome Storage API` · `Webpack`
[Install from Chrome Web Store](https://chromewebstore.google.com/detail/behkfphgkbobbfocneknileklhkkmfjc)

### [Veriflow](https://github.com/SMFawaz24/veriflow) — CSV Validation, Cleaning & Transformation
Revamped 2.1 version of my Data Scaler project: a CSV pipeline that profiles columns, validates, cleans and transforms data, with a REST API and expiring download links.
`Node.js` · `Express` · `REST APIs` · `HTML/JS`
[Live: veriflow.f4w4z.dev](https://veriflow-rb4h.onrender.com)

### [ATP Analytics](https://github.com/SMFawaz24/atp-analytics) — Player Comparison Dashboard
Interactive dashboard over **65,974 ATP matches (2000–2025)**: head-to-head records, titles by tournament level, surface performance and conditional win rates. Single-file, zero dependencies.
`JavaScript` · `HTML/CSS` · `Data Visualization`
[Live: tennis.f4w4z.dev](https://smfawaz24.github.io/atp-analytics/)

### [IPL Dashboard (2008–2024)](https://github.com/SMFawaz24/IPL-dashboard)
End-to-end analytics project over **1,095 matches and 260,920 deliveries**: a five-notebook Python cleaning/EDA pipeline feeding a 5-page interactive Power BI dashboard.
`Python` · `Pandas` · `Seaborn` · `Power BI`

### Cost-per-Request Kubernetes Autoscaler *(team college project)*
A custom autoscaler that scales a Kubernetes cluster on AWS EC2 by cost per request, provisioned with Terraform. Built with Vedant Vadke and Shreyans Modi.
`Kubernetes` · `Terraform` · `AWS EC2`

### Project Eagle-Eye — AI-Powered Disaster Rescue
Object-detection pipeline using **YOLOv8** to find human survivors in debris from drone footage, with the inference path optimized for low-latency edge processing.
`Python` · `TensorFlow` · `YOLOv8` · `Computer Vision`

### [Cloud Infrastructure Stability Analysis](https://github.com/SMFawaz24/cloud-infrastructure-stability)
Anomaly detection on simulated cloud-performance metrics (Z-score and Isolation Forest), with experiments tracked in MLflow and a Flask dashboard deployed on AWS EC2.
`Python` · `Scikit-learn` · `MLflow` · `Flask` · `AWS EC2`

### [Interchronos](https://github.com/SMFawaz24/interchronos-astronomy-app) — Astronomy Events Explorer
React + TypeScript SPA that consumes the Wikipedia REST API through custom caching hooks, with a keyword classifier that filters historical astronomical events.
`TypeScript` · `React` · `Wikipedia API`

### [ML-Journey](https://github.com/SMFawaz24/ML-Journey)
My ongoing machine learning notes and notebooks, covering NumPy, covariance/correlation, regression, classification and neural networks.
`Python` · `Jupyter`

---

## Tech Stack

| Area | Tools |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) ![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white) ![C](https://img.shields.io/badge/-C-A8B9CC?logo=c&logoColor=black) ![C++](https://img.shields.io/badge/-C++-00599C?logo=cplusplus&logoColor=white) ![SQL](https://img.shields.io/badge/-SQL-4479A1?logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/-Bash-4EAA25?logo=gnubash&logoColor=white) |
| **AI / ML** | XGBoost, TensorFlow, YOLOv8, Computer Vision, Deep Learning, Scikit-learn, MLflow, RAG, Vector Databases |
| **Data** | Pandas, NumPy, Matplotlib, Apache Spark, Java Streams API, Power BI, Jupyter, KNIME |
| **Web** | React, Next.js, Node.js, Express, Redux, REST APIs, Webpack, Chrome Extensions (MV3), Flask, FastAPI |
| **Cloud & DevOps** | AWS (EC2, S3, RDS), Kubernetes, Grafana, Prometheus, Terraform, Docker, Git, GitHub, Linux |
| **Databases** | PostgreSQL, MySQL, MongoDB |
| **Testing & Tools** | Postman, Selenium, TestNG, IntelliJ |

---

## Certifications

- AWS Certified Cloud Practitioner (2026)
- AWS Academy Graduate (2026)
- GitHub Copilot (Microsoft, 2026)
- SAP Generative AI Developer & Business Suite (SAP, 2026)
- Data Analytics Using Python (NPTEL, 2026)
- Introduction to Machine Learning (NPTEL, 2025)
- Networking Basics (Cisco, 2025)

---

## GitHub Stats

<p align="center">
  <img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=SMFawaz24&show_icons=true&theme=radical&hide_border=true" />
  <img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SMFawaz24&layout=compact&theme=radical&hide_border=true" />
</p>

---

## Currently

- Building toward a final-year major project in ML/DL
- Going deeper on cloud (AWS) and data engineering
- Looking for software engineering, cloud and data roles

<p align="center"><i>Always learning, always building.</i></p>
