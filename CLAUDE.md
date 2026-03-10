# CLAUDE.md — Autonomous Researcher

This file provides guidance for AI assistants working in this codebase.

---

## Project Overview

**Autonomous Researcher** is a full-stack AI agent system that conducts scientific research autonomously. It decomposes a high-level hypothesis or research task into sub-experiments, delegates them to independent AI agents that run Python code in cloud GPU sandboxes (Modal), and synthesizes results into an academic-style paper.

**Core capabilities:**
- Single-agent mode: one researcher agent verifies a hypothesis end-to-end
- Orchestrator mode: a principal investigator spawns multiple parallel researcher agents
- Real-time streaming UI showing agent thoughts, tool calls, and code execution output
- Supports both Google Gemini 3 Pro and Anthropic Claude Opus 4.5 as LLMs

---

## Repository Structure

```
autonomous-researcher/
├── main.py              # CLI entry point (single + orchestrator modes)
├── agent.py             # Single researcher agent (Modal sandbox + LLM)
├── orchestrator.py      # Multi-agent orchestration logic
├── api_server.py        # FastAPI web server (serves frontend + REST API)
├── insights.py          # Lightweight sidebar summarizer agent
├── logger.py            # Rich-based logging utilities
├── run_app.py           # One-command local dev launcher
├── experiment.py        # Scratch file for Modal GPU experiments
├── requirements.txt     # Python dependencies
├── Dockerfile           # Multi-stage Docker build (Node + Python)
├── railway.json         # Railway.app deployment config
├── .env.example         # Required environment variables template
├── api_guide.md         # REST API endpoint documentation
├── modal_guide.md       # Modal GPU infrastructure guide
├── gemini_3_pro_guide.md # Gemini model integration reference
└── frontend/
    ├── src/
    │   ├── App.tsx                    # Root React component
    │   ├── main.tsx                   # React entry point
    │   ├── index.css                  # Tailwind CSS imports
    │   ├── components/
    │   │   ├── LabNotebook.tsx        # Main research notebook UI
    │   │   ├── FindingsRail.tsx       # Sidebar with agent summaries
    │   │   ├── CredentialPrompt.tsx   # API key input UI
    │   │   ├── Console.tsx            # Log viewer component
    │   │   ├── StreamingMarkdown.tsx  # Real-time markdown renderer
    │   │   ├── StatusBadge.tsx        # Agent status indicator
    │   │   └── Notebook/              # Notebook sub-components
    │   └── lib/
    │       ├── api.ts                 # API client (fetch + SSE streaming)
    │       ├── useExperiment.ts       # Core state management hook
    │       └── utils.ts               # Shared utilities
    ├── package.json
    ├── tsconfig.json
    ├── vite.config.ts
    ├── tailwind.config.js
    └── index.html
```

---

## Tech Stack

### Backend (Python 3.11+)
| Library | Purpose |
|---|---|
| `anthropic` | Claude API client (Opus 4.5 with extended thinking) |
| `google-genai` | Gemini API client (Gemini 3 Pro with thinking mode) |
| `modal` | Serverless GPU sandbox for running agent code |
| `fastapi` + `uvicorn` | REST API server with SSE streaming |
| `python-dotenv` | Environment variable loading |
| `rich` | Terminal output formatting |

### Frontend (TypeScript)
| Library | Purpose |
|---|---|
| React 19 | UI framework |
| Vite 7 | Build tool and dev server |
| TailwindCSS 4 | Utility-first styling |
| framer-motion | Animations |
| react-markdown + remark-gfm | Markdown rendering |
| lucide-react | Icon set |

---

## Environment Setup

### Required API Keys

Copy `.env.example` to `.env` and fill in all values:

```bash
cp .env.example .env
```

```
GOOGLE_API_KEY=...        # Gemini 3 Pro access
ANTHROPIC_API_KEY=...     # Claude Opus 4.5 access
MODAL_TOKEN_ID=...        # Modal GPU sandbox authentication
MODAL_TOKEN_SECRET=...    # Modal GPU sandbox authentication
```

All four keys are required for full functionality. The `--test-mode` CLI flag bypasses LLM and GPU calls for dry runs.

---

## Development Workflows

### Local Development (Recommended)

```bash
python run_app.py
```

This single command:
1. Creates a Python virtual environment if needed
2. Installs `requirements.txt`
3. Starts the FastAPI backend on `http://localhost:8000`
4. Starts the Vite dev server on `http://localhost:5173`
5. Opens a browser tab to the frontend

### CLI Usage

**Single agent mode** (one researcher, one hypothesis):
```bash
python main.py "Does batch normalization improve convergence on CIFAR-10?" \
  --mode single \
  --gpu any \
  --model gemini-3-pro-preview
```

**Orchestrator mode** (multiple parallel agents):
```bash
python main.py "Investigate the effect of learning rate schedules on transformer training" \
  --mode orchestrator \
  --num-agents 3 \
  --max-rounds 3 \
  --model gemini-3-pro-preview
```

**Test/dry run** (no LLM or GPU calls):
```bash
python main.py "Any hypothesis" --mode orchestrator --test-mode
```

### Frontend Development Only

```bash
cd frontend
npm install
npm run dev      # Dev server at http://localhost:5173
npm run build    # Production build to frontend/dist/
npm run lint     # ESLint check
```

---

## Architecture

### Agent Lifecycle

1. **Orchestrator** receives a research task via CLI or HTTP
2. Orchestrator LLM decomposes task into N hypotheses/sub-experiments
3. Each hypothesis is handed to a **Researcher Agent** (`agent.py`)
4. The agent runs in a loop:
   - Sends hypothesis + context to LLM (Gemini or Claude)
   - LLM returns thinking trace + tool calls
   - Agent executes tool calls in a persistent **Modal sandbox** (GPU-enabled)
   - Results are fed back to LLM for next iteration
