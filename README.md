<div align="center">

<img src="assets/banner.svg" alt="Raghuvendra Kumar — AI/ML Engineer & Data Scientist" width="100%"/>

<a href="https://raghuvendra34.github.io"><img src="https://readme-typing-svg.demolab.com?font=Courier+New&weight=700&size=22&duration=2800&pause=900&color=55FF55&center=true&vCenter=true&width=760&lines=%3E+I+build+ML+%26+GenAI+systems+that+ship;%3E+RAG+%C2%B7+LangGraph+agents+%C2%B7+FastAPI+microservices;%3E+ACID+ledgers+%C2%B7+idempotent+APIs+%C2%B7+honest+ML;%3E+Final-year+B.Tech+AI%26ML+%40+VIT+Bhopal;%3E+Open+to+full-time+AI%2FML+%C2%B7+Data+Science+%C2%B7+SDE+roles" alt="typing intro"/></a>

<br/>

<a href="https://raghuvendra34.github.io"><img src="https://img.shields.io/badge/%E2%9B%8F%EF%B8%8F_ENTER_MY_3D_WORLD-Portfolio-5fb04a?style=for-the-badge&labelColor=0b0b12"/></a>
<a href="https://www.linkedin.com/in/raghuvendra-kumar-76919128a/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:raghuvendrakumar34@gmail.com"><img src="https://img.shields.io/badge/Gmail-Hire_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://raghuvendra34.github.io/Resume.pdf"><img src="https://img.shields.io/badge/Resume-Download_PDF-ffaa00?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"/></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=raghuvendra34&label=PROFILE+VIEWS&color=5fb04a&style=for-the-badge" alt="views"/>

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🏆 Advancement Made! &nbsp;`About Me`

```text
$ whoami
raghuvendra_kumar :: AI/ML + backend engineer :: B.Tech AI & ML '27 :: VIT Bhopal (CGPA 7.53)

$ cat /etc/mission
take AI from idea -> live, deployed application. honest evaluation, fault-tolerant backends, no demo-ware.

$ status --now
● available for full-time roles   (AI/ML · Data Science · SDE | Bhopal · remote · relocation)
```

Final-year **AI & ML** student who builds **end-to-end systems**: data pipelines, model training, **RAG**, **multi-agent workflows (LangGraph)**, and **fault-tolerant backends** (FastAPI, PostgreSQL, Redis). I audit my own models: I found and fixed a SMOTE data-leakage bug in my churn model and re-ran the whole pipeline honestly.

<table>
<tr>
<td align="center" width="20%"><h3>🔥 373+</h3><sub>DSA &amp; SQL problems solved<br/>200-day LeetCode streak</sub></td>
<td align="center" width="20%"><h3>📈 0.47 → 0.58</h3><sub>churn recall after fixing<br/>SMOTE leakage</sub></td>
<td align="center" width="20%"><h3>🗃️ 68</h3><sub>analytical SQL queries<br/>over 100K+ orders</sub></td>
<td align="center" width="20%"><h3>🧪 11</h3><sub>pytest tests proving<br/>double-spend safety</sub></td>
<td align="center" width="20%"><h3>🚀 9</h3><sub>featured projects<br/>live demos included</sub></td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎒 Hotbar &nbsp;`Featured Projects`

<div align="center">
<img src="assets/hotbar.svg" alt="Project hotbar: SentinelPay, KapturePulse, OncoGuide, Nexora, Research, Video AI, Olist SQL, Churn, Plant CNN" width="760"/>
</div>

<br/>

