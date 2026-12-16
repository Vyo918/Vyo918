## Hi, I'm Elvio

Backend engineer at **Onework** in Taipei, Taiwan. I build data-ingestion and monitoring services for smart-building and data-center platforms, and applied-AI tools for search and document question answering.

I build with AI coding agents (Claude Code, Codex): I write the requirements and acceptance checks, review the diffs, and merge and verify the result.

### Work · Onework (Aug 2026 – present)
- **Monitoring APIs**: REST endpoints for water, HVAC, security, energy and elevator dashboards. Java 17, Spring Boot, PostgreSQL, InfluxDB (Flux), bearer auth, Swagger/OpenAPI.
- **IoT ingestion**: webhook and polling collectors, a Modbus TCP collector, parallel per-site polling with batched time-series writes, alarm trigger/clear lifecycle, site-status and point-history APIs.
- **Operations features**: operator audit log, device command log with verification, device communication checks with rollups, on-demand CCTV streams via MediaMTX, EV-charger session data.
- **Data migrations**: a Flyway data migration that realigned thousands of equipment and tens of thousands of point records in one transaction, with a backup as the rollback path.
- **Document Q&A over scanned drawings**: OCR → layout-aware chunks → hybrid retrieval (BM25 + dense embeddings + reranker) → a local LLM that must quote the sheet and returns boxed evidence crops. Runs offline in one Docker image; OCR engines compared against hand-read ground truth.
- **Image search**: rank fusion (RRF), a BM25 lexical lane and a live weight-tuning page for an on-prem image search system.

### Personal projects
- **Self-hosted wardrobe manager**: FastAPI + SQLite API, React PWA installable on Android and iOS, background worker for image processing and push notifications, weather-aware outfit suggestions. Docker Compose, served through Tailscale Funnel, end-to-end test suite.
- **Local-first developer workstation**: Rust daemon with a Tauri 2 + Svelte 5 desktop app: native terminals, git worktrees, HTTP and database tools, an in-process SSH/SFTP engine with tunnels. Nothing runs until you start it. In active development.
- **Telegram finance bot**: records expenses, income and transfers, monthly check-ins and reminders, synced with a self-hosted Actual Budget server.
- **Multi-agent setup**: probed and documented isolation, routing and security for running Claude Code, Codex and Antigravity workers side by side.

### Earlier
- **StyleVision** (NDHU, 2024–2025): CNN garment and style classifiers (PyTorch) behind a Flask + PostgreSQL inference API for an Android app. Co-author of the paper that won **Best Conference Paper at ICKII 2025** ([MDPI Engineering Proceedings](https://www.mdpi.com/2673-4591/120/1/15)). Code: [StyleVision](https://github.com/Vyo918/StyleVision).
- **DocAgent** (2025–2026, two-person team): my part was the Python dependency parser, code chunking, embeddings and retrieval on Qdrant for an LLM documentation generator.

### Stack
Java · Spring Boot · PostgreSQL · Flyway · InfluxDB · Python · FastAPI · Flask · PyTorch · TypeScript · React · Rust · Docker Compose · Git · JUnit

### Education
B.S. Computer Science and Information Engineering, National Dong Hwa University (2026), ranked 2nd of 59.

[LinkedIn](https://www.linkedin.com/in/elvio-jonathan/)
