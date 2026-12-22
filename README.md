<div align="center">

<img src="assets/banner.svg" alt="Raghuvendra Kumar — AI Systems &amp; Backend Engineer" width="100%"/>

<br/><br/>

<a href="https://raghuvendra34.github.io/Resume.pdf"><img src="https://img.shields.io/badge/Resume-Download_PDF-3fb950?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Resume"/></a>
<a href="https://www.linkedin.com/in/raghuvendra-kumar-76919128a/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:raghuvendrakumar34@gmail.com"><img src="https://img.shields.io/badge/Email-Hire_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://raghuvendra34.github.io"><img src="https://img.shields.io/badge/Portfolio-3D_World-58a6ff?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
<a href="https://dev.to/raghuvendra34"><img src="https://img.shields.io/badge/Dev.to-Tech_Writing-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to"/></a>
<img src="https://komarev.com/ghpvc/?username=raghuvendra34&label=VIEWS&color=30363d&style=for-the-badge" alt="Profile views"/>

</div>

<br/>

<img src="assets/engineering-proof.svg" alt="Verified engineering proof: FastMCP #7547 merged PR plus 3 open AI OSS PRs, 11/11 concurrency pytest tests, 0.47 to 0.58 recall after SMOTE leakage fix, 373+ DSA and SQL problems solved" width="100%"/>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎯 For Recruiters &amp; Hiring Managers · `6-Second Role-Fit Guide`

> Skip scrolling through repos—jump straight to the proof that matches your open role.

