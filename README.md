# Cognify: An Adaptive Learning System For Neurodiverse Users

> **University Capstone Project** | North South University (ECE Dept.) | Supervised by **Dr. Shahnewaz Siddique** | Built by a team of 3

Cognify is an AI-powered, adaptive cognitive learning and behavioral data-collection platform designed for neurodiverse (ASD) students. It personalizes learning tasks in real time across 8 cognitive domains, adapts UI/sensory load to prevent cognitive overload, tracks mastery using Deep Knowledge Tracing (DKT), and generates clinical/parent session summaries.

---

## Key Features

- **Cognitive Profile Onboarding:** 8-question caregiver/student intake quiz that classifies learners into profiles (`routine-seeking`, `attention-variable`, `working-memory-limited`, `sensory-hypersensitive`) and initializes per-domain mastery states.
- **3-Stage Adaptive Engine:**
  - **Cold Start & Diagnostic Protocol:** Structured baseline assessment across all 8 cognitive domains.
  - **ML Recommendation Engine:** Transformer-based next-domain and difficulty recommender (`backend/ml_inference_V2.py`).
  - **Frustration & Meltdown Gating:** Deterministic safety rules (`backend/adaptive_logic.py`) that detect frustration/fatigue and switch to recovery domains (`Sensory Processing`, `Emotional Regulation`) at lower difficulty.
- **Dynamic Task Generation:** Generates tailored multiple-choice tasks via CraftX API (Gemini 2.5 Flash) with `TaskBank` caching and deduplication (`backend/task_agent.py`).
- **Deep Knowledge Tracing (DKT):** PyTorch EA-DKT LSTM model (`backend/knowledge_state_updater.py`) updates student mastery scores across all 8 domains after every session.
- **UI & Sensory Adaptation:** Dynamically adjusts visual stimuli, timer visibility, color mode (`calm` vs `normal`), and encouragement frequency based on student context.
- **Session Analytics & Reports:** Tracks response time, idle time, attention drops, hints, and fatigue index, producing end-of-session clinical insights.

---

## 8 Cognitive Domains

| Domain | Sensory Load | Focus Area |
| :--- | :---: | :--- |
| **Attention** | 2 | Sustained & selective focus |
| **Memory** | 1 | Working & short-term recall |
| **Language** | 1 | Comprehension & vocabulary |
| **Executive Function** | 2 | Planning, sequencing & logic |
| **Social Cognition** | 2 | Emotion & social cue recognition |
| **Sensory Processing** | 3 | Calm sensory regulation (Recovery) |
| **Motor Skills** | 1 | Fine-motor & coordination tasks |
| **Emotional Regulation** | 3 | Self-regulation & coping (Recovery) |

---

## Tech Stack

- **Backend:** Python 3.13+, FastAPI, Uvicorn, SQLAlchemy, Pydantic, PostgreSQL (`psycopg2-binary`), PyTorch, NumPy
- **Frontend:** TypeScript, React 19, TanStack Start & TanStack Router, TanStack React Query, Tailwind CSS v4, Radix UI, Recharts, Vite
- **AI / ML:** Custom Transformer Recommender (`ml_inference_V2.py`), EA-DKT LSTM (`knowledge_state_updater.py`), CraftX API (Gemini 2.5 Flash)

---

## Project Structure

```text
├── backend/
│   ├── main.py                     # FastAPI app, CORS, and REST API endpoints
│   ├── database.py                 # SQLAlchemy engine & session management
│   ├── models.py                   # 12 ORM models (students, sessions, task_attempts, etc.)
│   ├── schemas.py                  # Pydantic request/response schemas
│   ├── registration.py             # Student registration & cognitive profile quiz
│   ├── adaptive_logic.py           # Deterministic rules, frustration & meltdown triggers
│   ├── ml_inference_V2.py          # ML next-task & difficulty recommendation engine
│   ├── task_agent.py               # LLM task generation & TaskBank caching
│   ├── knowledge_state_updater.py  # Post-session EA-DKT mastery updater
│   ├── session_summary.py          # Clinical/parent session summary generator
│   └── requirements.txt            # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── routes/                 # File-based routes (auth, dashboard, session, etc.)
│   │   ├── components/             # Shared navigation, footer, and UI primitives
│   │   └── lib/api.ts              # Typed API client
│   ├── package.json
│   └── vite.config.ts
├── ml/                             # Synthetic data generation, preprocessing & model training
└── PROJECT_REPORT.md               # Detailed technical analysis report
```

---

## Getting Started

### Prerequisites
- Python 3.11+
- Node.js 20+ (or Bun)
- PostgreSQL database (e.g., Neon or local PostgreSQL)
- CraftX API key (for dynamic LLM task generation)

### 1. Backend Setup

```bash
cd backend
python -m venv venv
# Windows:
.\venv\Scripts\Activate.ps1
# macOS/Linux:
# source venv/bin/activate

pip install -r requirements.txt
pip install torch requests
```

Create a `.env` file in `backend/`:
```env
DATABASE_URL=postgresql://user:password@host:5432/cognify
CRAFTX_API_KEY=your_craftx_api_key
```

Run the FastAPI server:
```bash
uvicorn main:app --reload --port 8000
```
API docs will be available at `http://localhost:8000/docs`.

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```
The app will be available at `http://localhost:5173` (or the port shown by Vite).

---

## Team & Supervision

This project was developed as a **University Capstone Project** at **North South University (ECE Department)** under the supervision of **Dr. Shahnewaz Siddique**.

- **Member 1** — *Role / GitHub*
- **Member 2** — *Role / GitHub*
- **Member 3** — *Role / GitHub*

---

## License

*Add your chosen license here (e.g., MIT).*
