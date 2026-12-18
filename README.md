<div align="center">

# 👁️ GlaucoCare

### AI-Driven Multimodal Platform for Glaucoma Screening, Clinical Decision Support & Vision Preservation

*Fusing Color Fundus Photography (CFP) with Optical Coherence Tomography (OCT)*

[![Status](https://img.shields.io/badge/status-in%20development-yellow)]()
[![Phase](https://img.shields.io/badge/phase-0%20--%20Research%20%26%20Feasibility-blue)]()
[![License](https://img.shields.io/badge/license-TBD-lightgrey)]()
[![Python](https://img.shields.io/badge/backend-FastAPI-009688?logo=fastapi&logoColor=white)]()
[![React](https://img.shields.io/badge/frontend-React%20%2B%20TypeScript-61DAFB?logo=react&logoColor=white)]()
[![Flutter](https://img.shields.io/badge/mobile-Flutter-02569B?logo=flutter&logoColor=white)]()
[![PyTorch](https://img.shields.io/badge/ML-PyTorch-EE4C2C?logo=pytorch&logoColor=white)]()

</div>

<div align="center">

<img src="assets/fundus-example.jpg" alt="Color fundus photograph showing the optic disc" width="520"/>

</div>

> ⚠️ **This is a graduation / research engineering project.** GlaucoCare is **not** a standalone diagnostic tool. Every output is decision-support only and requires sign-off from a licensed ophthalmologist before any clinical use.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Engineering Principles](#-non-negotiable-engineering-principles)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [Work Tracks](#-work-tracks)
- [Datasets](#-datasets)
- [Roadmap](#-roadmap)
- [Getting Started](#-getting-started)
- [Testing & Quality](#-testing--quality)
- [Security](#-security)
- [Contributing](#-contributing)

---

## 🔭 Overview

**GlaucoCare** is a research-driven engineering platform for early glaucoma screening and clinical decision support, built on the fusion of two complementary imaging modalities:

| Modality | What it analyzes |
|---|---|
| 🩻 **Color Fundus Photography (CFP)** | Optic disc, optic cup, Cup-to-Disc Ratio (CDR), neuroretinal rim |
| 🔬 **Optical Coherence Tomography (OCT)** | Retinal Nerve Fiber Layer (RNFL) thickness, Ganglion Cell Complex (GCC/GCIPL), optic nerve head structure |

The system always operates **under the review and approval of a licensed ophthalmologist** — every final clinical report requires human sign-off before being issued.

### Delivery Scope

`Web Frontend` · `Backend API (FastAPI)` · `Mobile App` · `Deep Learning Models` · `Multimodal Fusion` · `Explainable AI (XAI)` · `GenAI / RAG` · `Agentic AI` · `Database + Storage` · `Security & Networking` · `MLOps/DevOps` · `UI/UX`

The project is split into **12 specialized work tracks**, each operating semi-independently behind clear API contracts, enabling parallel development instead of strict sequencing.

---

## 🧭 Non-Negotiable Engineering Principles

These rules apply at every stage, across every specialization:

1. Never fabricate datasets, results, performance metrics, or scientific citations.
2. Never assume Fundus and OCT data belong to the same patient without verifying metadata.
3. Never leak a patient's data across train/test splits — **patient-level splitting is mandatory**.
4. Never use the external validation set for model tuning.
5. Never treat *"glaucoma suspect"* as *"confirmed glaucoma"* without a documented label definition.
6. Never present model outputs as a final diagnosis — always **decision support** under clinician review.
7. Agents must **never** execute a clinically consequential action without explicit human approval.
8. Never claim a feature is "complete" unless it is actually built and tested.
9. Architecture must be modular, with documented API contracts between all services.
10. Model, dataset, and preprocessing versioning is mandatory for every experiment.
11. Every result shown in the UI must be traceable back to its source.
12. Security and privacy are a **design principle**, not an afterthought.

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Presentation Layer       Web Frontend (React) · Mobile (Flutter) │
├─────────────────────────────────────────────────────────────┤
│  API Gateway              FastAPI — Auth · RBAC · Orchestration ·  │
│                            Rate Limiting · Input Validation         │
├─────────────────────────────────────────────────────────────┤
│  AI Services Layer         Fundus · OCT · Fusion · Segmentation ·   │
│  (independent services)    XAI · RAG · Agent Orchestrator           │
├─────────────────────────────────────────────────────────────┤
│  Data Layer                PostgreSQL · MinIO (images) · Redis ·    │
│                             Vector DB (RAG)                          │
├─────────────────────────────────────────────────────────────┤
│  Infrastructure Layer      Docker/Kubernetes · Nginx · CI/CD ·      │
│                             Prometheus/Grafana · Vault               │
└─────────────────────────────────────────────────────────────┘
```

**Strict rule:** model code is never embedded inside the main backend or frontend — every model runs as an independent, testable, scalable service.

---

## 🛠 Tech Stack

<table>
<tr><td><b>Frontend</b></td><td>React, TypeScript, Vite, Tailwind CSS, TanStack Query, Zustand, Recharts/D3, Cornerstone.js / OpenSeadragon</td></tr>
<tr><td><b>Mobile</b></td><td>Flutter, Riverpod/Bloc, Dio + Retrofit</td></tr>
<tr><td><b>Backend</b></td><td>FastAPI, Pydantic v2, SQLAlchemy 2.0 + Alembic, Celery/RQ + Redis, Uvicorn + Gunicorn</td></tr>
<tr><td><b>Database & Storage</b></td><td>PostgreSQL (+ pgvector), MinIO (S3-compatible), Redis, Qdrant</td></tr>
<tr><td><b>AI / DL</b></td><td>PyTorch, timm, MONAI, Albumentations, segmentation_models.pytorch, OpenCV, scikit-learn, torchmetrics</td></tr>
<tr><td><b>Explainable AI</b></td><td>pytorch-grad-cam, Captum</td></tr>
<tr><td><b>GenAI / RAG</b></td><td>LangChain / LlamaIndex, sentence-transformers, Qdrant / pgvector, Anthropic Claude API, Cross-Encoder Reranker</td></tr>
<tr><td><b>Agentic AI</b></td><td>LangGraph, strict function/tool calling, audit-log + human-in-the-loop checkpoints</td></tr>
<tr><td><b>Security</b></td><td>OAuth2 + JWT + RBAC, Nginx + TLS, HashiCorp Vault, slowapi, OWASP ZAP, VPC segmentation</td></tr>
<tr><td><b>MLOps/DevOps</b></td><td>Docker + Docker Compose, GitHub Actions, MLflow, DVC, Prometheus + Grafana</td></tr>
<tr><td><b>UI/UX</b></td><td>Figma, a dedicated "clinical trust" design system (WCAG-compliant)</td></tr>
</table>

---

## 📁 Repository Structure

```
.
├── frontend/              # Track 1 — Web Frontend (React + TS + Vite)
├── mobile/                # Track 2 — Mobile App (Flutter)
├── backend/               # Track 3 — Backend API (FastAPI)
├── database/              # Track 4 — Database & Storage (ERD, migrations, seed)
├── ai-services/           # Tracks 5–9 — AI/DL, Fusion/XAI, RAG, Agentic AI
│   ├── fundus-service/        # Track 5 — Fundus models
│   ├── oct-service/            # Track 6 — OCT models
│   ├── fusion-xai-service/     # Track 7 — Multimodal Fusion & XAI
│   ├── segmentation-service/   # Track 7 — Segmentation
│   ├── rag-service/            # Track 8 — GenAI / Clinical Knowledge Assistant
│   └── agent-orchestrator/     # Track 9 — Agentic AI Workflows (8 agents)
├── infra/                 # Track 10 — Security, Networking, CI/CD, Monitoring
├── mlops/                 # Track 11 — MLOps / DevOps (MLflow, DVC)
├── data/                  # Datasets — raw, processed, external validation
├── tests/                 # Unit, E2E, load, security, data-quality tests
├── docs/                  # Track 12 — UI/UX, design, API contracts, research
└── .github/workflows/     # Repo-root CI/CD
```

> 🚧 The structure is currently scaffolded with `.gitkeep` placeholders — see [Roadmap](#-roadmap) for what gets built when.

---

## 🧩 Work Tracks

| # | Track | Focus |
|---|---|---|
| 1 | **Frontend (Web)** | Clinical-facing dashboard for clinicians, researchers, admins |
| 2 | **Mobile App** | Patient status tracking + field-clinic Fundus capture |
| 3 | **Backend (FastAPI)** | Auth, patients, exams, orchestration, audit logging |
| 4 | **Database & Storage** | PostgreSQL + MinIO + Redis + Vector DB |
| 5 | **AI: Fundus Models** | Classification & segmentation on fundus images |
| 6 | **AI: OCT Models** | RNFL/GCC analysis, retinal layer segmentation |
| 7 | **Multimodal Fusion & XAI** | Early/Intermediate/Late fusion + Grad-CAM/Captum explanations |
| 8 | **GenAI / RAG** | Clinical knowledge assistant with mandatory citations |
| 9 | **Agentic AI** | 8 governed agents (quality check → analysis → fusion → evidence → report) |
| 10 | **Cybersecurity & Networking** | RBAC, TLS, Vault, network segmentation, AI-specific threat mitigation |
| 11 | **MLOps / DevOps** | CI/CD, experiment tracking, data versioning, monitoring |
| 12 | **UI/UX Design** | Figma-based "clinical trust" design system |

---

## 📊 Datasets

| Modality | Candidates |
|---|---|
| **Fundus** | PAPILA, REFUGE, ACRIMA, LAG, RIM-ONE DL, G1020, Drishti-GS, AIROGS |
| **OCT** | OCT-500, Duke SD-OCT, AROI |

**Multimodal compatibility protocol:**
1. Verify a genuine shared patient identifier before any Fundus/OCT pairing assumption.
2. Without real paired data → train independent unimodal models first; attempt fusion only once paired data is available.
3. **Patient-level splitting is mandatory** — both eyes of a patient stay in the same split.
4. An external dataset (e.g. AIROGS) is reserved strictly for external validation — never for tuning.

---

## 🗺 Roadmap

~26 weeks total, running tracks in parallel where possible:

| Phase | Objective | Duration |
|---|---|---|
| 0 | Research & Feasibility | 2 weeks |
| 1 | System Design (SRS, architecture, ERD, API contracts) | 2 weeks |
| 2 | Data Engineering | 2 weeks |
| 3 | Fundus AI (parallel with Phase 4) | 3 weeks |
| 4 | OCT AI (parallel with Phase 3) | 3 weeks |
| 5 | Multimodal Fusion | 2 weeks |
| 6 | Backend, Frontend & Mobile (starts at end of Phase 1) | 4 weeks |
| 7 | GenAI & Agentic AI | 3 weeks |
| 8 | Security & MLOps | 2 weeks |
| 9 | Integration & Full Testing | 2 weeks |
| 10 | Final Documentation & Demo | 1 week |

📄 Full details, the First-30-Days kickoff plan, acceptance criteria, and the risk register live in `docs/reports/`.

---

## 🚀 Getting Started

> Project is in **Phase 0 — Research & Feasibility**. Setup instructions will be added as each track comes online.

```bash
git clone https://github.com/yossef1907/GlaucoCare.git
cd GlaucoCare
```

Planned local dev stack (Phase 1+):

```bash
docker compose up -d        # PostgreSQL, Redis, MinIO, backend skeleton
```

---

## ✅ Testing & Quality

| Layer | Tool |
|---|---|
| Backend unit tests | pytest |
| Frontend tests | Vitest + React Testing Library |
| End-to-end | Playwright |
| Load testing | Locust |
| Security scanning | OWASP ZAP |
| Data quality | Great Expectations |
| Model edge cases | pytest + custom scenarios (missing modality, low confidence, conflicting outputs) |

The system is designed to **fail safely** on invalid input or uncertain results — no guessing, no silent continuation on false assumptions.

---

## 🔒 Security

- OAuth2 + JWT + fine-grained RBAC (admin / clinician / assistant / researcher / patient)
- TLS in transit, encryption at rest, secrets centralized in Vault
- Network segmentation (DMZ / private app subnet / private data subnet)
- Immutable audit logs for every patient-data access
- Dedicated mitigations for prompt injection and RAG knowledge-base poisoning
- No identifiable patient data sent to an external AI service without de-identification and an approved privacy framework

---

## 🤝 Contributing

This is an active graduation project. Each work track follows the same contribution structure: objective → responsibilities → tools → deliverables → integration contracts with other tracks. See `docs/` for design docs and API contracts as they're published.

---

<div align="center">

*This README is a living document and will be updated as each work track progresses.*

</div>
<div align="center">

