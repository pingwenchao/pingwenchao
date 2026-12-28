<div align="right">
  <a href="./README.md">English</a> &nbsp;·&nbsp;
  <strong>简体中文</strong> &nbsp;·&nbsp;
  <a href="https://pingwenchao.github.io/?lang=zh">个人网站 ↗</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/pingwenchao">LinkedIn ↗</a> &nbsp;·&nbsp;
  <a href="mailto:pingwenchao2003@outlook.com">邮件</a>
</div>

<br />

<div align="center">
  <a href="https://pingwenchao.github.io/?lang=zh">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-zh-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-zh-light.svg" />
      <img alt="平文超 · Ping Wenchao — 后端架构与 AI 工程方向" src="./assets/hero-zh-dark.svg" width="100%" />
    </picture>
  </a>
</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-zh-light.svg" />
    <img alt="核心工程指标与项目成果" src="./assets/metrics-zh-dark.svg" width="100%" />
  </picture>
</div>

<br />

### 关于我

**马来西亚博特拉大学（UPM）**计算机科学专业在读，主攻**高并发后端架构**与 **AI 工程应用**。

- **个人网站**：[pingwenchao.github.io](https://pingwenchao.github.io/?lang=zh)
- **关注方向**：分布式账本与消息队列、多智能体 LLM 编排、混合检索 RAG、大数据分析与跨端应用
- **联系方式**：[LinkedIn](https://www.linkedin.com/in/pingwenchao) · [pingwenchao2003@outlook.com](mailto:pingwenchao2003@outlook.com)

---

### 代表项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/LedgerFlow">LedgerFlow</a> &nbsp;<code>Java 17 · Spring Boot 3</code></h4>
      高并发实时计费与分布式复式记账引擎，采用强一致核心链路 + Redis Lua / Kafka KRaft 热点微计费双路径架构。<br /><br />
      <strong>核心指标：</strong> <code>8,023 TPS</code> · <code>P99 38.14 ms</code>（k6 200-VU）· <code>84/84</code> Testcontainers 并发/混沌测试通过 · Prometheus/Grafana 监控。
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/HirePilot">HirePilot</a> &nbsp;<code>Python · Next.js 15</code></h4>
      全栈多智能体技术简历筛选与反注水平台，基于 LangGraph 四节点状态机与代码级真实性核验。<br /><br />
      <strong>核心指标：</strong> 混合检索 RAG（BM25 + <code>pgvector</code> HNSW + RRF）· Redis Streams（<code>XAUTOCLAIM</code>/DLQ）· SSRF 加固 GitHub MCP · <code>183</code> 项测试 · <a href="https://hire-pilot-coral.vercel.app">在线演示 ↗</a>。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/deai">DeAI</a> &nbsp;<code>Python · v3.0.0</code></h4>
      面向 Claude Code、Codex、Cursor、Antigravity 的中英双语降 AI 率与自然文风重构 Skill。<br /><br />
      <strong>核心指标：</strong> 零第三方依赖工具链 · Fast-DetectGPT 曲率与逐句热点热力图 · Best-of-N 精炼器 · 无损 <code>.docx</code> 修订模式回填与 LaTeX AST 锁定。
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/doraemon-ai">Doraemon AI</a> &nbsp;<code>Python · v1.0.0</code></h4>
      前后端与硬件解耦的自研 AI 哆啦A梦桌宠伴侣，内置流式语音、长期记忆、情绪状态机与 MCP 道具系统。<br /><br />
      <strong>核心指标：</strong> SenseVoice/VAD + 低延迟流式 TTS · 离线唤醒词 · 语义记忆与每日观察日记 · SVG/3D/Live2D 桌面悬浮窗 · 树莓派/ESP32 协议。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/Group2_SpendWise">SpendWise</a> &nbsp;<code>Flutter · Dart · v3.0.2</code></h4>
      离线优先的学生个人财务与小票追踪应用，基于 SQLite 本地存储、Firebase 云同步与自动化 APK 发布流水线。<br /><br />
      <strong>核心指标：</strong> 8 国汇率换算 · Gemini 2.5 Flash AI 顾问与小票自动填充 · 家庭群组 AA 账单同步 · Mint Aura v3 界面 · <a href="https://github.com/pingwenchao/Group2_SpendWise/releases/tag/v3.0.2">v3.0.2 发布 ↗</a>。
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/pingwenchao/CCS4406_Group_Project_Tmall">天猫双十一复购预测湖仓系统</a> &nbsp;<code>PySpark · MongoDB</code></h4>
      端到端大数据湖仓与复购预测管道，配套云端 BI 看板。<br /><br />
      <strong>核心指标：</strong> <code>54.93M</code> 事件日志 Medallion Parquet 湖仓 · <code>26 万 × 36</code> 黄金特征矩阵 · Spark 3.5 MLlib + MongoDB 7.0 · <a href="https://ccs4406groupprojecttmall-vw59rpxdchtafvhtrftavg.streamlit.app/">在线看板 ↗</a>。
    </td>
  </tr>
</table>

<details>
  <summary><strong>更多项目与工具</strong></summary>
  <br />

| 仓库 | 技术栈 | 简介 |
| --- | --- | --- |
| [CCS4600-Mini-Project-Group7-LFB](https://github.com/228163-Leo/CCS4600-Mini-Project-Group7-LFB) | Python · Jupyter | 伦敦消防局（LFB）6 分钟 SLA 违约预测与需求预测小组项目，负责 Ch 6 基准建模、数据泄露/SMOTE 消融与 IF-THEN 规则挖掘（[PR #21](https://github.com/228163-Leo/CCS4600-Mini-Project-Group7-LFB/pull/21)） |
| [hire-candidate-grabber](https://github.com/pingwenchao/hire-candidate-grabber) | JavaScript | 飞书招聘候选人一键采集油猴脚本，将 100 名候选人录入耗时从 30 分钟缩至 1–2 分钟 |
| [CCS4600-Klang-Valley-Transit-Analytics](https://github.com/pingwenchao/CCS4600-Klang-Valley-Transit-Analytics) | Python · Jupyter | 马来西亚巴生谷公共交通客流分析与 6 个月需求预测（Rapid KL + Open-Meteo） |
| [CCS4202_GroupProject_ApexAlgorithms-DroneRescue](https://github.com/pingwenchao/CCS4202_GroupProject_ApexAlgorithms-DroneRescue) | Java | 基于 0/1 背包问题的应急无人机救援调度仿真（贪心算法 vs 动态规划） |
| [TaskForce-Project](https://github.com/pingwenchao/TaskForce-Project) | Java · Spring Boot | 基于 Spring Boot 的 Web 任务管理系统 |

</details>

---

### 技术栈

| 领域 | 核心技术 |
| --- | --- |
| **编程语言** | Java (17+), Python (3.12), TypeScript / JavaScript, Dart, SQL |
| **后端与分布式** | Spring Boot 3, FastAPI, MySQL 8, PostgreSQL (`pgvector`), Redis (Lua / Streams), Apache Kafka (KRaft), Docker, Testcontainers, k6 |
| **AI 与智能体系统** | LangGraph, 混合检索 RAG (BM25 + HNSW + RRF), Model Context Protocol (MCP), Gemini / DeepSeek / OpenAI API, SenseVoice, Spark MLlib |
| **前端、移动与数据** | Next.js 15, Flutter & SQLite, Firebase (Auth / Firestore), Electron, PySpark, MongoDB, Streamlit, GitHub Actions CI/CD |

---

<div align="center">
  <sub>
    <a href="https://pingwenchao.github.io/?lang=zh">pingwenchao.github.io</a> &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/pingwenchao">LinkedIn</a> &nbsp;·&nbsp;
    <a href="mailto:pingwenchao2003@outlook.com">pingwenchao2003@outlook.com</a>
  </sub>
</div>