5. Agent streams structured events back to caller
6. Orchestrator collects all results and asks LLM to synthesize a paper

### Streaming Event Protocol

All long-running operations stream newline-delimited structured events prefixed with `::EVENT::`:

```
::EVENT:: {"type": "AGENT_THOUGHT", "content": "...", "agent_id": "..."}
::EVENT:: {"type": "AGENT_TOOL", "tool_name": "run_code", "input": {...}}
::EVENT:: {"type": "AGENT_TOOL_RESULT", "output": "..."}
::EVENT:: {"type": "AGENT_STREAM", "delta": "..."}
```

The frontend `useExperiment.ts` hook consumes these via Server-Sent Events (SSE) and updates React state per agent.

### Modal Sandbox Model

- Each agent run gets **one persistent Modal sandbox** for the duration of the experiment
- Code is executed via `sandbox.exec()` calls - the sandbox maintains state between calls
- GPU type is configurable (`any`, `T4`, `A100`, etc.)
- Sandboxes are terminated after the agent finishes

### Credential Flow

1. User enters API keys in `CredentialPrompt.tsx`
2. Keys are stored in browser `localStorage`
3. Keys are sent as HTTP headers (`X-Google-Api-Key`, `X-Anthropic-Api-Key`, etc.) with each request
4. `api_server.py` extracts keys from headers, falling back to server `.env`
5. Keys are passed to agent/orchestrator subprocesses via environment variables

---

## API Reference

Full docs in `api_guide.md`. Key endpoints:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/health` | Health check (returns `{"status": "ok"}`) |
| `POST` | `/api/experiments/single/stream` | Stream single-agent experiment |
| `POST` | `/api/experiments/orchestrator/stream` | Stream multi-agent orchestration |
| `POST` | `/api/agents/summarize` | Summarize agent findings to markdown |
| `GET` | `/api/credentials/status` | Check which credentials are available |
| `POST` | `/api/credentials/update` | Update `.env` file on server |

Streaming endpoints return `text/event-stream` with `::EVENT::` prefixed JSON lines.

---

## Deployment

### Railway (Recommended)

1. Push to GitHub
2. Connect repo to [Railway](https://railway.app)
3. Add all four environment variables in Railway dashboard
4. Railway auto-detects `Dockerfile` and `railway.json`
5. App is served on the assigned Railway URL

The `Dockerfile` is a multi-stage build:
- **Stage 1** (Node.js): Builds the React frontend to `frontend/dist/`
- **Stage 2** (Python 3.11): Installs Python deps, copies built frontend, runs `api_server.py`

In production, `api_server.py` serves the built frontend as static files from `/` and the API from `/api/*`.

### Docker Locally

```bash
docker build -t autonomous-researcher .
docker run -p 8000:8000 \
  -e GOOGLE_API_KEY=... \
  -e ANTHROPIC_API_KEY=... \
  -e MODAL_TOKEN_ID=... \
  -e MODAL_TOKEN_SECRET=... \
  autonomous-researcher
```

---

## Key Conventions

### Python

- **No formal test suite** exists — integration testing is done via `--test-mode` CLI flag
- LLM clients are instantiated fresh per request/run (not shared global state)
- All agent output is streamed — avoid buffering large outputs
- Use `logger.py` helpers (`log_info`, `log_error`, etc.) for terminal output, not bare `print()`
- Strip ANSI escape codes from sandbox output before sending to frontend (see `agent.py`)
- Agent tool results should be JSON-serializable

### Frontend

- State management lives in `useExperiment.ts` — do not scatter state across components
- `AgentState` interface tracks: `hypothesis`, `status`, `logs`, `steps`, `insights` per agent
- `OrchestratorState` tracks: `thoughts`, `plan`, `synthesizedPaper`, `timeline`
- Streaming is consumed with `fetch` + `ReadableStream` (not EventSource) to support POST bodies
- All API calls go through `lib/api.ts` — do not call `fetch` directly in components
- Tailwind utility classes only — no custom CSS files beyond `index.css`

### Git

- Active development branch: `claude/add-claude-documentation-xcPnP`
- Main branches: `master` (local), `main` (remote origin)
- Commit messages are imperative, present-tense descriptions

---

## Common Tasks

### Add a new LLM provider

1. Add the client library to `requirements.txt`
2. Add a new branch in `agent.py` in the LLM dispatch logic
3. Add the corresponding environment variable to `.env.example`
4. Update `api_server.py` to accept and forward the new API key header

### Add a new API endpoint

1. Add the route handler in `api_server.py`
2. Add the client function in `frontend/src/lib/api.ts`
3. Document the endpoint in `api_guide.md`

### Add a new frontend component

1. Create the component in `frontend/src/components/`
2. Import and compose it in the relevant parent component (usually `LabNotebook.tsx`)
3. If it needs shared state, read from/write to `useExperiment.ts` — do not add local state for shared concerns

### Change GPU type

Pass `--gpu` flag to CLI or update the `gpu` field in the experiment request body:
```bash
python main.py "..." --gpu A100
```

Valid values: `any`, `T4`, `L4`, `A10G`, `A100`, `H100`

---

## Files to Read First for Context

When working on a new task, read these files to orient yourself quickly:

1. `agent.py` — core agent loop, tool execution, Modal sandbox integration
2. `orchestrator.py` — multi-agent coordination and synthesis
3. `api_server.py` — all HTTP endpoints and credential handling
4. `frontend/src/lib/useExperiment.ts` — frontend state management
5. `frontend/src/lib/api.ts` — frontend-to-backend communication
