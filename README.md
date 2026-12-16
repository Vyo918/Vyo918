<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&pause=1200&color=38BDF8&center=true&vCenter=true&width=640&lines=Hi%2C+I'm+Elvio+%F0%9F%91%8B;Backend+engineer+%40+Onework%2C+Taipei;IoT+data+in%2C+dashboards+out;Local+LLMs+that+quote+their+sources" alt="Hi, I'm Elvio. Backend engineer at Onework, Taipei." />

<a href="https://www.linkedin.com/in/elvio-jonathan/"><img src="https://img.shields.io/badge/LinkedIn-elvio--jonathan-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<img src="https://img.shields.io/badge/based_in-Taipei%2C_Taiwan-111827?style=flat" alt="Based in Taipei, Taiwan" />
<a href="https://www.mdpi.com/2673-4591/120/1/15"><img src="https://img.shields.io/badge/ICKII_2025-Best_Conference_Paper-F59E0B?style=flat" alt="ICKII 2025 Best Conference Paper" /></a>

</div>

```yaml
whoami:
  name: Elvio Jonathan
  role: Backend engineer @ Onework (since Aug 2026)
  builds: data-ingestion and monitoring services for smart buildings and data centers
  also: applied-AI tools for search and document Q&A
  workflow: I write the spec and acceptance checks, AI coding agents (Claude Code, Codex) write code, I review, merge and verify
  speaks: [English, Bahasa Indonesia, Mandarin (conversational)]
```

## 🛰️ At work: sensors in, dashboards out

```mermaid
flowchart LR
    dev[Sensors and vendor systems] -->|webhooks · polling · Modbus TCP| ing[Ingestion services<br/>Java · Spring Boot]
    ing --> ts[(InfluxDB)]
    ing --> pg[(PostgreSQL)]
    ts --> api[Monitoring APIs<br/>water · HVAC · security · energy · elevators]
    pg --> api
    api --> dash[Dashboards]
    ing --> ops[Alarms · audit log · command verification]
```

| | |
|---|---|
| ⚡ **Monitoring APIs** | REST endpoints with bearer auth and Swagger/OpenAPI docs, backed by PostgreSQL and InfluxDB (Flux) |
| 🔌 **IoT ingestion** | webhook, polling and Modbus TCP collectors; parallel per-site polling with batched time-series writes; alarm trigger/clear lifecycle |
| 🧾 **Operations** | operator audit log, device command log with verification, communication checks with rollups, on-demand CCTV streams (MediaMTX), EV-charger sessions |
| 🗄️ **Data migrations** | one-transaction Flyway migration realigning thousands of equipment and tens of thousands of point records, with a backup as the rollback path |

## 🧠 Applied AI: answers with receipts

```mermaid
flowchart LR
    scan[Scanned drawing] --> ocr[OCR] --> chunk[Layout-aware chunks] --> ret[Hybrid retrieval<br/>BM25 + embeddings + reranker] --> llm[Local LLM] --> ans[Answer + boxed evidence crops]
```

- **Document Q&A over scanned drawings**: the model must quote the sheet, and every answer comes with a crop showing where it came from. Runs offline in one Docker image; OCR engines were compared against hand-read ground truth.
- **Image search**: rank fusion (RRF), a BM25 lexical lane and a live weight-tuning page for an on-prem image search system.

## 🛠️ After hours

<details>
<summary>👕 <b>Self-hosted wardrobe manager</b> · FastAPI · React PWA · Docker</summary>
<br/>
Photograph garments, build outfits, get weather-aware suggestions. FastAPI + SQLite API, a React PWA installable on Android and iOS, a background worker for image processing and push notifications. Docker Compose, served through Tailscale Funnel, covered by an end-to-end test suite.
</details>

<details>
<summary>🖥️ <b>Local-first developer workstation</b> · Rust · Tauri 2 · Svelte 5</summary>
<br/>
One Rust daemon behind a desktop app: native terminals, git worktrees, HTTP and database tools, an in-process SSH/SFTP engine with tunnels. Nothing runs until you start it. In active development.
</details>

<details>
<summary>💸 <b>Telegram finance bot</b> · records, transfers, monthly check-ins</summary>
<br/>
Records expenses, income and transfers, runs monthly check-ins and reminders, and syncs with a self-hosted Actual Budget server.
</details>

<details>
<summary>🤖 <b>Multi-agent setup</b> · Claude Code · Codex · Antigravity</summary>
<br/>
Probed and documented isolation, routing and security for running several coding agents side by side.
</details>

## 🧰 Toolbox

<p>
<img src="https://skillicons.dev/icons?i=java,spring,postgres,py,fastapi,flask,pytorch,ts,react,rust,tauri,svelte,flutter,docker,redis,git,linux&perline=9" alt="Java, Spring, PostgreSQL, Python, FastAPI, Flask, PyTorch, TypeScript, React, Rust, Tauri, Svelte, Flutter, Docker, Redis, Git, Linux" />
</p>
<img src="https://img.shields.io/badge/InfluxDB-22ADF6?style=flat&logo=influxdb&logoColor=white" alt="InfluxDB" />
<img src="https://img.shields.io/badge/Flyway-CC0200?style=flat&logo=flyway&logoColor=white" alt="Flyway" />
<img src="https://img.shields.io/badge/JUnit-25A162?style=flat&logo=junit5&logoColor=white" alt="JUnit" />
<img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black" alt="Swagger" />

## 🏆 Milestones

| | |
|---|---|
| **2026** | Joined **Onework** as a backend engineer |
| **2026** | B.S. Computer Science and Information Engineering, National Dong Hwa University · ranked 2nd of 59 |
| **2025** | 🏅 **Best Conference Paper, ICKII 2025** for [StyleVision](https://github.com/Vyo918/StyleVision), an AI wardrobe stylist ([paper](https://www.mdpi.com/2673-4591/120/1/15)). My part: CNN garment classifiers and the Flask + PostgreSQL inference API |
| **2025** | NSTC undergraduate research grant for StyleVision |
| **2025–26** | DocAgent, an LLM documentation generator (two-person team). My part: dependency parser, code chunking, embeddings and retrieval on Qdrant |

## 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vyo918/Vyo918/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Vyo918/Vyo918/output/github-snake.svg" />
  <img alt="A snake eating my contribution graph" src="https://raw.githubusercontent.com/Vyo918/Vyo918/output/github-snake.svg" />
</picture>

<div align="center"><sub>Every line here traces to a commit, a certificate or a paper.</sub></div>
