# DCM Shriram Chemicals — 100% Free Local Multi-Agent Plant Operations & Process Safety System

Runs completely on your laptop with **zero AWS account**, **zero cloud API keys**, and **zero cost**.

## Free Local Stack
- **LLM & Embeddings:** Ollama (`llama3.2:3b` + `nomic-embed-text`)
- **Multi-Agent Engine:** LangGraph (Supervisor + Plant Telemetry/Asset, SOP/HAZOP Safety, Maintenance Work-Order with HITL, Shift Handover Memory)
- **Guardrails:** Built-in OT/Process-Safety & PII Guardrails (blocks ESD interlock bypasses, PLC/SCADA overrides, prompt injections) + optional NVIDIA NeMo Guardrails
- **Database:** Local PostgreSQL 16 (5 Plant Engineers, 10 Chemical Plant Assets, 20 Synthetic Incidents/Work Orders)
- **Vector Store:** Local ChromaDB (8 DCM Shriram Chemicals SOP/HAZOP docs + Shift Handover Memory)
- **Observability:** Local Arize Phoenix (`http://localhost:6006`, login disabled, instant `SimpleSpanProcessor`)
- **Backend & UI:** FastAPI (`http://localhost:8000`) + React 18 Vite (`http://localhost:3000`)

## Quick Start (2 Commands)
1. Stop any other local project using ports 3000/5432/6006/8000 (`docker compose down` in that folder).
2. Ensure Ollama is running with `llama3.2:3b` and `nomic-embed-text`, then launch:
   ```powershell
   docker compose up --build -d
   ```
3. Open **http://localhost:3000** (DCM Shriram Plant Control Console), **http://localhost:6006** (Arize Phoenix Traces), and **http://localhost:8000/docs** (FastAPI Docs).
