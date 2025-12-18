# CLAUDE.md - AI Assistant Guide for Autonomous Researcher

This document provides comprehensive guidance for AI assistants working with the Autonomous Researcher codebase. It covers architecture, conventions, workflows, and best practices.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Codebase Structure](#codebase-structure)
4. [Key Components](#key-components)
5. [Development Workflows](#development-workflows)
6. [Configuration & Environment](#configuration--environment)
7. [API Structure](#api-structure)
8. [Frontend Architecture](#frontend-architecture)
9. [Code Conventions](#code-conventions)
10. [Common Tasks](#common-tasks)
11. [Debugging & Troubleshooting](#debugging--troubleshooting)

---

## Project Overview

**Autonomous Researcher** is an AI-powered research system that:
- Decomposes research objectives into individual experiments
- Spins up specialist researcher agents with GPU-enabled sandboxes
- Runs experiments in parallel using Modal infrastructure
- Synthesizes findings into coherent research papers

**Tech Stack:**
- **Backend**: Python 3.11+ (FastAPI, Modal, Google GenAI, Anthropic)
- **Frontend**: React 19 + TypeScript + Vite + TailwindCSS
- **Infrastructure**: Modal (for GPU sandboxes), Railway (deployment)
- **LLMs**: Gemini 3 Pro (default) or Claude Opus 4.5

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface                          │
│          (Web UI / CLI / API Endpoints)                     │
└─────────────────┬───────────────────────────────────────────┘
                  │
┌─────────────────▼───────────────────────────────────────────┐
│                   Orchestrator Agent                        │
│  - Decomposes research task into experiments               │
│  - Manages parallel execution of researcher agents          │
│  - Synthesizes results into research paper                  │
└─────────────────┬───────────────────────────────────────────┘
                  │
        ┌─────────┴─────────┬─────────────┐
        │                   │             │
┌───────▼────────┐  ┌──────▼──────┐  ┌──▼────────┐
│ Researcher     │  │ Researcher  │  │ Researcher│
│ Agent 1        │  │ Agent 2     │  │ Agent 3   │
└───────┬────────┘  └──────┬──────┘  └──┬────────┘
        │                  │             │
┌───────▼────────┐  ┌──────▼──────┐  ┌──▼────────┐
│ Modal Sandbox  │  │ Modal       │  │ Modal     │
│ (GPU-enabled)  │  │ Sandbox     │  │ Sandbox   │
└────────────────┘  └─────────────┘  └───────────┘
```

### Two Operating Modes

1. **Single Mode**: Run a single researcher agent for one hypothesis
   ```bash
   python main.py "Does label smoothing improve ViT-Base on CIFAR-10?" --mode single
   ```

2. **Orchestrator Mode**: Multi-agent system for complex research tasks
   ```bash
   python main.py "Characterize scaling laws for sparse attention" --mode orchestrator
   ```

---

## Codebase Structure

```
autonomous-researcher/
├── main.py                 # CLI entry point, argument parsing
├── agent.py                # Single researcher agent implementation
├── orchestrator.py         # Multi-agent orchestrator logic
├── api_server.py          # FastAPI server for web interface
├── experiment.py          # Modal experiment example (Fibonacci test)
├── insights.py            # Research paper synthesis logic
├── logger.py              # Rich console logging utilities
├── run_app.py             # One-command launcher (installs deps, starts server)
│
├── requirements.txt       # Python dependencies
├── .env.example          # Example environment variables
├── Dockerfile            # Multi-stage build for deployment
├── railway.json          # Railway deployment configuration
│
├── api_guide.md          # API endpoint documentation
├── modal_guide.md        # Modal setup and usage guide
├── gemini_3_pro_guide.md # Gemini 3 Pro integration guide
│
└── frontend/             # React web interface
    ├── src/
    │   ├── App.tsx              # Main application component
    │   ├── main.tsx             # React entry point
    │   ├── components/
    │   │   ├── LabNotebook.tsx         # Main research notebook UI
    │   │   ├── CredentialPrompt.tsx    # API key input dialog
    │   │   ├── Console.tsx             # Terminal output display
    │   │   ├── StatusBadge.tsx         # Experiment status indicator
    │   │   ├── FindingsRail.tsx        # Sidebar with findings
    │   │   ├── StreamingMarkdown.tsx   # Real-time markdown renderer
    │   │   └── Notebook/
    │   │       ├── AgentNotebook.tsx   # Individual agent view
    │   │       ├── NotebookCell.tsx    # Experiment cell component
    │   │       └── ResearchPaper.tsx   # Final paper view
    │   └── lib/
    │       ├── api.ts                  # API client functions
    │       ├── useExperiment.ts        # React hook for experiments
    │       └── utils.ts                # Utility functions
    ├── package.json
    ├── vite.config.ts
    └── tailwind.config.js
```

---

## Key Components

### 1. `main.py` - Entry Point

**Responsibilities:**
- Parse command-line arguments
- Load environment variables from `.env`
- Route to single agent or orchestrator mode
- Handle graceful shutdown and error reporting

**Key Arguments:**
- `task`: Research objective (required)
- `--mode`: `single` or `orchestrator` (default: `single`)
- `--gpu`: GPU type (`T4`, `A10G`, `A100`, `any`)
- `--model`: `gemini-3-pro-preview` or `claude-opus-4-5`
- `--num-agents`: Number of parallel agents (orchestrator mode)
- `--max-rounds`: Max orchestration rounds
- `--test-mode`: Run with mock data (no LLM/GPU usage)

**Important Globals:**
- `agent._selected_gpu`: Stores user's GPU preference for sandbox creation

### 2. `agent.py` - Single Researcher Agent

**Core Functions:**

#### `run_experiment_loop(task, test_mode, model)`
Main agent loop that:
1. Initializes LLM client (Gemini or Claude)
2. Sets up system instructions for research agent
3. Provides tools: `run_experiment`, `declare_finding`, `finalize_findings`
4. Runs agentic loop with manual tool execution
5. Emits structured events for frontend

#### `_get_shared_sandbox(gpu)`
Creates and caches a Modal sandbox with:
- Debian slim base image
- Pre-installed: numpy, pandas, torch, scikit-learn, matplotlib
- Persistent keep-alive loop
- Optional GPU support

#### `run_experiment(python_code, description)`
Tool for executing experiments:
1. Writes Python code to `/tmp/experiment.py` in sandbox
2. Executes via `sandbox.exec()`
3. Streams stdout/stderr in real-time
4. Returns execution results to agent

**Event Emissions:**
- `agent_thought`: When agent is thinking
- `experiment_started`: Before running code
- `experiment_output`: During code execution (streaming)
- `experiment_completed`: After execution finishes
- `finding_declared`: When agent declares a finding
- `finalized`: When research is complete

### 3. `orchestrator.py` - Multi-Agent Orchestrator

**Core Functions:**

#### `run_orchestrator_loop(research_task, num_initial_agents, max_rounds, ...)`
Orchestrates multiple researcher agents:
1. Decomposes high-level task into experiments
2. Launches agents in parallel (up to `max_parallel`)
3. Aggregates results across rounds
4. Decides when to finalize or run more experiments
5. Synthesizes final research paper

#### `launch_single_agent_experiment(hypothesis, gpu, model)`
Spawns a subprocess running `main.py --mode single`:
- Captures stdout/stderr
- Parses structured events
- Returns transcript for orchestrator analysis

#### `_clean_transcript_for_llm(transcript)`
Strips ANSI color codes and event lines for LLM consumption

**Global State:**
- `_default_gpu`: GPU preference for all spawned agents
- `_default_model`: LLM model choice
- `_experiment_counter`: Tracks experiment IDs

### 4. `api_server.py` - FastAPI Backend

**Endpoints:**

#### `POST /api/run-experiment`
Runs single-agent experiment:
```json
{
  "task": "Test if label smoothing helps",
  "gpu": "T4",
  "model": "gemini-3-pro-preview",
  "credentials": { ... }
}
```

#### `POST /api/run-orchestrator`
Runs multi-agent orchestrator:
```json
{
  "task": "Investigate scaling laws",
  "num_agents": 3,
  "max_rounds": 3,
  "model": "claude-opus-4-5",
  "credentials": { ... }
}
```

#### `POST /api/save-credentials`
Persists credentials to `.env` file (local deployments only)

#### `GET /api/check-credentials`
Returns which credentials are currently available

**Streaming Response:**
- Uses `StreamingResponse` with `text/event-stream`
- Emits structured events prefixed with `::EVENT::`
- Frontend parses events in real-time

**Credential Handling:**
- Per-request credentials override environment variables
- Injected into subprocess environment for isolation
- Never logged or exposed in responses

### 5. `insights.py` - Research Paper Synthesis

#### `synthesize_paper(findings, model)`
Generates structured research paper:
1. Takes list of `{"title": ..., "description": ...}` findings
2. Prompts LLM to organize into coherent paper
3. Returns markdown with sections: Objective, Methods, Results, Conclusions

**Paper Structure:**
```markdown
# Research Report: [Title]

## 1. Objective
...

## 2. Methods
...

## 3. Results
...

## 4. Conclusions & Implications
...
```

### 6. Frontend Components

#### `LabNotebook.tsx`
Main orchestrator UI:
- Credential prompt on mount
- Model selection dropdown
- Research task input
- Console output display
- Agent notebooks grid
- Research paper viewer

#### `useExperiment.ts`
React hook managing experiment lifecycle:
```typescript
const {
  status, transcript, agents, paper,
  startExperiment, stopExperiment
} = useExperiment()
```

**Event Handling:**
- Parses `::EVENT::` lines from stream
- Routes to appropriate state updates
- Handles subprocess completion

---

## Development Workflows

### Local Development (Full Stack)

1. **Install Python dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Set up environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys
   ```

3. **Run one-command launcher:**
   ```bash
   python run_app.py
   ```
   This:
   - Checks and installs missing Python packages
   - Installs frontend dependencies
   - Builds frontend
   - Starts API server on port 8000
   - Opens browser to http://localhost:8000

### CLI-Only Development

**Single Experiment:**
```bash
python main.py "Test if dropout improves BERT fine-tuning" \
  --mode single \
  --gpu T4 \
  --model gemini-3-pro-preview
```

**Orchestrator:**
```bash
python main.py "Compare transformer architectures" \
  --mode orchestrator \
  --num-agents 3 \
  --max-rounds 2 \
  --max-parallel 2 \
  --gpu A10G
```

**Dry Run (No GPU/LLM):**
```bash
python main.py "Sanity check" --mode orchestrator --test-mode
```

### Frontend-Only Development

```bash
cd frontend
npm install
npm run dev  # Starts Vite dev server on port 5173
```

**Note:** Backend must be running separately on port 8000.

---

## Configuration & Environment

### Required Environment Variables

```bash
# LLM Keys (at least one required)
GOOGLE_API_KEY=<your_google_ai_studio_key>
ANTHROPIC_API_KEY=<your_anthropic_key>
OPENROUTER_API_KEY=<your_openrouter_key>  # For cost-effective access

# Modal (required for GPU sandboxes)
MODAL_TOKEN_ID=<your_modal_token_id>
MODAL_TOKEN_SECRET=<your_modal_token_secret>
```

### Optional Environment Variables

```bash
# Enable structured event emission (used by web UI)
AI_RESEARCHER_ENABLE_EVENTS=1
```

### Model Selection Logic

1. **Gemini 3 Pro** (`gemini-3-pro-preview`):
   - Requires: `GOOGLE_API_KEY`
   - Uses: `google-genai` SDK
   - Features: Thinking mode, high thinking level

2. **Claude Opus 4.5** (`claude-opus-4-5`):
   - Requires: `ANTHROPIC_API_KEY`
   - Uses: `anthropic` SDK
   - Features: Extended thinking, structured outputs

3. **OpenRouter Models** (cost-effective alternatives):
   - Requires: `OPENROUTER_API_KEY`
   - Uses: `openai` SDK with OpenRouter base URL
   - Available models:
     - `openrouter/google/gemini-2.0-flash-exp` - Free/very cheap Gemini
     - `openrouter/anthropic/claude-3.5-sonnet` - Claude at reduced cost
     - `openrouter/deepseek/deepseek-chat` - Ultra-cheap, capable model
     - `openrouter/meta-llama/llama-3.1-70b-instruct` - Open source alternative
   - Benefits: Cost savings, access to multiple models with one API key

### GPU Selection

- `T4`: Cost-effective, suitable for small models
- `A10G`: Mid-range, good for medium models
- `A100`: High-performance, for large models
- `any`: Modal selects available GPU
- `None`: CPU-only (slower but cheaper)

---

## API Structure

### Request/Response Flow

```
Frontend                API Server              Subprocess
   │                         │                       │
   ├─POST /api/run-experiment→                      │
   │                         ├─spawn subprocess─────→
   │                         │                   (main.py)
   │                         │                       │
   │←──stream events─────────┤←─stdout (::EVENT::)──┤
   │                         │                       │
   │  (parsing events)       │  (forwarding stream)  │
   │                         │                       │
   │←─experiment complete────┤←─process exit─────────┤
```

### Event Types

**From Agent:**
- `agent_thought`: Agent's internal reasoning
- `experiment_started`: Before running code
- `experiment_output`: Code execution output (streaming)
- `experiment_completed`: After code finishes
- `finding_declared`: When agent declares finding
- `finalized`: Research complete

**From Orchestrator:**
- `orchestrator_thought`: Orchestrator reasoning
- `experiment_launched`: New agent spawned
- `experiment_transcript`: Full agent transcript
- `round_complete`: Orchestration round finished
- `paper_generated`: Final paper synthesized

### Error Handling

- **Missing credentials**: Returns 400 with error message
- **Subprocess failure**: Emits error event, returns 500
- **LLM API errors**: Logged to stderr, agent retries or fails gracefully
- **Modal errors**: Sandbox creation failures logged, experiment fails

---

## Frontend Architecture

### Component Hierarchy

```
App.tsx
└── LabNotebook.tsx
    ├── CredentialPrompt.tsx
    ├── Console.tsx (transcript)
    ├── AgentNotebook[] (for each agent)
    │   ├── StatusBadge
    │   ├── NotebookCell[]
    │   └── FindingsRail
    └── ResearchPaper.tsx
```

### State Management

**No global state library** - Uses React hooks and prop drilling:

```typescript
// useExperiment.ts manages all experiment state
const [status, setStatus] = useState<'idle' | 'running' | 'completed'>()
const [transcript, setTranscript] = useState('')
const [agents, setAgents] = useState<Agent[]>([])
const [paper, setPaper] = useState<string | null>(null)
```

### Event Parsing

```typescript
// Parse structured events from stream
if (line.startsWith('::EVENT::')) {
  const event = JSON.parse(line.slice(9))
  switch (event.type) {
    case 'experiment_started':
      // Update agent state
      break
    case 'experiment_output':
      // Append to console
      break
    // ...
  }
}
```

### Styling

- **TailwindCSS 4** with JIT mode
- **Typography plugin** for markdown rendering
- **Framer Motion** for animations
- **Lucide React** for icons

---

## Code Conventions

### Python

**Style:**
- Follow PEP 8
- Use type hints where appropriate
- 4-space indentation

**Logging:**
```python
from logger import log_step, print_status, print_panel

log_step("EXECUTION", "Running experiment...")
print_status("Completed!", "bold green")
print_panel("Results:", {"accuracy": 0.95}, "cyan")
```

**Event Emission:**
```python
from agent import emit_event

emit_event("experiment_started", {
    "experiment_id": exp_id,
    "description": desc
})
```

**Error Handling:**
- Always log errors to `sys.stderr`
- Use `traceback.print_exc()` for debugging
- Emit error events for frontend consumption

### TypeScript/React

**Style:**
- Use functional components
- Prefer hooks over classes
- Use TypeScript for all new code

**File Naming:**
- Components: `PascalCase.tsx`
- Hooks: `useCamelCase.ts`
- Utilities: `camelCase.ts`

**API Calls:**
```typescript
import { runExperiment } from '@/lib/api'

const response = await runExperiment({
  task: "...",
  model: "gemini-3-pro-preview"
})
```

---

## Common Tasks

### Adding a New Tool to Agent

1. **Define the tool function in `agent.py`:**
   ```python
   def new_tool(param: str) -> str:
       """Tool description for LLM."""
       # Implementation
       return result
   ```

2. **Add to tool list:**
   ```python
   tools = [run_experiment, declare_finding, new_tool, finalize_findings]
   ```

3. **Handle tool call in loop:**
   ```python
   elif call.name == "new_tool":
       result = new_tool(call.args["param"])
       tool_results.append(...)
   ```

### Adding a New Event Type

1. **Emit in backend:**
   ```python
   emit_event("new_event_type", {
       "custom_field": value
   })
   ```

2. **Handle in frontend:**
   ```typescript
   // useExperiment.ts
   case 'new_event_type':
     // Update state
     break
   ```

### Supporting a New LLM Model

1. **Update `main.py` choices:**
   ```python
   parser.add_argument("--model", choices=[..., "new-model"])
   ```

2. **Add client initialization in `agent.py`:**
   ```python
   if model == "new-model":
       client = NewModelClient(api_key=...)
   ```

3. **Implement generation loop:**
   ```python
   response = client.generate(messages, tools=...)
   ```

### Deploying to Railway

1. **Push to GitHub**
2. **Click "Deploy on Railway" button in README**
3. **Set environment variables in Railway dashboard**
4. **Railway auto-detects Dockerfile and builds**

---

## Debugging & Troubleshooting

### Common Issues

**1. "Modal token not found"**
- Ensure `MODAL_TOKEN_ID` and `MODAL_TOKEN_SECRET` are set
- Run `modal token new` to generate new tokens
- Check `.env` file is in repo root

**2. "Google API key invalid"**
- Verify key in [Google AI Studio](https://aistudio.google.com/apikey)
- Check for extra whitespace in `.env`
- Ensure `GOOGLE_API_KEY` is set (not `GEMINI_API_KEY`)

**3. Sandbox creation hangs**
- Modal may be provisioning GPU
- Check Modal dashboard for quota limits
- Try `--gpu any` instead of specific GPU type

**4. Frontend shows "Subprocess failed"**
- Check backend logs in terminal
- Look for Python tracebacks in stderr
- Verify all dependencies installed

**5. No structured events in frontend**
- Ensure `AI_RESEARCHER_ENABLE_EVENTS=1` is set
- Check that subprocess stdout is being captured
- Verify `::EVENT::` prefix in stream

### Debug Mode

**Enable verbose logging:**
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

**Check credentials:**
```bash
python -c "
from dotenv import load_dotenv
import os
load_dotenv()
print('Google:', 'set' if os.getenv('GOOGLE_API_KEY') else 'missing')
print('Anthropic:', 'set' if os.getenv('ANTHROPIC_API_KEY') else 'missing')
print('Modal:', 'set' if os.getenv('MODAL_TOKEN_ID') else 'missing')
"
```

**Test Modal connection:**
```bash
modal app list
```

### Logging Locations

- **CLI output**: stdout/stderr in terminal
- **Web UI**: Browser console + Network tab
- **Subprocess logs**: Captured in `transcript` state
- **Modal logs**: Available in Modal dashboard

---

## Best Practices for AI Assistants

### When Working with This Codebase

1. **Always check environment setup first:**
   - Verify `.env` exists and has required keys
   - Check Python version (3.11+)
   - Ensure Modal CLI is authenticated

2. **Understand the mode before making changes:**
   - Single mode: simpler, one agent
   - Orchestrator mode: complex, multi-agent coordination

3. **Preserve existing event structures:**
   - Frontend depends on specific event types
   - Don't change event schemas without updating frontend

4. **Test both CLI and web UI:**
   - CLI: Direct feedback loop
   - Web UI: User-facing, must be polished

5. **Be cautious with Modal sandbox code:**
   - Sandbox is shared across tool calls
   - State persists between experiments
   - GPU type must match or sandbox is recreated

6. **Follow the streaming pattern:**
   - Backend emits events as they occur
   - Frontend parses and displays in real-time
   - Don't buffer entire results before sending

7. **Handle errors gracefully:**
   - Always emit error events for frontend
   - Log detailed tracebacks to stderr
   - Provide actionable error messages

8. **Respect the two-LLM architecture:**
   - Gemini and Claude have different APIs
   - Don't assume features exist in both
   - Check model selection before using model-specific features

---

## Additional Resources

- **Modal Documentation**: https://modal.com/docs
- **Google GenAI SDK**: https://googleapis.github.io/python-genai/
- **Anthropic SDK**: https://docs.anthropic.com/
- **FastAPI**: https://fastapi.tiangolo.com/
- **React 19**: https://react.dev/

---

## Version History

- **v1.0** (2025-12-18): Initial comprehensive documentation

---

**For questions or improvements to this guide, please open an issue on GitHub.**