| Hiring For | Why Shortlist | Jump Straight To |
|---|---|---|
| 🤖 **AI / GenAI Engineer** | Merged PR in **FastMCP** (`#7547`) + open PRs in **LlamaIndex**, **llama-agents**, **Instructor**; production **LangGraph** &amp; dual-transport **MCP** | [FastMCP #7547](https://github.com/PrefectHQ/fastmcp/pull/7547) · [KapturePulse](https://github.com/raghuvendra34/KapturePulse) · [OncoGuide AI (Live)](https://oncoguide-ai-fuwyaukyjwcpogxtdzeb6t.streamlit.app) · [Nexora](https://github.com/raghuvendra34/Nexora-Study-Monitor) |
| ⚙️ **Backend / SDE** | Double-entry ACID ledger, **2-layer idempotency**, Redis Streams + DLQ, **11 pytest concurrency tests**, TDD REST APIs | [SentinelPay (Live)](https://sentinelpay-eosin.vercel.app) · [Evently TDD (Live)](https://event-ticket-booking-tdd.vercel.app) · [FinPrint](https://github.com/raghuvendra34/Finprint) |
| 📊 **Data / ML Engineer** | Audits own models for leakage (**0.47 → 0.58 recall**), **Credit Risk** scorecard (SHAP + PSI drift), **68 SQL queries** on 100K+ orders | [Churn Pipeline (Live)](https://customer-churn-prediction-2ydsrssrvaql6dqkexoj98.streamlit.app) · [Credit Risk](https://github.com/raghuvendra34/Credit-Risk-Intelligence-System) · [Olist SQL](https://github.com/raghuvendra34/Olist-ecommerce-analytics) |

<details>
<summary><b>💬 Quick Interview Guide — 3 Engineering Decisions Worth Asking Me About</b></summary>

<br/>

1. **"How do you prevent race conditions &amp; double-spends in payment APIs?"** → In [sentinelpay](https://github.com/raghuvendra34/sentinelpay), I combined `BIGINT` cents, sorted `SELECT ... FOR UPDATE` row locks, and two-layer idempotency—verified by **11 pytest tests** simulating 5-way concurrent requests.
2. **"Why shouldn't an LLM do financial math?"** → In both [sentinelpay](https://github.com/raghuvendra34/sentinelpay) and [FinPrint](https://github.com/raghuvendra34/Finprint), LLMs only parse/classify unstructured input while **deterministic policy rules** and exact arithmetic (`BIGINT` / Java `BigDecimal`) make every numeric decision.
3. **"Tell me about a bug you caught in your own ML work."** → In [Customer Churn Prediction](https://github.com/raghuvendra34/Customer-Churn-Prediction), I spotted SMOTE data leakage happening before cross-validation, isolated resampling inside CV folds, and re-ran the pipeline honestly (**recall 0.47 → 0.58**).

</details>

> **Availability:** Final-year **B.Tech AI &amp; ML ('27)** at VIT Bhopal (CGPA **7.53**) · **Open to full-time roles** (remote or relocation) · Email [raghuvendrakumar34@gmail.com](mailto:raghuvendrakumar34@gmail.com) with a JD or quick call link.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🤝 Open-Source Contributions

| Repository | Status | What I Shipped | PR |
|---|---|---|---|
| **[PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp)** | ![Merged](https://img.shields.io/badge/MERGED-8957e5?style=flat-square&logo=github) | Reused `_union_branches(schema)` in `format_tool_signature` so Pydantic discriminated `oneOf` unions render their branches instead of `any` in `fastmcp list` (with unit tests, fixes `#7528`). | [`#7547`](https://github.com/PrefectHQ/fastmcp/pull/7547) |
| **[run-llama/llama-agents](https://github.com/run-llama/llama-agents)** | ![Open](https://img.shields.io/badge/OPEN-3fb950?style=flat-square&logo=github) | Reset `elapsed_alive` when starting a new workflow run on a reused context. | [`#983`](https://github.com/run-llama/llama-agents/pull/983) |
| **[567-labs/instructor](https://github.com/567-labs/instructor)** | ![Open](https://img.shields.io/badge/OPEN-3fb950?style=flat-square&logo=github) | Emit error hooks on `IncompleteOutputException` during retries. | [`#3259`](https://github.com/567-labs/instructor/pull/3259) |
| **[run-llama/llama_index](https://github.com/run-llama/llama_index)** | ![Open](https://img.shields.io/badge/OPEN-3fb950?style=flat-square&logo=github) | Allow current Google sibling releases across 3 integration packages. | [`#25014`](https://github.com/run-llama/llama_index/pull/25014) |

> *Team collaboration: **8 merged PRs** in [FamilyVault](https://github.com/realruneett01/FamilyVault) (Next.js UI, Supabase session token auth, E2E &amp; responsive viewport gates).*

<img src="assets/divider.svg" width="100%" alt=""/>

## 🏗️ Flagship Systems &amp; Projects

<img src="assets/featured-systems.svg" alt="Featured systems grid: FastMCP PR #7547, SentinelPay, KapturePulse AI, OncoGuide AI, Nexora, Churn ML Pipeline" width="100%"/>

<br/>

| # | Project | Core Impact &amp; Engineering Highlights | Stack | Links |
|:-:|---|---|---|---|
| **1** | **[SentinelPay](https://github.com/raghuvendra34/sentinelpay)** | 4-service Dockerized payment platform: double-entry ACID ledger (`BIGINT` cents, sorted `FOR UPDATE` locks), 2-layer idempotency, Redis sliding-window limiter + Streams DLQ, 3-node LangGraph dispute agent with JSONB audit trails. **11 pytest tests** prove 5-way concurrent double-spend safety. | `FastAPI` `PG16` `Redis` `LangGraph` `Docker` | [Live](https://sentinelpay-eosin.vercel.app) · [Code](https://github.com/raghuvendra34/sentinelpay) |
| **2** | **[KapturePulse](https://github.com/raghuvendra34/KapturePulse)** | Operational RAG console with FAISS retrieval, deterministic financial guardrails, exponential backoff for upstream HTTP 504s, and live SLA/latency telemetry. | `FAISS` `LangGraph` `FastAPI` `Gemini` | [Code](https://github.com/raghuvendra34/KapturePulse) |
| **3** | **[OncoGuide AI](https://github.com/raghuvendra34/OncoGuide-AI)** | Clinical-document RAG across **6 report schemas**: auto-classification, **EasyOCR fallback** for scanned PDFs, FAISS semantic search, longitudinal patient timelines. Migrated from Llama 3 to managed Gemini endpoints. | `LangChain` `Gemini` `FAISS` `EasyOCR` | [Live](https://oncoguide-ai-fuwyaukyjwcpogxtdzeb6t.streamlit.app) · [Code](https://github.com/raghuvendra34/OncoGuide-AI) |
| **4** | **[Nexora Study Monitor](https://github.com/raghuvendra34/Nexora-Study-Monitor)** | LangGraph intent-routing assistant spanning a **remote HTTP MCP server** (shared tools) and a **local stdio MCP server** (private SQLite notes). *Privacy by architecture.* | `LangGraph` `MCP` `Gemini` `SQLite` | [Code](https://github.com/raghuvendra34/Nexora-Study-Monitor) |
| **5** | **[Evently (TDD)](https://github.com/raghuvendra34/event-ticket-booking-tdd)** | Full-stack event ticket booking app built as a TDD kata with FastAPI, PostgreSQL REST API, React/TypeScript, Tailwind CSS, and Docker. | `FastAPI` `PostgreSQL` `React` `TS` `Docker` | [Live](https://event-ticket-booking-tdd.vercel.app) · [Code](https://github.com/raghuvendra34/event-ticket-booking-tdd) |
| **6** | **[FinPrint](https://github.com/raghuvendra34/Finprint)** | Pairs Gemini PDF extraction (credit card MITC terms) with deterministic Java `BigDecimal` amortization math to expose debt traps—no LLM arithmetic. | `Java 21` `Spring Boot` `Gemini` | [Code](https://github.com/raghuvendra34/Finprint) · [Write-up](https://dev.to/raghuvendra34) |
| **7** | **[Bond Pricing Engine](https://github.com/raghuvendra34/High-Precision-Bond-Pricing-Engine)** | High-precision fixed-income pricing and analytics web app deployed with exact numeric calculations. | `Finance` `Web App` | [Live](https://high-precision-bond-pricing-engine.vercel.app) · [Code](https://github.com/raghuvendra34/High-Precision-Bond-Pricing-Engine) |
| **8** | **[Credit Risk System](https://github.com/raghuvendra34/Credit-Risk-Intelligence-System)** | End-to-end credit default prediction: XGBoost, LightGBM, logistic regression, 300–850 scorecard, SHAP explainability, PSI drift monitoring &amp; Gradio dashboard. | `XGBoost` `LightGBM` `SHAP` `Gradio` | [Code](https://github.com/raghuvendra34/Credit-Risk-Intelligence-System) |
| **9** | **[Multi-Agent Research](https://github.com/raghuvendra34/Multi-Agent-Research-System)** | 4-agent `StateGraph` (Search · Reader · Writer · Critic) producing source-cited 1,000+ word reports with a bounded Critic QA retry loop (**max 2 cycles**). | `LangGraph` `Llama 3.3 70B` `Tavily` | [Live](https://multi-agent-research-system-cofqqslrvdsoqprsmugb7n.streamlit.app) · [Code](https://github.com/raghuvendra34/Multi-Agent-Research-System) |
| **10** | **[AI Video Assistant](https://github.com/raghuvendra34/AI-Video-Assistant)** | Audio/video upload → chunked Whisper transcription → ChromaDB vector index → conversational RAG Q&amp;A. | `Whisper` `ChromaDB` `Mistral AI` | [Live](https://wavelength-ai-video-assistant.streamlit.app) · [Code](https://github.com/raghuvendra34/AI-Video-Assistant) |
| **11** | **[Olist](https://github.com/raghuvendra34/Olist-ecommerce-analytics) &amp; [AutoNova](https://github.com/raghuvendra34/AutoNova)** | **9-table relational schema** over 100K+ orders, **68 analytical SQL queries** (CTEs, window functions), integrity audit (orphans/dupes/invalid rows), interactive dashboards. | `PostgreSQL` `SQLite` `Pandas` `Plotly` | [Olist](https://github.com/raghuvendra34/Olist-ecommerce-analytics) · [AutoNova](https://github.com/raghuvendra34/AutoNova) |
| **12** | **[Customer Churn ML](https://github.com/raghuvendra34/Customer-Churn-Prediction)** | XGBoost on **7,043 customers** (**78.2% accuracy**). Fixed SMOTE leakage by isolating resampling inside CV folds: **recall 0.47 → 0.58**. | `XGBoost` `scikit-learn` `Streamlit` | [Live](https://customer-churn-prediction-2ydsrssrvaql6dqkexoj98.streamlit.app) · [Code](https://github.com/raghuvendra34/Customer-Churn-Prediction) |
| **13** | **[Plant Disease CNN](https://github.com/raghuvendra34/Plant-Disease-Prediction)** | CNN trained on PlantVillage: **54,305 images, 38 classes, 86.0%** validation accuracy with real-time inference app. | `TensorFlow` `Keras` `OpenCV` | [Code](https://github.com/raghuvendra34/Plant-Disease-Prediction) |

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧰 Technical Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,java,ts,postgres,sqlite,redis,fastapi,docker,tensorflow,sklearn,opencv,pandas,numpy,git,github,aws,linux&perline=9" alt="Tech stack icons"/>

</div>

<br/>

| Domain | Tools &amp; Concepts |
|---|---|
| **GenAI &amp; Agents** | `LangGraph (StateGraph)` `LangChain` `MCP / FastMCP` `Instructor` `RAG` `FAISS` `ChromaDB` `Gemini API` `Mistral AI` `Whisper` `EasyOCR` `Guardrails` |
| **Backend &amp; Systems** | `FastAPI` `Java 21 / Spring Boot` `REST APIs` `Microservices` `Async SQLAlchemy` `Pydantic` `JWT Auth` `Redis Streams` `Idempotency` `ACID Locks` `TDD` |
| **ML &amp; Evaluation** | `scikit-learn` `XGBoost` `LightGBM` `SHAP` `PSI Drift` `TensorFlow` `Keras` `OpenCV` `SMOTE` `Cross-Validation` `Data-Leakage Auditing` |
| **Data &amp; Analytics** | `SQL (CTEs, Window Functions)` `PostgreSQL 16` `SQLite` `Redis` `Pandas` `NumPy` `ETL` `Plotly` · *learning:* `PySpark` `Parquet` |
| **Engineering &amp; Cloud** | `Python` `Java` `TypeScript` `Next.js 14` `React` `Docker Compose` `Git/GitHub` `GitHub Actions` `Pytest` `AWS` `Linux` |

<img src="assets/divider.svg" width="100%" alt=""/>

## 📊 GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=raghuvendra34&show_icons=true&hide_border=true&bg_color=0d1117&title_color=3fb950&icon_color=58a6ff&text_color=c9d1d9&count_private=true" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=raghuvendra34&layout=compact&hide_border=true&bg_color=0d1117&title_color=3fb950&text_color=c9d1d9" alt="Top languages"/>

<br/>

<img src="https://streak-stats.demolab.com?user=raghuvendra34&hide_border=true&background=0d1117&stroke=30363d&ring=3fb950&fire=58a6ff&currStreakLabel=3fb950&sideLabels=c9d1d9&currStreakNum=f0f6fc&sideNums=f0f6fc&dates=7d8590" alt="GitHub contribution streak"/>

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎓 Credentials, Recognition &amp; Writing

| | |
|---|---|
| 🏫 **Education** | **B.Tech, Artificial Intelligence &amp; Machine Learning** — VIT Bhopal (2023–2027) · CGPA **7.53 / 10** |
| 📜 **Certifications** | **Applied Machine Learning in Python** (University of Michigan, Coursera · Nov 2025) · **AWS Cloud Practitioner** (GeeksforGeeks · Oct 2025) |
| 🧩 **Problem Solving** | **373+** DSA &amp; SQL problems on LeetCode (Python, Java) · **200-day** daily streak (Oct 2026) |
| 🏁 **Hackathons &amp; CTFs** | Adobe University Hackathon (Aug 2026) · AI Quest: Beyond the Wrapper, HiDevs (Oct 2026) · HackZero'26 CTF, OWASP VIT Bhopal — Team Runtime Error (Mar 2026) |
| ✍️ **Technical Writing** | [Dev.to](https://dev.to/raghuvendra34): *Designing Idempotent Payment Microservices &amp; Guardrailed LangGraph Dispute Agents* (Nov 2026) · *Why I Built FinPrint: Pairing Gemini Document Extraction with Java BigDecimal to Expose Credit Card Debt Traps* |

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">

### Ready to ship production AI &amp; backend systems with your team.

📧 [raghuvendrakumar34@gmail.com](mailto:raghuvendrakumar34@gmail.com) &nbsp;·&nbsp; 💼 [LinkedIn](https://www.linkedin.com/in/raghuvendra-kumar-76919128a/) &nbsp;·&nbsp; 📄 [Resume (PDF)](https://raghuvendra34.github.io/Resume.pdf) &nbsp;·&nbsp; 🌐 [Portfolio](https://raghuvendra34.github.io)

<sub>Open to full-time roles · Remote or relocation · Bhopal, India (IST)</sub>

</div>
