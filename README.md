## Aditya Karn

<a href="https://github.com/Aditya-Karn234"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=3000&pause=1200&color=8B949E&vCenter=true&width=520&height=30&lines=Backend+systems+%C2%B7+LLM+applications+%C2%B7+Data+pipelines;Building+agentic+RAG+with+LangGraph+and+MCP;Reliability%3A+failure+testing+and+measured+performance" alt="Backend systems, LLM applications, data pipelines" /></a>

Final-year Computer Science student at BIT Mesra (Class of 2027). I work on backend systems, LLM applications and data pipelines, with a focus on reliability: failure testing, measured performance and systems that recover cleanly.

- Author of **PeerPayload**, an open-source peer-to-peer file transfer app (400+ downloads across Windows, Android and Linux)
- Currently building agentic retrieval systems with LangGraph, RAG and MCP
- Research Intern, Dept. of CSE, BIT Mesra (May–Jul 2026): object detection for coal conveyor safety

[Email](mailto:adityakarn2810@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aditya-karn2810/)

---

### Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Aditya-Karn234/Aditya-Karn234/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Aditya-Karn234/Aditya-Karn234/output/github-snake.svg" />
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/Aditya-Karn234/Aditya-Karn234/output/github-snake.svg" />
</picture>

---

### Recent Activity

<!--START_SECTION:activity-->
- `05 Dec 2026` Pushed to [Aditya-Karn234/PeerPayload](https://github.com/Aditya-Karn234/PeerPayload)
- `05 Dec 2026` Opened PR [#12](https://github.com/Aditya-Karn234/PeerPayload/pull/12) in [Aditya-Karn234/PeerPayload](https://github.com/Aditya-Karn234/PeerPayload)
- `05 Dec 2026` Opened PR [#11](https://github.com/Aditya-Karn234/PeerPayload/pull/11) in [Aditya-Karn234/PeerPayload](https://github.com/Aditya-Karn234/PeerPayload)
- `05 Dec 2026` Opened PR [#10](https://github.com/Aditya-Karn234/PeerPayload/pull/10) in [Aditya-Karn234/PeerPayload](https://github.com/Aditya-Karn234/PeerPayload)
- `05 Dec 2026` Opened PR [#9](https://github.com/Aditya-Karn234/PeerPayload/pull/9) in [Aditya-Karn234/PeerPayload](https://github.com/Aditya-Karn234/PeerPayload)
<!--END_SECTION:activity-->

---

### Stack

| | |
|---|---|
| **Languages** | Python, JavaScript, SQL, C++, Bash |
| **Backend** | Node.js, Express.js, FastAPI, REST APIs, Microservices, RabbitMQ, WebSockets |
| **LLM / AI** | LangGraph, RAG, Hybrid Search, MCP, LLM Evaluation |
| **Data / ML** | Pandas, NumPy, scikit-learn, CatBoost, SHAP, YOLO11, Power BI, Tableau |
| **Databases** | PostgreSQL, MySQL, Redis, SQLite, Qdrant, MongoDB |
| **Infra / Tools** | Docker, Linux, Git, AWS, React.js, Next.js, Electron |

---

### Selected Work

**[PeerPayload](https://github.com/Aditya-Karn234/PeerPayload)**: Peer-to-peer file transfer
Windows, Linux and Android clients; 400+ downloads across platforms.

![Stars](https://img.shields.io/github/stars/Aditya-Karn234/PeerPayload?style=flat-square&color=555) ![Downloads](https://img.shields.io/github/downloads/Aditya-Karn234/PeerPayload/total?style=flat-square&color=555) ![Last commit](https://img.shields.io/github/last-commit/Aditya-Karn234/PeerPayload?style=flat-square&color=555)
- C++17 transfer engine over TCP + TLS; file bytes never pass through the server
- Per-chunk SHA-256 verification with resumable transfers from the last verified chunk
- 4-thread sliding-window pipeline: 13–16× higher throughput at 50 ms latency (200 MiB: 201 s → 12.8 s)
- 48-test suite against real binaries, with a fault-injection proxy that drops connections and corrupts bytes

`C++17` `OpenSSL` `Node.js` `PostgreSQL` `Electron` `Android`

**[Financial Research Assistant](https://github.com/Aditya-Karn234/Financial-Research-Assistant)**: Agentic RAG over SEC filings
- Hybrid retrieval (Voyage Finance embeddings + BM25 in Qdrant, with reranking) over 84 filings
- Retrieval on 150 FinanceBench questions improved from 67% to 97%
- LangGraph workflows with question decomposition, evidence grading and grounding-based answer revision
- JWT auth with role-based retrieval filters, prompt-injection screening, and search exposed as an MCP server

`Python` `FastAPI` `LangGraph` `Qdrant` `PostgreSQL` `MCP` `Docker`

**Namma AI**: Traffic intelligence platform for Bengaluru
- CatBoost models trained on 8,171 incidents predict road-closure probability and incident priority
- Per-prediction SHAP explanations; DBSCAN hotspot detection on live incidents
- LLM-generated advisories in regional languages, with WebSocket push and role-based access

`Python` `CatBoost` `SHAP` `FastAPI` `PostgreSQL` `Next.js`

**[Air Altura](https://github.com/Aditya-Karn234/air-altura)**: Microservices airline booking platform
- Search, booking and notification services behind an API gateway, running as Docker containers
- Payment idempotency: concurrent duplicate payments produce exactly one charge
- Request-ID tracing across services and RabbitMQ headers; Bash diagnostic tooling

`Node.js` `Express` `MySQL` `Redis` `RabbitMQ` `Docker`

**[Northwind Business Analytics](https://github.com/Aditya-Karn234/SQL-EDA-Northwind-)**: SQL data cleaning and EDA
- SQL-only analysis of a 609K-row order database ($448M revenue)
- Window-function leaderboards, month-over-month growth, churn- and stockout-risk queries

`SQL` `SQLite`

**[Coal Conveyor Foreign-Object Detection](https://github.com/Aditya-Karn234/Automated-Coal-Conveyor-Material-Detection)**: Research
- Context-aware Copy-Paste augmentation grew rare-class training instances by 1,709%
- YOLO11 ensemble with class-wise Weighted Boxes Fusion: 0.781 mAP50, +42% on the foreign-object class

`Python` `YOLO11` `Computer Vision`

**[StudySync](https://github.com/Aditya-Karn234/StudySync)**: RAG-based learning assistant with vector search

`Node.js` `MongoDB` `RAG`
