# Agentic Backend + Thin Client Architecture

## Purpose

This document describes the practical architecture we should use for the agentic part of Auto Deck:

- Streamlit is a thin client only
- All intelligence lives in backend APIs
- The backend owns conversation state, intent resolution, orchestration, overrides, and PPT generation

It also maps that target shape against the code that already exists today.

## Current Reality

The current implementation already points in the right direction:

- Streamlit calls backend APIs rather than importing backend modules directly
- The backend already owns orchestration through the v2 agent pipeline
- The backend already owns AI-assisted planning, commentary generation, and PPT generation

Current key files:

- [backend/streamlit_app.py](/home/harsh/Projects-TSM/Auto_deck/backend/streamlit_app.py)
- [backend/app/api/v2/agent_controller.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/api/v2/agent_controller.py)
- [backend/app/agents/orchestrator.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/agents/orchestrator.py)
- [backend/app/agents/ppt_agent.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/agents/ppt_agent.py)
- [backend/app/tools/ingest_tool.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/tools/ingest_tool.py)
- [backend/app/tools/viz_tool.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/tools/viz_tool.py)
- [backend/app/tools/ppt_tool.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/tools/ppt_tool.py)

## Core Principle

Streamlit should never contain business logic, orchestration logic, LLM calls, or backend imports.

Streamlit should only:

- render UI
- collect user input
- store temporary UI state in `st.session_state`
- call backend APIs
- rerun and re-render based on backend responses

The backend should own:

- conversation agent behavior
- intent extraction
- field completeness checks
- section planning
- override merging
- preview generation
- final pipeline execution
- job lifecycle

## Ownership Split

## Streamlit Owns

- `st.session_state.session_id`
- `st.session_state.phase`
- `st.session_state.chat_history`
- `st.session_state.preview_sections`
- `st.session_state.pending_overrides`
- chat rendering
- preview editor rendering
- generate button / polling UX
- download button
- a single thin API client module

Streamlit should know only the backend base URL.

It should not import:

- `app.services.*`
- `app.agents.*`
- `AiService`
- LLM SDKs
- orchestration code

## Backend Owns

- `ConversationAgent`
- `ChatSession` persistence
- resolved intent state
- confirmation flow
- preview generation
- structure patch handling
- override merging
- full generation pipeline
- job execution and artifact creation

## Recommended Target Structure

```text
backend/app/
├── api/
│   └── v2/
│       ├── agent_controller.py
│       └── chat_controller.py
├── agents/
│   ├── orchestrator.py
│   ├── ppt_agent.py
│   └── conversation_agent.py
├── models/
│   └── chat_session_model.py
├── repositories/
│   └── chat_session_repository.py
├── schemas/
│   ├── agent_schema.py
│   └── chat_schema.py
└── services/
    └── chat_session_service.py

streamlit_app/
├── app.py
└── api_client.py
```

## Current Flow

Today the flow is:

```text
Streamlit
  ->
upload file to /api/v2/agent/upload
  ->
submit request to /api/v2/agent/generate
  ->
backend runs run_agent_pipeline(...)
  ->
data profiling
  ->
chart recommendation
  ->
AI section recommendations
  ->
AI commentary generation
  ->
PPT payload assembly
  ->
PPT engine generation
  ->
poll /api/v2/agent/jobs/{job_id}
  ->
download PPT
```

This is already backend-driven, but it is not yet conversation-driven.

## Target Conversation Flow

The new thin-client flow should be:

```text
Streamlit chat UI
  ->
POST /api/v2/chat/sessions
  ->
session created
  ->
POST /api/v2/chat/sessions/{session_id}/messages
  ->
ConversationAgent updates session and returns reply + phase
  ->
POST /api/v2/chat/sessions/{session_id}/confirm
  ->
backend triggers structure preview generation
  ->
GET /api/v2/chat/sessions/{session_id}/preview
  ->
Streamlit renders editable preview
  ->
PATCH /api/v2/chat/sessions/{session_id}/structure
  ->
backend updates overrides/session state
  ->
POST /api/v2/chat/sessions/{session_id}/generate
  ->
backend launches full pipeline job
  ->
GET /api/v2/agent/jobs/{job_id}
  ->
GET /api/v2/agent/jobs/{job_id}/download
```

## API Client Shape

Streamlit should use one helper file only, for example:

`streamlit_app/api_client.py`

Responsibilities:

- `create_session()`
- `send_message(session_id, content)`
- `confirm_intent(session_id)`
- `get_preview(session_id)`
- `patch_structure(session_id, overrides)`
- `generate(session_id)`
- `poll_job(job_id)`
- `download_ppt(job_id)`

This module should contain no business logic and no AI logic.

## Backend Components Needed

## 1. Chat Controller

New file:

- `backend/app/api/v2/chat_controller.py`

Endpoints:

- `POST /api/v2/chat/sessions`
- `POST /api/v2/chat/sessions/{session_id}/messages`
- `POST /api/v2/chat/sessions/{session_id}/confirm`
- `GET /api/v2/chat/sessions/{session_id}/preview`
- `PATCH /api/v2/chat/sessions/{session_id}/structure`
- `POST /api/v2/chat/sessions/{session_id}/generate`

## 2. Conversation Agent

New file:

- `backend/app/agents/conversation_agent.py`

Responsibilities:

