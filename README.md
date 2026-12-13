# F.R.I.D.A.Y. — Tony Stark AI Assistant

> *"Fully Responsive Intelligent Digital Assistant for You"*

A Tony Stark-inspired AI assistant split into two cooperating components:

| Component | Entry Point | What it does |
|-----------|-------------|--------------|
| **MCP Server** (`uv run friday`) | `server.py → main()` | A [FastMCP](https://github.com/jlowin/fastmcp) backend server exposing tools, prompts, and resources over SSE (`http://127.0.0.1:8000/sse` by default). |
| **Voice Agent** (`uv run friday_voice`) | `agent_friday.py → dev()` | A [LiveKit Agents](https://github.com/livekit/agents) voice pipeline using Sarvam STT, Google Gemini LLM, and OpenAI TTS while calling MCP tools in real time. |

---

## Architecture

```
Microphone ──► STT (Sarvam Saaras v3)
                    │
                    ▼
             LLM (Gemini 2.5 Flash)  ◄──────► MCP Server (FastMCP / SSE)
                    │                              ├─ get_world_news
                    ▼                              ├─ get_world_finance_news
             TTS (OpenAI nova)                     ├─ open_world_monitor
                    │                              ├─ open_finance_world_monitor
                    ▼                              ├─ fetch_url / search_web
             Speaker / LiveKit room                └─ system & utility tools
```

Both the MCP server and the voice agent read the `PORT` environment variable (defaulting to `8000`) so they stay in sync if port `8000` is already in use.

---

## Project Structure

```
friday-tony-stark-demo-main/
├── server.py           # uv run friday       → FastMCP server (SSE on :8000 or $PORT)
├── agent_friday.py     # uv run friday_voice → LiveKit voice agent (dev / console modes)
├── main.py             # Minimal starter script
├── pyproject.toml      # Project metadata, scripts, and dependencies
├── uv.lock             # Locked dependency tree
├── .env.example        # Environment variable template (copy to .env)
│
└── friday/             # MCP server package
    ├── config.py       # Env-var loading & Config class
    ├── tools/          # MCP tools callable by the LLM
    │   ├── web.py      # get_world_news, get_world_finance_news, search_web, fetch_url,
    │   │               # open_world_monitor, open_finance_world_monitor
    │   ├── system.py   # get_current_time, get_system_info
    │   └── utils.py    # format_json, word_count
    ├── prompts/        # MCP prompt templates (summarize, explain_code)
    └── resources/      # MCP resources (friday://info)
```

---

## Available MCP Capabilities

### Tools (`friday/tools/`)
- **`get_world_news`** — Fetches live RSS headlines from BBC, CNBC, NYTimes, and Al Jazeera concurrently.
- **`get_world_finance_news`** — Fetches live market and business headlines from CNBC, Bloomberg, Reuters, MarketWatch, and NYTimes.
- **`open_world_monitor`** — Opens `https://worldmonitor.app/` in the default system browser.
- **`open_finance_world_monitor`** — Opens `https://finance.worldmonitor.app/` in the default system browser.
- **`fetch_url(url)`** — Fetches the raw text content of a URL (up to 4,000 characters).
- **`search_web(query)`** — Stub endpoint for web search integration.
- **`get_current_time()`** — Returns the current date and time in ISO 8601 format.
- **`get_system_info()`** — Returns host OS, OS version, machine architecture, and Python version.
- **`format_json(data)`** — Pretty-prints a JSON string.
- **`word_count(text)`** — Counts characters, words, and lines in text.

### Prompts (`friday/prompts/`)
- **`summarize(text)`** — Generates a concise summarization prompt.
- **`explain_code(code, language="Python")`** — Generates a plain-English, step-by-step code explanation prompt.

### Resources (`friday/resources/`)
- **`friday://info`** — Returns server identity metadata.

---

## Quick Start

### 1. Prerequisites

- **Python ≥ 3.11**
- **[`uv`](https://github.com/astral-sh/uv)** — fast Python package and environment manager
- A **[LiveKit Cloud](https://cloud.livekit.io)** project (for LiveKit room / `dev` mode)
- API keys for your chosen STT, LLM, and TTS providers

### 2. Install Dependencies

```bash
uv sync
```

This creates `.venv` and installs all locked dependencies from `uv.lock`.

### 3. Configure Environment

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

> **Note:** `.env` is excluded via `.gitignore` so secrets are never committed.

### 4. Run FRIDAY (Two Terminals)

**Terminal 1 — Start the MCP Server** (start this first):

```bash
uv run friday
```

**Terminal 2 — Start the Voice Agent**:

- **LiveKit Cloud dev mode** (connect via [LiveKit Agents Playground](https://agents-playground.livekit.io)):
  ```bash
  uv run friday_voice
  ```
- **Local console mode** (text/audio console without LiveKit Cloud room dispatch):
  ```bash
  uv run python agent_friday.py console
  ```

---

## Configuration & Troubleshooting

### Custom Port (`PORT`)

If port `8000` is already occupied on your machine, set `PORT` in `.env` or your shell before starting both processes:

**PowerShell (Windows):**
```powershell
$env:PORT = "8001"
uv run friday
```
And in a second terminal:
```powershell
$env:PORT = "8001"
uv run python agent_friday.py console
```

### Windows Console UTF-8 Fix

LiveKit's console CLI prints Unicode characters (such as `🚀`) that may raise a `UnicodeEncodeError: 'charmap' codec can't encode character` under Windows CP1252 terminals. Set `PYTHONIOENCODING=utf-8` before running the agent:

```powershell
$env:PYTHONIOENCODING = "utf-8"
uv run python agent_friday.py console
```

---

## Environment Variables

| Variable | Required | Purpose / Where to Get It |
|----------|----------|---------------------------|
| `LIVEKIT_URL` | ✅ (for `dev` mode) | [LiveKit Cloud](https://cloud.livekit.io) project WebSocket URL |
| `LIVEKIT_API_KEY` | ✅ (for `dev` mode) | LiveKit Cloud API Key |
| `LIVEKIT_API_SECRET` | ✅ (for `dev` mode) | LiveKit Cloud API Secret |
| `SARVAM_API_KEY` | ✅ (default STT) | [Sarvam AI Dashboard](https://dashboard.sarvam.ai) |
| `GOOGLE_API_KEY` | ✅ (default LLM) | [Google AI Studio](https://aistudio.google.com/projects) |
| `OPENAI_API_KEY` | ✅ (default TTS) | [OpenAI API Keys](https://platform.openai.com/api-keys) |
| `PORT` | optional | Custom port for the MCP server and agent client (default: `8000`) |
| `GROQ_API_KEY` | optional | [Groq Console](https://console.groq.com) |
| `DEEPGRAM_API_KEY` | optional | [Deepgram Console](https://console.deepgram.com) |
| `GOOGLE_APPLICATION_CREDENTIALS` | optional | GCP service-account JSON path (when using Google STT) |
| `SUPABASE_URL` / `SUPABASE_API_KEY` | optional | [Supabase](https://supabase.com) credentials |

---

## Switching Providers

Edit the provider constants at the top of `agent_friday.py`:

```python
STT_PROVIDER = "sarvam"   # "sarvam" | "whisper"
LLM_PROVIDER = "gemini"   # "gemini" | "openai"
TTS_PROVIDER = "openai"   # "openai" | "sarvam"
```

---

## Adding a New Tool

1. Create or open a module in `friday/tools/`.
2. Define a `register(mcp)` function and decorate tools with `@mcp.tool()`.
3. Import and call `register(mcp)` in `friday/tools/__init__.py`.

---

## Tech Stack

- **[FastMCP](https://github.com/jlowin/fastmcp)** — MCP server framework (SSE transport)
- **[LiveKit Agents](https://github.com/livekit/agents)** — Real-time voice agent pipeline & Silero VAD
- **Sarvam Saaras v3** — Speech-to-Text
- **Google Gemini 2.5 Flash** — LLM
- **OpenAI TTS (`nova`)** — Text-to-Speech
- **[uv](https://github.com/astral-sh/uv)** — Python package & environment manager

---

## License

MIT
