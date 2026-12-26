<div align="right">
  <strong>English</strong> &nbsp;·&nbsp;
  <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp;
  <a href="https://pingwenchao.github.io">Portfolio Website ↗</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/pingwenchao">LinkedIn ↗</a> &nbsp;·&nbsp;
  <a href="mailto:pingwenchao2003@outlook.com">Email</a>
</div>

<br />

<div align="center">
  <a href="https://pingwenchao.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-en-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-en-light.svg" />
      <img alt="Ping Wenchao — Backend Systems & AI Engineering" src="./assets/hero-en-dark.svg" width="100%" />
    </picture>
  </a>
</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-en-light.svg" />
    <img alt="Engineering Highlights & Benchmarks" src="./assets/metrics-en-dark.svg" width="100%" />
  </picture>
</div>

<br />

### About

Computer Science undergraduate at **Universiti Putra Malaysia (UPM)** focusing on **high-concurrency backend systems** and **production AI engineering**. I care about strong consistency under load, verifiable AI workflows, clean software architecture, and shipping end-to-end systems with reproducible benchmarks.

- **Interactive Portfolio**: [pingwenchao.github.io](https://pingwenchao.github.io) *(Bilingual EN / 中文 · Dark & Light Mode)*
- **Core Interests**: Distributed ledgers & messaging, Multi-agent LLM orchestration, Hybrid RAG, Applied ML & Mobile Systems
- **Connect**: [LinkedIn](https://www.linkedin.com/in/pingwenchao) · [pingwenchao2003@outlook.com](mailto:pingwenchao2003@outlook.com)

---

### Selected Engineering Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/LedgerFlow">LedgerFlow</a> &nbsp;<code>Java 17 · Spring Boot 3</code></h4>
      High-concurrency real-time billing &amp; distributed double-entry ledger engine with dual-path architecture (Strong-Consistency Core + Redis Lua / Kafka KRaft Micro-Billing).<br /><br />
      <strong>Highlights:</strong> <code>8,023 TPS</code> · <code>P99 38.14 ms</code> (k6 200-VU) · <code>84/84</code> Testcontainers race &amp; chaos tests · Prometheus/Grafana observability.
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/HirePilot">HirePilot</a> &nbsp;<code>Python · Next.js 15</code></h4>
      Full-stack multi-agent technical resume screening &amp; anti-inflation platform with LangGraph 4-node orchestration and code-level verification.<br /><br />
      <strong>Highlights:</strong> Hybrid RAG (BM25 + <code>pgvector</code> HNSW + RRF) · Redis Streams (<code>XAUTOCLAIM</code>/DLQ) · SSRF-hardened GitHub MCP · Online Eval A/B Arena · <code>183</code> tests.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/deai">DeAI</a> &nbsp;<code>Python · v3.0.0</code></h4>
      Bilingual (EN/ZH) Agent Skill for Claude Code, Codex, Cursor &amp; Antigravity to remove AI writing patterns while preserving factual fidelity.<br /><br />
      <strong>Highlights:</strong> Zero third-party dependencies · Fast-DetectGPT curvature &amp; perplexity heatmap · Best-of-N refiner · Lossless <code>.docx</code> Track Changes &amp; LaTeX AST lock.
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/doraemon-ai">Doraemon AI</a> &nbsp;<code>Python · Electron · WebSocket</code></h4>
      Decoupled AI desktop companion built from scratch — streaming voice, persistent memory, emotion state machine, and extensible MCP tools.<br /><br />
      <strong>Highlights:</strong> SenseVoice/VAD + streaming TTS · Offline wake word · Semantic memory &amp; daily diary · SVG/3D/Live2D avatar engine · Raspberry Pi / ESP32 hardware protocol.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/Group2_SpendWise">SpendWise</a> &nbsp;<code>Flutter · Dart · v3.0.0</code></h4>
      Offline-first student finance &amp; receipt tracker with SQLite local persistence, Firebase cloud sync, and automated Release APK CI/CD.<br /><br />
      <strong>Highlights:</strong> 8-currency FX · Gemini 2.5 Flash AI advisor &amp; receipt auto-fill · Family Groups AA bill sync · Mint Aura v3 UI · Full EN/ZH i18n.
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/CCS4406_Group_Project_Tmall">Tmall Repeat-Buyer Lakehouse</a> &nbsp;<code>PySpark · MongoDB</code></h4>
      End-to-end Big Data pipeline predicting post-Double-11 repeat purchases with a live cloud BI dashboard.<br /><br />
      <strong>Highlights:</strong> <code>54.93M</code> events Medallion Parquet Lake · <code>260k × 36</code> Gold feature matrix · Spark 3.5 MLlib + MongoDB 7.0 · <a href="https://ccs4406groupprojecttmall-vw59rpxdchtafvhtrftavg.streamlit.app/">Live Streamlit Dashboard ↗</a>.
    </td>
  </tr>
</table>

<details>
  <summary><strong>More Projects &amp; Tools</strong></summary>
  <br />

| Repository | Stack | Summary |
| --- | --- | --- |
| [hire-candidate-grabber](https://github.com/pingwenchao/hire-candidate-grabber) | JavaScript | Tampermonkey automation script for Feishu Hire — cuts 100-candidate logging from ~30 min to 1–2 min with JSON/CSV export |
| [CCS4600-Klang-Valley-Transit-Analytics](https://github.com/pingwenchao/CCS4600-Klang-Valley-Transit-Analytics) | Python · Jupyter | Klang Valley public transport ridership analytics & 6-month demand projection (Rapid KL + Open-Meteo) |
| [CCS4202_GroupProject_ApexAlgorithms-DroneRescue](https://github.com/pingwenchao/CCS4202_GroupProject_ApexAlgorithms-DroneRescue) | Java | 0/1 Knapsack simulation for emergency drone rescue scheduling comparing Greedy vs. Dynamic Programming |
| [TaskForce-Project](https://github.com/pingwenchao/TaskForce-Project) | Java · Spring Boot | Web-based task management application built with Spring Boot |

</details>

---

### Engineering Stack

| Domain | Technologies |
| --- | --- |
| **Languages** | Java (17+), Python (3.12), TypeScript / JavaScript, Dart, SQL |
| **Backend & Distributed** | Spring Boot 3, FastAPI, MySQL 8, PostgreSQL (`pgvector`), Redis (Lua / Streams), Apache Kafka (KRaft), Docker, Testcontainers, k6 |
| **AI & Agent Systems** | LangGraph, Hybrid RAG (BM25 + HNSW + RRF), Model Context Protocol (MCP), Gemini / DeepSeek / OpenAI APIs, SenseVoice, Spark MLlib |
| **Frontend, Mobile & Data** | Next.js 15, Flutter & SQLite, Firebase (Auth / Firestore), Electron, PySpark, MongoDB, Streamlit, GitHub Actions CI/CD |

---

<div align="center">
  <sub>
    Built for clarity and speed · View the interactive bilingual portfolio at
    <a href="https://pingwenchao.github.io"><strong>pingwenchao.github.io</strong></a>
  </sub>
</div>
