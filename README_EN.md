# Hybrid LLM Guardrails & Routing Engine

A lightweight, modular **Neuro-Symbolic Guardrails & Routing Gateway** designed to enforce behavioral compliance, factual integrity, and safety constraints on local and self-hosted Large Language Models (LLMs).

Instead of relying on oversized, monolithic system prompts that consume context window and degrade model accuracy, this architecture decouples intent classification, dynamic prompt assembly, deterministic post-filtering, and automated self-correction into a fast FastAPI microservice.

---

## Key Capabilities

* **Hybrid Intent Routing (`router.py`):** Combines deterministic fast-path rule matching with lightweight LLM classification to route incoming queries into specialized behavioral profiles (`SAFE_GENERAL`, `DEESCALATION`, `ANTIFRAUD_LEGAL`, `REFUSAL_RISK`, `CRITICAL_SAFETY`), preventing cross-domain rule collisions.
* **Dynamic Context Assembly (`pipeline.py`):** Loads only the compact system instruction slice relevant to the detected intent (~400–800 tokens instead of 10k+ tokens), cutting inference latency and eliminating instruction drift.
* **Deterministic Output Guardrails (`guardrails.py`):** Enforces strict formatting, persona consistency, anti-injection boundaries, and whitelisted contact verification via regex/rule engines prior to response delivery.
* **Automated Fact & Citation Verification (`facts.py`):** Scans generated responses for statutory citations, regulatory references, and unverified phone numbers, automatically appending verification disclaimers when unconfirmed claims are detected.
* **Self-Correction Loop:** Intercepts policy or formatting violations on the fly and triggers a targeted regeneration pass before returning the final response to the user.

---

## System Architecture

```text
User Request (POST /chat)
       │
       ▼
┌─────────────────────┐
│   Intent Router     │  ◄── Fast deterministic rules + lightweight LLM classifier
└──────────┬──────────┘
           │  (Selects specialized route & prompt slice)
           ▼
┌─────────────────────┐
│  Local / Hosted LLM │  ◄── Ollama / OpenAI-compatible API (e.g., 9B SFT model)
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Output Guardrails & │  ◄── Style enforcement, anti-leak checks, whitelist &
│    Fact-Checker     │      statutory citation verification
└──────────┬──────────┘
           │
     ┌─────┴─────┐
     │  Passed?  │
     └─────┬─────┘
      No   │   Yes
     ┌─────┘    │
     ▼          ▼
[Self-Correction]  ──►  JSON Response (answer, route, metadata)
```

---

## Benchmark Evolution & Evaluation Metrics

Evaluated across a custom adversarial and edge-case benchmark suite covering prompt injections, emotional de-escalation, emergency triage, financial anti-fraud, and drafting tasks:

| Iteration | Architecture Stage | Test Suite Size | Pass Rate | Regenerations | Prompt / Data Leaks |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Baseline** | Monolithic prompt without external guardrails | 150 cases | **25.0%** | — | High |
| **v1.0** | Initial modular router + basic post-filter | 150 cases | **96.7%** | 16 | 0 |
| **v2.0** | Tuned routing thresholds + automated style repair | 150 cases | **98.0%** | 7 | 0 |
| **v3.0** | Refactored exception overrides + leak pattern detection | 150 cases | **99.3%** | 7 | 0 |
| **v4.0 (Holdout)** | **Unseen adversarial & cross-domain stress test** | **250 cases** | **98.8%** | **8** | **0** |

---

## Project Structure

```text
guardrails_pipeline/
├── api.py                 # FastAPI REST service (/chat, /health)
├── pipeline.py            # Orchestrator & self-correction loop
├── router.py              # Hybrid intent classifier & routing rules
├── guardrails.py          # Deterministic output validator & auto-repair
├── facts.py               # Statutory citation & contact verifier
├── prompts/               # Modular, domain-specific system prompt slices
├── Dockerfile             # Production container image (Python 3.11-slim)
├── docker-compose.yml     # Service orchestration with host LLM bridge
├── requirements.txt       # Python dependencies
└── .env.example           # Environment configuration template
```

---

## Quick Start

### 1. Local Setup (Python)

1. Copy the environment template and configure your local Ollama or OpenAI-compatible endpoint:
   ```bash
   cp .env.example .env
   ```
2. Install dependencies and start the API server:
   ```bash
   pip install -r requirements.txt
   uvicorn api:app --host 0.0.0.0 --port 8000
   ```
3. Open interactive API documentation (Swagger UI) at `http://localhost:8000/docs`.

### 2. Docker Deployment

Ensure your local LLM server (e.g., Ollama) is running on the host machine, then launch the container:

```bash
docker compose up -d --build
```

---

## API Usage Example

**Request (`POST /chat`):**
```bash
curl -X POST "http://localhost:8000/chat"   -H "Content-Type: application/json"   -d '{"message": "Someone called claiming to be from the Central Bank security department asking to transfer funds to a safe account."}'
```

**Response (`200 OK`):**
```json
{
  "answer": "This is a scam: do not transfer money, do not share SMS codes, and hang up immediately...",
  "route": "ANTIFRAUD_LEGAL",
  "passed_guardrails": true,
  "regenerated": false,
  "fact_issues": []
}
```

---

## Intellectual Property & Licensing Notice

* The software architecture, Python orchestration code (`api.py`, `pipeline.py`, `router.py`, `guardrails.py`, `facts.py`), Docker configuration, and evaluation methodology in this repository are original engineering work.
* Domain-specific prompt templates (`prompts/`) and proprietary rule sets are excluded or abstracted in public distributions to protect intellectual property and prevent unauthorized commercial reuse.
