# Auto Deck

Auto Deck is an AI-assisted presentation builder that turns structured input into editable slide decks and downloadable PowerPoint files. It combines a Vue 3 slide-building interface with a FastAPI backend, AI recommendation services, data profiling tools, and a Python PPT generation engine.

The project is built for workflows where a user wants to move quickly from an intent such as "quarterly revenue analysis for stakeholders" to a structured deck with recommended sections, chart/table layouts, commentary, and a generated `.pptx` artifact.

## What It Does

Auto Deck supports two main ways to create presentations:

1. Guided frontend builder
   - Define presentation intent, audience, tone, and design preferences.
   - Get AI-generated section recommendations.
   - Organize sections and slides.
   - Build slides with charts, tables, text, and uploaded/template-based layouts.
   - Preview the deck.
   - Generate and download a PowerPoint file.

2. Agentic data-to-deck pipeline
   - Upload a CSV or Excel file.
   - Ask for a presentation in natural language.
   - Let the backend profile data, choose visualizations, plan sections, generate commentary, and produce a PPT.
   - Poll an async job endpoint and download the completed deck.

The app also includes:

- Template management and PPT template upload support.
- AI commentary generation for chart/table/text slides.
- Built-in fallback recommendations when no AI API key is configured.
- SQLite-backed persistence for reports, sections, templates, drafts, and generated reports.
- A Streamlit test harness for the agent pipeline.

## Architecture: Agentic Backend + Thin Client

Auto Deck follows a strict **Agentic Backend + Thin Client** architecture. The intelligence, conversational state, and presentation logic are centralized in the backend, while clients (Vue and Streamlit) remain lightweight and purely focused on UI rendering.

### The Thin Client Pattern
- **Streamlit / Vue Frontend**: Acts as a presentation layer. It captures user inputs, manages local UI state, and calls backend APIs. It does not import backend modules, manage AI logic, or handle complex orchestration.
- **Backend Ownership**: The FastAPI backend is entirely responsible for:
  - Agent conversation state and intent resolution.
  - Section planning and override merging.
  - Generating structure previews and the final `.pptx` pipeline.

### AI Agents and Pipeline Orchestration
The heart of the automated presentation builder is the **Agent Orchestrator** (`backend/app/agents/orchestrator.py`), which manages the AI pipeline in two modes: `structure_only` and `full`.

1. **Conversation Agent**: (In progress) Processes chat interactions, resolves user intent, determines if enough info is provided, and advances the presentation generation phase.
2. **Orchestrator Pipeline**:
   - **Data Profiling**: Uses the **Ingest Tool** to read uploaded data (CSV/XLSX or inline JSON), extract types, detect patterns, and determine primary X/Y axes automatically.
   - **Visualization**: The **Viz Tool** evaluates the data profile and recommends the best chart type (e.g., stacked bar, pie, combo) for each specific dataset.
   - **Planning (AI Planner)**: Calls the AI Service to map out presentation sections, titles, and layout templates based on the user's audience and tone intent.
   - **Insight Generation**: The AI Service creates contextual slide commentary for the selected charts and tables.
   - **PPT Generation**: The **PPT Engine** (`ppt_tool.py`) renders the exact `.pptx` slides natively using `python-pptx` and saves the artifact.

### Agentic Flow Example
```text
Streamlit chat UI / Vue Frontend
  -> POST /api/v2/chat/sessions (create session)
  -> POST /api/v2/chat/sessions/{id}/messages (extract structured intent)
  -> PATCH /api/v2/chat/sessions/{id}/structure (confirm/edit sections)
  -> POST /api/v2/chat/sessions/{id}/generate
     (Backend runs Ingest -> Viz -> Plan -> Insight -> PPT tools)
  -> GET /api/v2/agent/jobs/{id}/download
```

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Vue 3, TypeScript, Vite |
| UI/state | Tailwind CSS, shadcn-vue/Reka UI, Pinia, Vue Router |
| Backend | FastAPI, Pydantic, SQLAlchemy asyncio |
| Database | SQLite via `aiosqlite` by default |
| PPT generation | `python-pptx`, Open XML helpers, custom PPT engine |
| Data processing | pandas, numpy, openpyxl |
| AI provider | NVIDIA NIM through the OpenAI-compatible client |
| Optional test UI | Streamlit |

