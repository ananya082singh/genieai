# GenieAI

AI-powered platform that helps engineering students generate unique final year project ideas, analyze difficulty and skill gaps, build week-by-week roadmaps, pick tech stacks, and evolve concepts from MVP to production.

## Features

- **Idea Generator (`/`)** — Generates 4 tailored project ideas based on your branch, skills, interests, domain focus, and difficulty level.
- **Difficulty Analyzer** — Evaluates any generated idea against your skills with a difficulty score, skill match percentage, missing skills list, estimated weeks, complexity breakdown, and recommendations.
- **Roadmap Generator (`/roadmap`)** — Creates a dynamic, project-specific weekly execution plan (6–12 weeks) with phases, tasks, milestones, and resources. Tracks completion progress locally in `localStorage`.
- **Tech Stack Recommender (`/stack`)** — Recommends technologies across frontend, backend, database, AI/ML, DevOps, and tooling based on project description, team size, timeline, and deployment target.
- **Idea Evolution (`/evolve`)** — Guides an idea step-by-step through four stages: **Base MVP → Add AI Layer → Add Real-time → Production Ready**.
- **Saved Ideas (`/saved`)** — Bookmark and manage favorite project ideas. *(Currently stored in memory on the backend; resets on server restart.)*
- **Browse & Filter (`/search`)** — Search and filter generated ideas by keyword, tech stack, and domain.
- **AI Assistant (`/chat`)** — Context-aware project mentor chat powered by Groq.
- **Dashboard (`/dashboard`)** — Overview of generated ideas, saved projects, aggregated skills, roadmap progress, and plain-text resume project export for completed projects.
- **Authentication (`/login`)** — JWT-based registration and login backed by PostgreSQL (Supabase), plus persistent dark/light theme switching.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, Vite 5, React Router 6, Zustand, Axios, Tailwind CSS, Lucide React, React Hot Toast |
| **Backend** | FastAPI, Uvicorn, Pydantic v2, Python-JOSE (JWT), bcrypt, psycopg2-binary |
| **AI / LLM** | Groq API (`openai/gpt-oss-120b`) |
| **Database** | PostgreSQL (Supabase) |
| **Deployment** | Frontend on Vercel, Backend on Render |

## Project Structure

```text
genieai/
├── backend/
│   ├── app/
│   │   ├── main.py                # FastAPI app, CORS, router registration, DB init
│   │   ├── models/schemas.py      # Pydantic request/response models
│   │   ├── routes/                # auth, ideas, roadmap, stack, saved, chat, evolution
│   │   ├── services/llm_service.py # Groq LLM integration
│   │   └── utils/                 # auth (JWT/bcrypt), database, user_store
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── layout/Sidebar.jsx
    │   │   └── ui/                # IdeaCard, DifficultyAnalyzer
    │   ├── pages/                 # Login, Dashboard, Generate, Roadmap, Stack, Evolve, Saved, Search, Chat
    │   ├── services/api.js        # Axios client & API helpers
    │   └── store/useStore.js      # Zustand global state
    ├── .env.development
    ├── .env.production
    └── vite.config.js
```

## Local Development Setup

### Prerequisites

- Node.js 18+ and npm
- Python 3.11+
- A [Groq API key](https://console.groq.com/)
- A PostgreSQL connection string (e.g., [Supabase](https://supabase.com/))

### 1. Clone the repository

```bash
git clone https://github.com/ananya082singh/genieai.git
cd genieai
```

### 2. Backend Setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create `backend/app/.env` (ignored by git):

```env
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=postgresql://user:password@host:port/dbname
JWT_SECRET_KEY=your_secret_key
```

Start the FastAPI server from `backend/` (pass `--env-file` so `app/.env` is loaded):

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000 --env-file app/.env
```

- API base URL: `http://127.0.0.1:8000`
- Health check: `http://127.0.0.1:8000/health`
- Interactive Swagger docs: `http://127.0.0.1:8000/docs`

### 3. Frontend Setup

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

- App URL: `http://localhost:3000`

`frontend/.env.development` is preconfigured with:

```env
VITE_API_URL=http://127.0.0.1:8000/api
```

## API Reference

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | API status and version |
| `GET` | `/health` | Health check |
| `POST` | `/api/auth/register` | Register a new user and return JWT |
| `POST` | `/api/auth/login` | Log in and return JWT |
| `GET` | `/api/auth/me` | Get authenticated user profile (`Bearer` token) |
| `POST` | `/api/ideas/generate` | Generate 4 tailored project ideas |
| `POST` | `/api/ideas/analyze-difficulty` | Analyze difficulty and skill gap for an idea |
| `POST` | `/api/roadmap/generate` | Generate a weekly execution roadmap |
| `POST` | `/api/stack/recommend` | Recommend a project tech stack |
| `GET` | `/api/saved/` | List saved ideas |
| `POST` | `/api/saved/` | Save an idea |
| `DELETE` | `/api/saved/{idea_id}` | Delete a saved idea |
| `POST` | `/api/chat/` | Send conversation history to the AI assistant |
| `POST` | `/api/evolution/step` | Generate guidance for one evolution stage |

## Deployment

### Backend (Render)

- **Root Directory:** `backend`
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- **Environment Variables:** `GROQ_API_KEY`, `DATABASE_URL`, `JWT_SECRET_KEY`

### Frontend (Vercel)

- **Root Directory:** `frontend`
- **Build Command:** `npm run build`
- **Output Directory:** `dist`
- **Environment Variable:** `VITE_API_URL=https://<your-render-service>.onrender.com/api`

CORS in `backend/app/main.py` allows `https://*.vercel.app`, `http://localhost:*`, and `http://127.0.0.1:*`.

## Notes

- **Secrets:** Never commit `.env` files. Rotate API keys and database passwords if they are ever exposed.
- **Groq model:** Uses `openai/gpt-oss-120b` in `backend/app/services/llm_service.py` (replaced the deprecated `llama-3.3-70b-versatile` model).
- **Saved ideas persistence:** `/api/saved/` currently uses an in-memory Python dictionary, while user accounts are stored persistently in PostgreSQL.
