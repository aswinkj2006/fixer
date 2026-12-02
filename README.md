<p align="center">
  <img src="assets/readme/hero.svg" alt="Fixer.ai — Continuously Learning RAG Technician for Industrial Machines" width="100%" />
</p>

<p align="center">
  <strong>A continuously learning per-machine RAG technician with 3D digital twins, live sensor telemetry, and Slack feedback loops.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-19%20%2B%20Three.js-61DAFB?logo=react&logoColor=black" alt="React 19 + Three.js" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/fixer" alt="Last Commit" />
</p>

---

## Overview

**Fixer.ai** acts as a persistent digital technician for each machine on a factory floor. Instead of relying on generic failure curves, it maintains an isolated **ChromaDB** knowledge base per machine (OEM manuals, past repairs, wear tolerances), fuses sensor telemetry with vision/speech inputs, renders a real-time **Three.js 3D digital twin** with an animated repair workbench, and learns continuously from technician confirmations and corrections via **Slack**.

## Screenshots / Preview

<!-- TODO: add screenshots of the Factory Floor 3D Viewer and Physical Workbench -->

```mermaid
flowchart TD
    RAG["RAG — Per-Machine Memory<br/>(ChromaDB + OEM Manuals)"]
    LLM["Resolver & Reasoning<br/>(Ollama / Stub Mode)"]
    RAG --> LLM

    subgraph SideA ["Fleet & Overseer"]
        DASH["3D Digital Twin & Telemetry HUD"]
        CHAT["Machine Chat & Reliability (ISO 14224 / RUL)"]
        DASH --> CHAT
    end

    subgraph SideB ["Diagnosis & Continual Learning"]
        MON["OU Sensor Simulation + Defect Triggers"]
        DIAG["Multimodal Fusion (Sensor + Vision + Speech)"]
        ALERT["Slack Bolt Escalation & Resolution"]
        MON --> DIAG --> ALERT
    end

    LLM --> SideA
    LLM --> SideB
    ALERT -- "Confirm / Correct Feedback" --> RAG
```

## Features

- **Per-Machine Isolated RAG**: Separate ChromaDB collections per asset (`backend/rag/chroma_client.py`) ingesting PDF and Markdown OEM manuals (`data/manuals/`).
- **Continual Learning & Recurring Fault Detection**: Updates machine memory from technician confirm/correct feedback (`backend/rag/continual_learning.py`, `recurring_faults.py`).
- **3D Digital Twin & Repair Workbench**: React 19 + `@react-three/fiber` / Three.js viewers (`FactoryFloor3DViewer`, `Machine3DViewer`, `PhysicalWorkbench`) with live WebSocket telemetry and visual fault states.
- **Health, Reliability & RUL**: ISO 14224 reliability metrics, Remaining Useful Life (RUL), and health scoring (`backend/health/`).
- **OU Process Sensor Simulation**: Stochastic Ornstein–Uhlenbeck sensor simulation with injectable failure triggers (`backend/simulation/`).
- **Slack Integration**: Socket Mode bot (`slack-bolt`) for tiered alerts, escalation, and resolution feedback (runs in offline log mode when tokens are omitted).
- **Shift Diagnostic Export**: Export shift diagnostic reports from the backend API.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.10+, FastAPI, Uvicorn, WebSockets, SQLAlchemy (`aiosqlite`) |
| Vector DB & RAG | ChromaDB (`0.5.20`), PyMuPDF, BeautifulSoup4, `scikit-learn` |
| Simulation & Math | NumPy, SciPy (OU process, RUL, health scoring) |
| Frontend | React 19, TypeScript, Vite 8, Three.js (`@react-three/fiber`, `@react-three/drei`), Recharts |
| Alerts & Testing | `slack-bolt`, `pytest`, `pytest-asyncio` |

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- Optional: Ollama (`phi4-mini`, `gemma3:4b`, `nomic-embed-text`) — defaults to `LLM_STUB_MODE=true` for low-spec hardware

### Installation & Run

```bash
# 1. Clone the repository
git clone https://github.com/aswinkj2006/fixer.git
cd fixer

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Configure environment
cp .env.example .env

# 4. Bootstrap database & vector store
python3 scripts/bootstrap.py

# 5. Start FastAPI backend (http://localhost:8000)
python3 -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

In a second terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173
```

<!-- TODO: verify `scripts/bootstrap.py` and `uvicorn backend.main:app` on a clean environment -->

### Run Tests

```bash
python3 -m pytest backend/tests/ -v
```

## Project Structure

```text
├── assets/readme/       # README hero SVG
├── backend/
│   ├── api/             # FastAPI routers & WebSocket endpoints
│   ├── database/        # SQLAlchemy models & seeding
│   ├── health/          # Reliability, RUL, and health scoring
│   ├── rag/             # ChromaDB isolation, ingestion & continual learning
│   ├── resolver/        # Sensor/vision/speech fusion & decision pipeline
│   ├── simulation/      # OU process simulator & failure triggers
│   ├── slack_integration/ # Slack Bolt bot & escalation handlers
│   └── tests/           # Pytest suite (10 test modules)
├── data/manuals/        # Sample industrial OEM manuals (PDF & Markdown)
├── frontend/            # React 19 + Three.js 3D digital twin SPA
├── scripts/             # Bootstrap, ingestion, and crosscheck scripts
└── requirements.txt     # Python dependencies
```

## Contributing

Issues and pull requests are welcome. Please run `pytest backend/tests/` and `npm run lint` in `frontend/` before submitting changes.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