| # | Project | What it does | Stack | Try it |
|:-:|---|---|---|---|
| **1** | 💳 **[SentinelPay](https://github.com/raghuvendra34/SentinelPay)** | 4-service Dockerized payment platform: **double-entry ACID ledger** (BIGINT cents, sorted `FOR UPDATE` row locks), **two-layer idempotency**, Redis sliding-window rate limiter, Redis Streams with 3x backoff + **DLQ**, and a 3-node LangGraph **risk-scored dispute workflow** with deterministic policy rules and JSONB audit trails. **11 pytest tests** prove 5-way concurrent double-spend safety. | `FastAPI` `PostgreSQL 16` `Redis Streams` `LangGraph` `Next.js 14` `Docker` | [Code](https://github.com/raghuvendra34/SentinelPay) · Dev.to blog |
| **2** | 📡 **[KapturePulse AI](https://github.com/raghuvendra34/KapturePulse-AI)** | RAG &amp; operational analytics console: FAISS retrieval with **deterministic financial guardrails**, exponential-backoff recovery for upstream HTTP 504s, live SLA/latency telemetry dashboards. | `FAISS` `LangGraph` `FastAPI` `Gemini` `Streamlit` | [Code](https://github.com/raghuvendra34/KapturePulse-AI) |
| **3** | 🎗️ **[OncoGuide AI](https://github.com/raghuvendra34/OncoGuide-AI)** | Clinical-document RAG across **6 report schemas**: auto-classification, **EasyOCR fallback** for scanned PDFs, FAISS semantic search, longitudinal patient timelines. Migrated inference from Llama 3 to managed Gemini endpoints. | `LangChain` `Gemini` `FAISS` `EasyOCR` `PyMuPDF` | [Live app](https://oncoguide-ai-fuwyaukyjwcpogxtdzeb6t.streamlit.app) |
| **4** | 🤖 **[Nexora](https://github.com/raghuvendra34/nexora)** | LangGraph intent-routing assistant over a **remote HTTP MCP server** (shared resources) and a **local stdio MCP server** (private notes in SQLite). *Privacy by architecture.* | `LangGraph` `MCP` `Gemini` `SQLite` | [Code](https://github.com/raghuvendra34/nexora) |
| **5** | 🧠 **[Multi-Agent Research System](https://github.com/raghuvendra34/Multi-Agent-Research-System)** | 4 agents (Search · Reader · Writer · Critic) on a real `StateGraph` producing source-cited 1,000+ word reports. Automated Critic QA gate routes weak drafts back to the Writer (capped at **2 bounded cycles**). | `LangGraph` `Llama 3.3 70B` `Tavily` `Streamlit` | [Live demo](https://multi-agent-research-system-cofqqslrvdsoqprsmugb7n.streamlit.app) |
| **6** | 🎬 **[AI Video Assistant](https://github.com/raghuvendra34/AI-Video-Assistant)** | Upload audio/video → chunked Whisper transcription → ChromaDB → chat with the content via RAG. | `Whisper` `ChromaDB` `Mistral AI` | [Live demo](https://wavelength-ai-video-assistant.streamlit.app) |
| **7** | 🗃️ **[Olist &amp; AutoNova SQL Analytics](https://github.com/raghuvendra34/Olist-AutoNova-SQL-Analytics)** | **9-table relational schema** over 100K+ e-commerce orders, **68 analytical SQL queries** (CTEs, window functions, joins), data-integrity audit (orphans, duplicates, invalid values), 5-page interactive dashboard. | `PostgreSQL` `SQLite` `Pandas` `Plotly` `Streamlit` | [Code](https://github.com/raghuvendra34/Olist-AutoNova-SQL-Analytics) |
| **8** | 📉 **[Customer Churn Prediction](https://github.com/raghuvendra34/Customer-Churn-Prediction)** | XGBoost pipeline on **7,043 customers**, **78.2% accuracy**. Fixed SMOTE leakage by isolating resampling inside CV folds: **recall 0.47 → 0.58**. | `XGBoost` `scikit-learn` `Streamlit` | [Live demo](https://customer-churn-prediction-2ydsrssrvaql6dqkexoj98.streamlit.app) |
| **9** | 🌿 **[Plant Disease CNN](https://github.com/raghuvendra34/Plant-Disease-Prediction)** | CNN on PlantVillage: **54,305 images, 38 classes, 86.0%** validation accuracy, real-time inference app. | `TensorFlow` `Keras` `OpenCV` | [Code](https://github.com/raghuvendra34/Plant-Disease-Prediction) |

> 💬 *Also: **FamilyVault**, a team product where I shipped PR-reviewed Next.js &amp; TypeScript modules.*

<img src="assets/divider.svg" width="100%" alt=""/>

## ⚒️ Inventory &nbsp;`Tech Stack`

<div align="center">

<img src="https://skillicons.dev/icons?i=python,java,ts,postgres,sqlite,redis,fastapi,docker,tensorflow,sklearn,opencv,pandas,numpy,git,github,aws,linux&perline=9" alt="tech stack icons"/>

</div>

<br/>

| | |
|---|---|
| 🧠 **GenAI &amp; Agents** | `LangGraph (StateGraph)` `LangChain` `MCP` `RAG` `FAISS` `ChromaDB` `Gemini API` `Mistral AI` `Sarvam` `Whisper` `OCR` `Guardrails` `Structured Outputs` |
| 📊 **ML &amp; Evaluation** | `scikit-learn` `XGBoost` `TensorFlow` `Keras` `OpenCV` `SMOTE` `Cross-Validation` `Data-Leakage Auditing` `Feature Engineering` |
| 🗄️ **Data** | `SQL (CTEs, Window Functions, Joins)` `PostgreSQL 16` `SQLite` `Redis` `Pandas` `NumPy` `ETL` `Plotly` `EDA` · *learning:* `PySpark` `Parquet` |
| ⚙️ **Backend** | `FastAPI` `REST APIs` `Microservices` `Async SQLAlchemy` `Pydantic` `JWT Auth` `Redis Streams` `Idempotent APIs` |
| 🚢 **Engineering &amp; Cloud** | `Python` `Java` `TypeScript` `Next.js 14` `React` `Docker Compose` `Git/GitHub` `GitHub Actions (CI/CD)` `Pytest` `AWS` `Linux` |

<img src="assets/divider.svg" width="100%" alt=""/>

## 📊 Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=raghuvendra34&show_icons=true&hide_border=true&bg_color=0b0b12&title_color=55ff55&icon_color=ffaa00&text_color=e6e6e6&count_private=true" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=raghuvendra34&layout=compact&hide_border=true&bg_color=0b0b12&title_color=55ff55&text_color=e6e6e6" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=raghuvendra34&hide_border=true&background=0b0b12&stroke=5fb04a&ring=55ff55&fire=ffaa00&currStreakLabel=55ff55&sideLabels=e6e6e6&currStreakNum=ffffff&sideNums=ffffff&dates=888888" alt="streak"/>

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎓 Quest Log &nbsp;`Education & Achievements`

| | |
|---|---|
| 🏫 **Education** | **B.Tech, Artificial Intelligence & Machine Learning**: VIT Bhopal, 2023–2027 · CGPA **7.53 / 10** |
| 📜 **Certifications** | **Applied Machine Learning in Python**: University of Michigan (Coursera), Nov 2025 · **AWS Cloud Practitioner**: GeeksforGeeks, Oct 2025 |
| 🧩 **Problem solving** | **373+** DSA &amp; SQL problems on LeetCode (Python, Java) · **200-day** daily streak (Oct 2026) |
| 🏁 **Hackathons &amp; CTFs** | Adobe University Hackathon (Aug 2026) · AI Quest: Beyond the Wrapper, HiDevs (Oct 2026) · HackZero'26 CTF, OWASP VIT Bhopal, Team Runtime Error (Mar 2026) |
| ✍️ **Writing** | Dev.to: *Designing Idempotent Payment Microservices &amp; Guardrailed LangGraph Dispute Agents* (Nov 2026) |

<img src="assets/divider.svg" width="100%" alt=""/>

## 📬 Contact

<div align="center">

**Final-year B.Tech (AI & ML), VIT Bhopal · open to full-time AI/ML Engineer, Data Scientist & SDE roles**

📧 [raghuvendrakumar34@gmail.com](mailto:raghuvendrakumar34@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/raghuvendra-kumar-76919128a/) · 🌐 [Portfolio](https://raghuvendra34.github.io) · 📍 Bhopal, India

<sub>⛏️ *Thanks for visiting. Press **Hire** to continue.*</sub>

</div>
