# AGENTS.md

## Cursor Cloud specific instructions

This is the **AI Agent Service Toolkit**: a Python project (managed by `uv`) with a FastAPI
agent service and a Streamlit chat UI. Dependencies are installed by the environment update
script (`uv sync --frozen`), so you normally only need to start services and run checks.

### Services

| Service | Command | Port | Notes |
| --- | --- | --- | --- |
| Agent service (FastAPI) | `uv run python src/run_service.py` | 8080 | Core backend; serves all LangGraph agents. Docs at `/redoc`, health at `/info`. |
| Streamlit UI | `uv run streamlit run src/streamlit_app.py --server.port 8501 --server.address 0.0.0.0 --server.headless true` | 8501 | Chat frontend; talks to the agent service. |

Start each long-running service in its own tmux session (not as a one-off background job).

### Local dev config (`.env`)

`.env` is gitignored and must exist for services to run. For a no-external-dependencies dev
setup, it needs only:

- `USE_FAKE_MODEL=true` — the app refuses to start with zero LLM config; this satisfies the
  check with no network/API key and returns canned responses (`"This is a test response from
  the fake model."`). Set a real key (e.g. `OPENAI_API_KEY`) instead for real model responses.
- `DATABASE_TYPE=sqlite` — the default; embedded checkpointer file `checkpoints.db`, no external DB.
- `MODE=dev` — enables uvicorn auto-reload.

See `.env.example` for the full set of options (Postgres/Mongo, tracing, provider keys, etc.).

### Lint / type-check / test

Standard commands (see `pyproject.toml`), all run through `uv run`:

- Lint: `uv run ruff check` (format: `uv run ruff format`)
- Type check: `uv run mypy src` (first run is slow, ~75s, due to building the mypy cache)
- Tests: `uv run pytest` — `pytest-env` auto-sets a fake `OPENAI_API_KEY`, so no real key needed.
  The 2 tests in `tests/integration/test_docker_e2e.py` are skipped because Docker is not
  installed in this environment; that is expected, not a failure.

### Gotchas

- No Docker in this environment. Ignore `compose.yaml` / `docker compose` instructions from the
  README; run the two services directly with `uv run` as shown above.
- `uv` is installed at `~/.local/bin`. If `uv` is not found in a fresh shell, run
  `export PATH="$HOME/.local/bin:$PATH"` (it is already wired into `~/.bashrc` / `~/.profile`).
- The Streamlit app targets the agent service via `AGENT_URL` (defaults to `http://<HOST>:<PORT>`).
  When running both locally it works out of the box; set `AGENT_URL=http://localhost:8080` explicitly
  if the app cannot reach the service.