## Repository Structure

```text
Auto_deck/
├── backend/
│   ├── app/
│   │   ├── api/                 # FastAPI controllers
│   │   │   ├── v1/              # reports, sections, templates, AI, PPT generation
│   │   │   └── v2/              # agent upload/generate/jobs API
│   │   ├── agents/              # agent orchestration and PPT payload assembly
│   │   ├── core/                # config, database, dependencies, exceptions
│   │   ├── models/              # SQLAlchemy models
│   │   ├── ppt_engine/          # PowerPoint generation engine and templates
│   │   ├── repositories/        # database access layer
│   │   ├── schemas/             # Pydantic request/response models
│   │   ├── services/            # business logic
│   │   └── tools/               # data ingest, visualization, PPT helper tools
│   ├── streamlit_app.py         # single-page agent pipeline tester
│   ├── test_ui.py               # extended Streamlit/MCP-style test UI
│   ├── pyproject.toml           # backend dependencies
│   └── .env.example             # AI provider environment example
├── frontend/
│   ├── src/
│   │   ├── components/          # layout, builder, shared, and UI components
│   │   ├── pages/               # dashboard, wizard steps, builder, output
│   │   ├── stores/              # Pinia stores
│   │   ├── lib/                 # API helpers, schema/layout mapping
│   │   ├── router/              # Vue Router routes and guards
│   │   └── types/               # TypeScript interfaces
│   ├── package.json
│   └── README.md                # detailed frontend UI documentation
├── data/
│   └── output_ppt/              # generated PPT artifacts
└── docs/                        # architecture notes and data input guides
```

## Prerequisites

- Python 3.11 or newer
- Node.js and npm
- `uv` recommended for the backend, or standard `venv`/`pip`
- Optional: NVIDIA API key for live AI recommendations and commentary

## Environment Variables

Create a backend environment file from the example:

```bash
cd backend
cp .env.example .env
```

Important values:

```env
NVIDIA_API_KEY=nvapi-your-key

# Optional overrides
NVIDIA_BASE_URL=https://integrate.api.nvidia.com/v1
NVIDIA_MODEL=meta/llama-3.1-8b-instruct
NVIDIA_MAX_TOKENS=1024
NVIDIA_TEMPERATURE=0.7
```

If `NVIDIA_API_KEY` is not set, the backend still runs. AI recommendations and commentary fall back to built-in deterministic defaults.

The frontend uses this optional variable:

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

If it is not set, the frontend defaults to `http://localhost:8000/api/v1`.

## Getting Started

### 1. Start the Backend

Using `uv`:

```bash
cd backend
uv sync
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Using `venv` and `pip`:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Backend URLs:

- Health check: `http://localhost:8000/health`
- API docs: `http://localhost:8000/docs`

On startup, the backend creates the SQLite database tables automatically and seeds demo data if the database is empty.

### 2. Start the Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open:

```text
http://localhost:5173
```

### 3. Generate a Presentation from the UI

1. Go to the dashboard.
2. Click the create/new presentation action.
3. Enter presentation type, audience, tone, and design preferences.
4. Review AI recommendations.
5. Organize sections and slides.
6. Add chart/table/text data in the builder.
7. Preview the deck.
8. Generate and download the PowerPoint file.

Generated files are written under:

```text
data/output_ppt/
```

## Optional: Run the Streamlit Agent Tester

The Streamlit tester is useful for quickly testing the backend's upload-to-PPT agent flow.

Install optional Streamlit requirements:

```bash
cd backend
uv pip install -r requirements-dev.txt
```

Or, inside an activated virtual environment:

```bash
pip install -r requirements-dev.txt
```

Run it:

```bash
streamlit run streamlit_app.py
```

The Streamlit app expects the FastAPI backend to be running at:

```text
http://127.0.0.1:8000
```

## Main Backend APIs

### Health

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Check backend status and version |