- process chat turns
- extract structured intent from user messages
- determine whether enough information is present
- ask clarification questions when required
- return a backend-generated assistant reply
- advance `phase`

## 3. Chat Session Model

New persistence is needed for:

- `session_id`
- `phase`
- `chat_history`
- `resolved_intent`
- `pending_overrides`
- `preview_job_id`
- `final_job_id`

Recommended approach:

- do not persist `preview_sections` directly on the session
- store a pointer to the preview job instead
- read preview content from the corresponding `AgentJob.result_payload`

This keeps preview data in one place and avoids duplication between session state
and job state.

Suggested shape:

```python
class ChatSessionModel(Base):
    ...
    preview_job_id: Mapped[str | None] = mapped_column(
        String,
        ForeignKey("agent_jobs.id"),
        nullable=True,
    )
    final_job_id: Mapped[str | None] = mapped_column(
        String,
        ForeignKey("agent_jobs.id"),
        nullable=True,
    )
```

This should live in the database, not only in memory.

## 4. Session Service / Repository

The backend should centralize session mutation logic so that:

- chat updates
- preview edits
- override merges
- generate calls

all operate on one consistent session record.

## 5. Existing Orchestrator Reuse

The existing [orchestrator.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/agents/orchestrator.py:1) should remain the execution backbone.

Recommended usage:

- `confirm_intent` triggers `structure_only` mode
- `generate` triggers `full` mode

This keeps the investment in the current pipeline and avoids duplicating planning logic.

## Session Phases

Suggested phases:

- `collecting`
- `confirming`
- `previewing`
- `generating`
- `done`
- `failed`

Streamlit only renders based on phase.
The backend decides phase transitions.

## Important Constraint

The current `agent_controller.py` stores jobs in an in-memory `_jobs` dictionary.

That is acceptable for local development, but chat sessions should not follow the same pattern long-term.

Why:

- server restarts lose state
- multiple workers will not share session memory
- preview and chat state become fragile

Recommendation:

- job storage can stay in memory temporarily during development
- chat session state should move to DB earlier

## What We Can Reuse Immediately

- v2 job endpoints in [agent_controller.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/api/v2/agent_controller.py:1)
- request/override schemas in [agent_schema.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/schemas/agent_schema.py:1)
- rule-based profiling in [ingest_tool.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/tools/ingest_tool.py:1)
- chart recommendation in [viz_tool.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/tools/viz_tool.py:1)
- PPT generation in [ppt_tool.py](/home/harsh/Projects-TSM/Auto_deck/backend/app/tools/ppt_tool.py:1)
- AI recommendation and commentary flow through the orchestrator

## What Needs To Be Added

- persistent `AgentJob` model + repository
- chat session schema
- chat session model + repository
- chat session service
- chat controller
- conversation agent
- preview retrieval and patch APIs
- thin Streamlit API client
- Streamlit app rewrite into a phase-based render loop

## Recommended Build Order

1. `AgentJobModel` + repository
   Replace the in-memory `_jobs` dictionary first so later chat/session work can
   point to stable persisted jobs.
2. `ChatSessionModel` + repository + `chat_session_service.py`
   Add session persistence and keep all session mutation logic in one service layer.
3. `ConversationAgent`
   Build and test it in isolation before wiring it into FastAPI.
4. `chat_controller.py`
   Add the session/message/confirm/preview/patch/generate endpoints.
5. `streamlit_app/api_client.py`
   Keep this as a thin HTTP wrapper only.
6. Streamlit phase-gated render loop
   Render `collecting -> confirming -> previewing -> generating -> done -> failed`
   based entirely on API responses and `st.session_state`.
7. Preview editor panel
   Add this last, since it becomes straightforward once `GET /preview` and
   structure patching already work.

## Recommended Todo Additions

```yaml
- id: streamlit-api-client
  content: Create streamlit_app/api_client.py — thin httpx wrapper with create_session, send_message, confirm_intent, get_preview, patch_structure, generate, poll_job, download_ppt. No business logic, no AI imports.
  status: pending

- id: streamlit-app-shell
  content: Rewrite streamlit_app/app.py as a pure render loop — phase-gated layout (chat view vs preview editor vs generating vs done), all data from session_state populated via api_client calls only.
  status: pending

- id: conversation-agent-backend
  content: Create app/agents/conversation_agent.py and move all conversation intelligence to the backend. Streamlit must never call AI code directly.
  status: pending

- id: chat-controller
  content: Create app/api/v2/chat_controller.py with session create, message send, confirm, preview fetch, structure patch, and generate endpoints.
  status: pending

- id: chat-session-persistence
  content: Create ChatSession model/repository/service to persist phase, chat history, resolved intent, overrides, preview_job_id, and final_job_id.
  status: pending

- id: agent-job-persistence
  content: Create AgentJob model/repository and replace the in-memory _jobs store so preview and final generation can reference persisted job results.
  status: pending
```

## Summary

This architecture is feasible with the current codebase and is a natural evolution of what already exists.

The backend already owns the hard parts:

- orchestration
- AI usage
- tool execution
- PPT generation

The missing piece is not capability, but structure:

- move conversation into backend
- add persistent session management
- reduce Streamlit to a pure API-driven UI shell

That gives a cleaner separation of concerns, a more stable product shape, and a much easier path to future frontend changes.
