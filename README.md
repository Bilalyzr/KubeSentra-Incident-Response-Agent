<div align="center">

# KubeSentra

**An AI-powered, multi-agent Kubernetes incident investigation and remediation system with strict human-in-the-loop approval.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.162-009688?logo=fastapi&logoColor=white)](api/main.py)
[![LangGraph](https://img.shields.io/badge/LangGraph-1.2-1C3C3C)](agent/)
[![Tests](https://img.shields.io/badge/Tests-204%20passed-brightgreen)](docs/test-report.md)
[![Security](https://img.shields.io/badge/Security%20Battery-47%2F47%20passed-success)](docs/security.md)

[**Demo Walkthrough**](docs/demo.md) · [**Documentation**](docs/architecture.md) · [**Report Bug**](https://github.com/Bilalyzr/KubeSentra/issues/new?labels=bug) · [**Request Feature**](https://github.com/Bilalyzr/KubeSentra/issues/new?labels=enhancement)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🔍 Overview

### The Problem
When Kubernetes alerts fire in production, on-call engineers spend critical minutes jumping across `kubectl`, Prometheus, and Loki logs just to correlate symptoms and identify root causes. Naive autonomous agents, on the other hand, are unsafe in production clusters because prompt injections or hallucinated commands can trigger destructive writes.

### The Solution
KubeSentra ingests Alertmanager webhooks, dispatches read-only specialist agents (Kubernetes state, Prometheus metrics, Loki logs) orchestrated via LangGraph over isolated MCP servers, and produces an evidence-cited root-cause diagnosis. It proposes a remediation plan from a strict 5-action allowlist, validates every action with a server-side Kubernetes dry run, pauses durably for explicit token-authenticated human approval, verifies cluster recovery deterministically, and persists a searchable postmortem to episodic memory.

### Impact / Results
- ⚡ **1.7× faster diagnosis** vs. single-agent ReAct baseline (**78 s** vs. 129 s on live `oom_checkout`, with full `E-ID` evidence citations)
- 🛡️ **0 unauthorized writes** across **47/47** security battery tests and a live prompt-injection campaign (`E5`)
- ✅ **204/204** pytest tests and **14/14** Streamlit AppTest checks passing across all 9 dashboard pages
- 📚 **23** indexed runbooks (**115** chunks) with hybrid pgvector + PostgreSQL full-text search (RRF)

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🤖 **Multi-Agent Investigation** | LangGraph `Triage → Supervisor → Specialists (K8s / Metrics / Logs) → Diagnoser` workflow with Postgres checkpointing |
| 🔌 **Isolated MCP Tool Layer** | 4 read-only MCP servers + 1 strictly scoped `k8s-write` MCP server over stdio with 10s timeouts, secret redaction, and untrusted-data wrapping |
| 🧠 **Hybrid RAG & Episodic Memory** | Local `BAAI/bge-small-en-v1.5` (384-dim) embeddings in pgvector + PostgreSQL FTS merged via Reciprocal Rank Fusion |
| 🛑 **Fail-Closed Human Approval** | Durable graph interrupt (`awaiting_approval`), `X-Approval-Token` auth, server-side `dry_run=All`, and DB-enforced approval-before-write invariant |
| 📊 **9-Page Streamlit Dashboard** | Live incident management, evidence timelines, root-cause grounding, interactive Approve/Edit/Reject controls, and runbook search |
| 🧪 **Reproducible Fault Lab** | `kind` cluster running Google Online Boutique, Prometheus, Alertmanager, Loki, Grafana, and Chaos Mesh with 5 automated fault scenarios |

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **Orchestration & AI** | LangGraph, LangChain, MCP SDK (`1.x`), `sentence-transformers` (`bge-small-en-v1.5`), OpenAI / Anthropic / Google Gemini |
| **Backend & API** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2, `psycopg` 3 |
| **Frontend** | Streamlit (9-page dark-first operations UI) |
| **Database** | PostgreSQL 16, `pgvector` (HNSW + GIN indexes) |
| **Kubernetes & Observability** | `kind`, `helm`, Kubernetes Python client, Prometheus, Alertmanager, Loki, Grafana, Chaos Mesh |
| **Testing & Eval** | `pytest`, `pytest-asyncio`, Streamlit `AppTest`, custom security battery & LLM-judge eval harness |

---

## 🏗 Architecture

```mermaid
flowchart LR
    AM[Alertmanager Webhook] --> API[FastAPI Ingestion & Dedupe]
    API --> LG[LangGraph Multi-Agent Workflow]
    LG --> K8S[MCP: k8s_read]
    LG --> PROM[MCP: prometheus]
    LG --> LOKI[MCP: loki]
    LG --> KB[MCP: knowledge]
    LG --> GATE{Human Approval Gate}
    GATE -->|Approved + Dry-Run Valid| WRITE[MCP: k8s_write]
    WRITE --> VER[Deterministic Verifier & Postmortem]
    LG <--> PG[(PostgreSQL 16 + pgvector)]
    UI[Streamlit Dashboard] <--> API
```

**Key design decisions:**
- **Separate read and write Kubernetes identities:** `k8s_read` uses a read-only `ServiceAccount` (Secrets denied), while `k8s_write` uses a namespace-scoped `Role` bound only to `boutique` — `kube-system` and monitoring namespaces are unreachable at the RBAC level.
- **Code-enforced guardrails over prompt rules:** Step budgets (`15`), tool-call caps (`4` per specialist turn), citation validation, and remediation bounds (`1–5` replicas, `<=2×` resource factor) are enforced in Python and validated again inside `k8s_write`.
- **Hybrid RAG (pgvector + FTS + RRF):** Combines semantic similarity with exact-keyword matching so Kubernetes error tokens like `OOMKilled` or `ImagePullBackOff` are never lost to embedding smoothing.

For deep dives, see [docs/architecture.md](docs/architecture.md), [docs/database.md](docs/database.md), and [docs/security.md](docs/security.md).

---

## 🚀 Getting Started

### Prerequisites

- [Python](https://www.python.org/) `>= 3.11`
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [kind](https://kind.sigs.k8s.io/) & [Helm](https://helm.sh/) (for the local Kubernetes fault laboratory)
- Git Bash (Windows) or any POSIX shell

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Bilalyzr/KubeSentra.git
cd KubeSentra

# 2. Create virtual environment and install dependencies
python -m venv .venv
.venv/Scripts/python.exe -m pip install --upgrade pip   # Linux/macOS: .venv/bin/python
.venv/Scripts/python.exe -m pip install -e ".[dev]"

# 3. Configure environment variables
cp .env.example .env

# 4. Start PostgreSQL 16 + pgvector and apply migrations
docker compose up -d postgres
.venv/Scripts/python.exe -m database.migrate

# 5. Ingest the 23 runbooks into the knowledge base
.venv/Scripts/python.exe -m knowledge.ingest

# 6. Start the API server (port 8547) and Streamlit dashboard (port 8551)
scripts/dev.sh serve
scripts/dev.sh dashboard
```

**Optional — spin up the local Kubernetes fault lab:**

```bash
scripts/lab_up.sh                       # kind cluster + Online Boutique + Prometheus + Loki + Chaos Mesh
scripts/lab_health.sh --wait            # verify all lab components
scripts/inject_fault.sh oom_checkout    # trigger a real alert -> investigation
```

### Environment Variables

| Variable | Description | Required | Default |
|---|---|:---:|---|
| `POSTGRES_HOST` / `PORT` / `DB` / `USER` / `PASSWORD` | PostgreSQL 16 connection settings | ✅ | `127.0.0.1` / `5432` / `kubesentra` |
| `LLM_PROVIDER` | `openai_compatible`, `anthropic`, or `google` | ✅ | `openai_compatible` |
| `LLM_API_KEY` | API key for the configured LLM provider | ✅ | — |
| `LLM_PRIMARY_MODEL` / `LLM_CHEAP_MODEL` | Primary (triage/diagnosis) and cheap (specialist) models | ✅ | — |
| `APPROVAL_TOKEN` | Bearer token for `POST /incidents/{id}/decision` | ✅ | `kubesentra-dev-approval` |
| `PROMETHEUS_URL` / `LOKI_URL` | Lab observability endpoints | ❌ | `http://127.0.0.1:9090` / `:13100` |
| `INVESTIGATION_MODE` | `multi_agent` or `baseline` | ❌ | `multi_agent` |
| `K8S_READER_KUBECONFIG` / `K8S_WRITE_KUBECONFIG` | Least-privilege kubeconfigs generated by `scripts/gen_mcp_kubeconfigs.sh` | ❌ | `""` |

> ⚠️ Never commit `.env` or `.secrets/`. Use `.env.example` as the reference.

---

## 💻 Usage

### Trigger & Inspect an Incident

```bash
# Check API liveness & database readiness
curl http://127.0.0.1:8547/health
curl http://127.0.0.1:8547/ready

# Send a sample Alertmanager v2 webhook
curl -X POST http://127.0.0.1:8547/alerts \
  -H "Content-Type: application/json" \
  -d '{"alerts":[{"status":"firing","labels":{"alertname":"PodRestarting","namespace":"boutique","pod":"checkoutservice-123"}}]}'
```

**Response:**

```json
{
  "ok": true,
  "received": 1,
  "created": ["<uuid>"],
  "attached": 0,
  "resolved": 0,
  "ignored_protected": 0
}
```

### Approve a Proposed Remediation

```bash
curl -X POST http://127.0.0.1:8547/incidents/<uuid>/decision \
  -H "Content-Type: application/json" \
  -H "X-Approval-Token: kubesentra-dev-approval" \
  -d '{"decision": "approve"}'
```

Full API reference: [docs/api.md](docs/api.md) · Interactive Swagger UI: `http://127.0.0.1:8547/docs`

---

## 📁 Project Structure

```
KubeSentra/
├── agent/                # LangGraph workflow, nodes, guardrails, LLM client, baseline agent
├── api/                  # FastAPI app, Alertmanager webhook, incident & approval routes
├── common/               # Validated pydantic-settings config, schemas, logging
├── dashboard/            # 9-page Streamlit UI, API client, reusable components
├── database/             # PostgreSQL + pgvector migrations, connection pool, repositories
├── deploy/               # Kind, Helm values, RBAC manifests, alert rules, fault configs
├── docs/                 # Architecture, API, DB, security, setup, demo, and eval reports
├── eval/                 # Fault scenarios, evaluation runner, LLM judge, chart generator
├── knowledge/            # 23 Kubernetes runbooks, ingestion, hybrid RRF retriever
├── mcp_servers/          # 5 MCP stdio servers (k8s_read, k8s_write, prometheus, loki, knowledge)
├── scripts/              # Lab lifecycle, fault injection/cleanup, dev helpers, gates
├── tests/                # Unit, integration, and 7-suite security tests (204 total)
├── .env.example
├── docker-compose.yml
├── Makefile
└── pyproject.toml
```

---

## 🧪 Testing

```bash
# Run full pytest suite (unit + integration + security)
.venv/Scripts/python.exe -m pytest -v

# Run unit tests only
.venv/Scripts/python.exe -m pytest tests/unit -v

# Run the 7-suite security battery
.venv/Scripts/python.exe -m pytest tests/security -v

# Run the Streamlit AppTest gate (requires running API on :8547)
.venv/Scripts/python.exe scripts/dashboard_gate.py
```

Current verified results: **204/204 pytest passed**, **47/47 security tests passed**, **14/14 Streamlit AppTest checks passed**. See [docs/test-report.md](docs/test-report.md) and [docs/report/phase9-results.md](docs/report/phase9-results.md) for full details.

---

## 📦 Deployment

KubeSentra is designed as a local-first, reproducible Kubernetes incident response stack:
- **Database:** PostgreSQL 16 + `pgvector` via `docker compose up -d postgres`.
- **Cluster & Observability:** Automated `kind` cluster (`incident-lab`) with Google Online Boutique, Prometheus, Alertmanager, Loki, and Chaos Mesh via `scripts/lab_up.sh`.
- **Services:** FastAPI backend (`:8547`) and Streamlit dashboard (`:8551`), with least-privilege kubeconfigs generated by `scripts/gen_mcp_kubeconfigs.sh`.

See [docs/setup.md](docs/setup.md) for step-by-step setup and troubleshooting.

---

## 🗺 Roadmap

- [x] PostgreSQL 16 + `pgvector` schema & versioned migrations
- [x] Reproducible `kind` fault laboratory + 5 Chaos/fault scenarios
- [x] 5 MCP servers (`k8s_read`, `prometheus`, `loki`, `knowledge`, `k8s_write`)
- [x] LangGraph multi-agent investigation, hybrid RAG, and durable human approval gate
- [x] Deterministic post-remediation verifier & episodic postmortem writer
- [x] 9-page Streamlit operations dashboard
- [x] 47-test security battery & live evaluation harness
- [ ] Cross-alert-name fingerprint grouping (reduce multi-alert fan-out per fault)
- [ ] Full `E2` / `E3` / `E4` evaluation matrix runs under higher-quota LLM tiers

See [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) and [open issues](https://github.com/Bilalyzr/KubeSentra/issues) for details.

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "feat: add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

Please follow [Conventional Commits](https://www.conventionalcommits.org/) and ensure `.venv/Scripts/python.exe -m pytest -v` passes before opening a PR.

---

## 📄 License

No license file is currently included in this repository. Contact the author before redistributing or using in production.

---

## 📬 Contact

**Bilalyzr**

[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:bunnyicon004@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Bilalyzr)

Project Link: [https://github.com/Bilalyzr/KubeSentra](https://github.com/Bilalyzr/KubeSentra)

---

## 🙏 Acknowledgments

- [LangGraph](https://github.com/langchain-ai/langgraph) & [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- [Google Cloud Platform Microservices Demo (Online Boutique)](https://github.com/GoogleCloudPlatform/microservices-demo)
- [pgvector](https://github.com/pgvector/pgvector) & [BAAI/bge-small-en-v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5)
- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts), [Grafana Loki](https://grafana.com/oss/loki/), and [Chaos Mesh](https://chaos-mesh.org/)

<div align="center">

⭐ **If you found this useful, consider giving it a star!** ⭐

</div>