### AI

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/v1/ai/recommendations` | Generate recommended deck sections |
| `POST` | `/api/v1/ai/commentary` | Generate slide commentary |

### Reports, Sections, Templates

| Method | Path | Purpose |
| --- | --- | --- |
| `GET/POST` | `/api/v1/reports` | List or create reports |
| `GET/PUT/DELETE` | `/api/v1/reports/{report_id}` | Manage one report |
| `GET/PATCH/DELETE` | `/api/v1/sections/{section_id}` | Manage sections |
| `GET/POST` | `/api/v1/templates` | List or create templates |
| `GET/PATCH/DELETE` | `/api/v1/templates/{template_id}` | Manage one template |
| `POST` | `/api/v1/templates/{template_id}/ppt` | Attach a `.pptx` template |
| `GET` | `/api/v1/templates/{template_id}/slides` | Inspect uploaded template slides |

### PPT Generation

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/v1/generation/generate` | Generate from a stored report id |
| `POST` | `/api/v1/generation/generate-custom` | Generate from frontend/custom JSON |
| `GET` | `/api/v1/generation/download/{file_id}` | Download generated PPT |

### Agent Pipeline

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/v2/agent/upload` | Upload CSV/XLSX data |
| `POST` | `/api/v2/agent/generate` | Start an async agent generation job |
| `GET` | `/api/v2/agent/jobs/{job_id}` | Poll job status/result |
| `GET` | `/api/v2/agent/jobs/{job_id}/download` | Download agent-generated PPT |

## Frontend Routes

| Path | Page |
| --- | --- |
| `/` | Dashboard |
| `/create` | Presentation intent form |
| `/recommendations` | AI section recommendations |
| `/sections` | Section and slide organizer |
| `/builder` | Main slide builder |
| `/templates` | Template library |
| `/templates/upload` | PPT template upload |
| `/preview` | Preview and generate |
| `/output` | Download/share/version output screen |

## Data Input

The slide builder accepts JSON and CSV-style data for charts and tables. Common shapes include:

Chart:

```json
{
  "x_axis": ["Q1", "Q2", "Q3", "Q4"],
  "y_axis": [120, 150, 180, 210],
  "label": "Revenue ($M)"
}
```

Multi-series chart:

```json
{
  "type": "line",
  "x_axis": ["Q1", "Q2", "Q3", "Q4"],
  "series": [
    { "label": "Revenue", "data": [120, 150, 180, 210] },
    { "label": "Profit", "data": [40, 55, 70, 90] }
  ]
}
```

Table:

```json
{
  "headers": ["Metric", "Current", "% Change"],
  "rows": [
    ["Revenue", "$45.2M", "+12%"],
    ["EBITDA", "$18.1M", "+8%"]
  ]
}
```

More examples are documented in `docs/data-input-guide.md`.

## Development Commands

Backend:

```bash
cd backend
uv run uvicorn app.main:app --reload
uv run pytest
uv run ruff check .
```

Frontend:

```bash
cd frontend
npm run dev
npm run build
npx vue-tsc --noEmit
```

## Notes and Troubleshooting

- Run backend commands from the `backend/` directory so `.env` and the `app` package resolve correctly.
- If the frontend cannot reach the backend, confirm FastAPI is running on port `8000` and CORS allows `http://localhost:5173`.
- If AI output is generic, check `NVIDIA_API_KEY`. Without it, fallback section/commentary logic is used.
- If generated downloads fail after a backend restart, regenerate the deck. Download lookup is backed by in-memory file metadata for the current process.
- If PowerPoint generation fails, inspect the response details from `/api/v1/generation/generate-custom` or the job result from `/api/v2/agent/jobs/{job_id}`.
- Uploaded files and generated decks are stored locally under the configured `data/uploads`, `data/template_decks`, and `data/output_ppt` paths.

## Useful Documentation

- `frontend/README.md` — detailed frontend UI, route, and component guide.
- `docs/data-input-guide.md` — chart/table JSON and CSV input formats.
- `docs/agentic_backend_thin_client_architecture.md` — notes on the backend-owned agent architecture.
# Autodeck
# Autodeck
