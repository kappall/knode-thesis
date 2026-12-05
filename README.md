# KNODE: Collaborative Knowledge Management (BSc Thesis)

> **Status:** Archived thesis project. The live GCP backend was shut down after graduation to avoid ongoing hosting costs. A walkthrough video and the thesis PDF are available below and on the archived project page.

**Thesis title:** *Knowledge Management collaborativo per organizzazioni: modello, architettura e prototipo web*
**Author:** Karam El labadie, BSc in Computer Science (*Informatica*), Università Ca' Foscari Venezia (A.Y. 2025/2026)
**Supervisor:** Prof. Filippo Bergamasco
**Full document:** [tesi.pdf](./tesi.pdf) *(in Italian, 60 pages)*
**Cloud tradeoffs writeup:** [From Postgres + pgvector to Firestore + browser WASM](https://karamellabadie.hashnode.dev/from-postgres-pgvector-to-firestore-browser-wasm-cloud-tradeoffs-on-a-student-budget)

---

## Overview

KNODE is a graph-based collaborative knowledge management prototype designed for small, dynamic organizations where knowledge tends to fragment across chats, documents, and personal notes. The requirements originated from real coordination needs inside **Venice Youth ACTION**, an under-27 local association.

The prototype unifies four capabilities in a single web application:
- **Interactive Knowledge Graph** (`d3-force`) with filtering, cross-workspace links, and GraphML/JSON export
- **Multilingual Semantic Search & Suggested Links** using 384-dim Sentence-BERT embeddings (`paraphrase-multilingual-MiniLM-L12-v2`) alongside keyword search
- **Markdown Authoring** with Milkdown (CommonMark + GFM), batch `.md` drag-and-drop import with server-side sanitization, and PDF/PPTX attachment text extraction
- **Governance & Access Control** with workspace-scoped RBAC (`creator`, `supervisor`, `contributor`, `reader`), `is_discoverable` node visibility, JWT dual-token rotation, and a structured audit log

---

## Demo Video

Watch the walkthrough video at [`site/public/knode-demo.mp4`](./site/public/knode-demo.mp4).

---

## Architecture & Post-Thesis Cloud Tradeoffs

The thesis prototype was built for local/self-hosted Docker Compose deployment. After submitting the thesis, I adapted the prototype to deploy publicly on a minimal cloud budget (realizing Chapters 7.1 and 7.2 of the thesis), which required several concrete architectural pivots:

| Layer | Thesis Prototype (`main`) | Cloud Deployment (`gcp-deploy`) | Why |
|---|---|---|---|
| **Database** | PostgreSQL 16 + `pgvector` (HNSW) + SQLAlchemy + Alembic | Google Cloud Firestore (Pydantic document models) | Avoided managed Cloud SQL fixed monthly costs |
| **Embeddings** | Server-side Python `sentence-transformers` (~400+ MB RAM) | Browser-side `@huggingface/transformers` (ONNX / WASM) | Kept Cloud Run containers small and cold-start friendly |
| **Vector Search** | Native `pgvector` HNSW cosine similarity | Python-side cosine similarity over candidate docs | Simpler migration without Firestore composite vector indexes (acceptable for small workspaces, not large scale) |
| **Frontend & Edge** | Angular 21 behind Nginx (Docker Compose) | Cloudflare Workers static assets + edge worker (`/api/*`, `/hf-proxy/*`) | Free SPA hosting + solved Hugging Face CORS and local WASM delivery |
| **Client Caching** | Direct HTTP calls | RxJS `shareReplay(1)` with mutation invalidation | Reduced redundant Firestore reads on navigation |

### Thesis Prototype Architecture

```mermaid
flowchart LR
    U[Browser / Angular 21 SPA] --> N[Nginx]
    N --> API[FastAPI / Uvicorn + Sentence-BERT]
    API --> DB[(PostgreSQL 16 + pgvector HNSW)]
```

### Post-Thesis Cloud Architecture

```mermaid
flowchart LR
    U["Browser / Angular 21 + ONNX WASM Embeddings"] --> CF["Cloudflare Worker (SPA + /api + /hf-proxy)"]
    CF --> CR["Google Cloud Run (Stateless FastAPI)"]
    CR --> FS[(Google Cloud Firestore)]
```

---

## Validation Highlights (Thesis Chapter 6)

Load-tested locally with **Locust** across multi-role concurrent scenarios (496 requests in baseline; 1,220 requests after adding the HNSW index, 0% errors):

| Operation | Median | p95 | Target |
|---|---:|---:|---:|
| Semantic search (`pgvector`) | 32 ms | 260 ms | < 2000 ms |
| Standard `GET` (edges, tags, export) | 7-12 ms | 10-35 ms | < 500 ms |
| Node `POST` (sync embedding, extended text) | 530 ms | 560 ms | < 1000 ms |
| Token refresh | 3 ms | 6 ms | n/a |
