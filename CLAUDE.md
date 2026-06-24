# Python Katas -- Core Python → Build a FastAPI-like Framework

A step-by-step tutorial series: master core Python, then build a FastAPI-like web framework from scratch.

## Reference Projects

- **Node.js version:** `~/lab/tutorial/node-byowf` (59 steps, "Blaze" -- Phoenix+LiveView clone)
- **Build plan:** `todo.md` (full kata listing with progress tracking)

## Project Conventions

- **Runtime:** Python 3.12+ (leverage modern features: type hints, match, dataclasses, etc.)
- **Framework name:** Ignite (Python edition)
- **Port:** 9999 (webapp); Ignite framework defaults to 8000 (ASGI)
- **Zero external deps** for Module 1–4 (pure stdlib, core Python mastery)
- **Each kata** = 1 markdown tutorial in `tutorial/` with live runnable code
- **Tutorial filenames:** `NN-topic-name.md` (e.g., `00-project-setup.md`)

## Project Structure

```
backend/
  app.py             -- FastAPI webapp (serves tutorials, runs code, API endpoints)
  db.py              -- SQLite3 setup, schema, queries
  runner.py           -- Safe code execution (subprocess with timeout/sandboxing)
  seed.py             -- Load kata originals from playground/ into DB
  requirements.txt    -- Backend Python deps (fastapi, uvicorn, jinja2, markdown, etc.)
frontend/
  static/
    style.css         -- Minimal custom CSS
    app.js            -- HTMX helpers, CodeMirror config
  templates/
    base.html         -- Layout (loads HTMX + CodeMirror from CDN, no npm)
    kata_list.html    -- Kata browser (grouped by module)
    kata_detail.html  -- Tutorial + embedded code editor + output panel
tutorial/             -- Step-by-step kata markdown files
playground/           -- Standalone runnable scripts for each kata (also seeded into DB)
src/ignite/           -- Framework core (built from kata 36 onward)
tests/                -- Test files
katas.db              -- SQLite3 database (gitignored)
```

## Tutorial Format

Each tutorial in `tutorial/` follows this structure:
1. **What We're Building** -- goal of the kata
2. **Concepts You'll Learn** -- new Python concepts introduced
3. **The Code** -- full code with explanations
4. **Playground** -- runnable code block with expected output (copy-paste-run)
5. **How It Works** -- diagrams or flow descriptions
6. **Exercises** -- hands-on challenges to reinforce learning
7. **What's Next** -- preview of next kata

### Live Playground Webapp

The tutorials are served by a **FastAPI + HTMX** webapp that provides:
- Markdown tutorial rendering with syntax-highlighted code blocks
- Embedded **CodeMirror** editor pre-loaded with each kata's playground code
- **Run** button → executes code in a sandboxed subprocess → streams stdout/stderr back via HTMX
- **Reset** button → reverts editor to original code from DB
- **REST API testing panel** (for framework katas 36+) → make HTTP requests to the running Ignite server
- State persisted in **SQLite3** (user modifications, run history)

**No npm, no build step.** HTMX and CodeMirror are loaded from CDN. Templates are Jinja2.

**Running the webapp:**
```bash
cd backend && pip install -r requirements.txt && python app.py
# → http://localhost:9999
```

### Standalone Playgrounds

Every kata also includes a `playground/NN_topic_name.py` script runnable without the webapp:
```bash
python3 playground/01_python_data_model.py
```
Each playground script is self-contained with assertions and printed output.

## Architecture Mapping (Framework Katas)

| FastAPI Concept | Ignite Equivalent |
|---|---|
| `Starlette` Request/Response | `Request`/`Response` classes wrapping ASGI scope/receive/send |
| Route decorators (`@app.get()`) | Decorator-based route registration with metadata |
| `Depends()` | Dependency injection system with resolution graph and caching |
| Pydantic models | Type-annotation-driven validation (build our own) |
| OpenAPI/Swagger | Auto-generated schema from route metadata + Swagger UI |
| Middleware | ASGI middleware pipeline (composable wrappers) |
| Background tasks | `asyncio.create_task` after response |
| WebSocket | ASGI WebSocket lifecycle handlers |
| TestClient | Custom test client with dependency overrides |

## Module Breakdown

| Module | Katas | Focus |
|--------|-------|-------|
| 1. Pythonic Foundations | 00–10 | Data model, generators, decorators, types |
| 2. OOP & SOLID | 11–20 | Classes, descriptors, metaclasses, SOLID |
| 3. Concurrency | 21–30 | Threading, GIL, multiprocessing, async, no-GIL |
| 4. Advanced Features | 31–35 | Memory, imports, testing, packaging |
| 5–12. Build Ignite | 36–80 | FastAPI-like framework from scratch |

## Key Python APIs Used (Core Katas)

- `collections` -- `namedtuple`, `defaultdict`, `deque`, `Counter`, `OrderedDict`
- `itertools` -- `chain`, `islice`, `groupby`, `product`, `combinations`
- `functools` -- `wraps`, `partial`, `lru_cache`, `reduce`, `singledispatch`
- `dataclasses` -- `@dataclass`, `field()`, `asdict`, `astuple`
- `typing` -- `Protocol`, `TypeVar`, `ParamSpec`, `Generic`, `overload`
- `abc` -- `ABC`, `abstractmethod`
- `threading` -- `Thread`, `Lock`, `RLock`, `Event`, `Condition`, `Semaphore`, `Barrier`
- `multiprocessing` -- `Process`, `Pool`, `Queue`, `Pipe`, `Value`, `Array`, `shared_memory`
- `concurrent.futures` -- `ThreadPoolExecutor`, `ProcessPoolExecutor`, `as_completed`
- `asyncio` -- `async def`, `await`, `gather`, `create_task`, `Queue`, `Semaphore`
- `contextvars` -- `ContextVar` for request-scoped state
- `inspect` -- signature introspection for automatic parameter injection
- `importlib` -- dynamic imports, import hooks
- `socket` -- raw TCP for understanding HTTP
- `logging` -- structured logging
- `sqlite3` -- database access

## Key Python APIs Used (Framework Katas)

- `asyncio` -- event loop, coroutines for ASGI
- `inspect` -- `signature()`, `Parameter` for DI and auto-injection
- `typing` -- `get_type_hints()` for annotation-driven validation
- `contextvars` -- request-scoped context (request ID, current user)
- `hashlib` / `hmac` -- sessions, CSRF tokens
- `json` -- request/response serialization
- `sqlite3` -- data layer
- `re` -- path parameter extraction
- `http.cookies` -- cookie parsing

## Webapp Architecture

### Backend (FastAPI)

- **Port:** 9999
- **Templates:** Jinja2 (`frontend/templates/`)
- **Static files:** mounted from `frontend/static/`
- **Database:** SQLite3 at project root (`katas.db`, gitignored)
- **Code runner:** subprocess with timeout (5s default), captures stdout + stderr
- **Seeding:** `python backend/seed.py` loads all `playground/*.py` files into DB as original code

### Frontend (HTMX + CodeMirror)

- **HTMX:** handles all interactivity (run code, reset, navigate) — no custom JS framework
- **CodeMirror 5:** syntax highlighting + editing (loaded from CDN)
- **No npm, no build step** — everything is CDN or inline
- **Templates:** Jinja2 HTML fragments for HTMX partial swaps

### API Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/` | Kata list (grouped by module) |
| GET | `/kata/{id}` | Kata detail (tutorial + editor) |
| POST | `/kata/{id}/run` | Execute code, return output (HTMX partial) |
| POST | `/kata/{id}/reset` | Reset code to original (HTMX partial) |
| POST | `/kata/{id}/save` | Save user-modified code |
| POST | `/kata/{id}/solution` | Return full solution code (plain text) |
| POST | `/kata/{id}/skeleton` | Return skeleton/TODO code (plain text) |
| GET | `/api/katas` | JSON API: list all katas |
| GET | `/api/kata/{id}` | JSON API: kata detail |

### Skeleton + Solution Flow

The editor uses a **hybrid** approach:
- **First visit:** Editor loads the **skeleton** (TODO stubs) from `playground/skeletons/`
- **Returning visit:** Editor loads the user's saved code
- **Show Solution** button: Loads the full solution from `playground/`
- **Load Skeleton** button: Reloads the TODO skeleton to start fresh
- **Reset** button: Resets to the skeleton (clears user modifications)

### Skeleton File Convention

Each kata has two files:
- `playground/NN_topic_name.py` — Full working solution (also runnable standalone)
- `playground/skeletons/NN_topic_name.py` — Skeleton with TODOs (same filename, under `skeletons/`)

Skeleton conventions:
- Keep all imports, class/function signatures, and docstrings
- Replace implementation bodies with `# TODO: <instruction>` and `pass`
- Add `# HINT:` comments where helpful (without giving away the answer)
- Keep the `if __name__ == "__main__":` test section intact so running shows what's broken
- If no skeleton exists, the seed script falls back to the full solution

## Development Rules

- **Playground first:** Every kata MUST have a runnable playground script in `playground/`
- **Skeleton second:** Every kata SHOULD have a skeleton in `playground/skeletons/`
- **Tutorial nav links:** Every tutorial must have prev/next navigation links at top and bottom
- **Self-contained examples:** Each code example should be copy-paste runnable
- **Progressive complexity:** Each kata builds on previous ones; no forward references
- **Real output:** Always show expected output in code blocks so learners can verify
- **No magic:** Explain every abstraction before using it; show the "why" not just the "how"
- **HTMX over JS:** Use HTMX attributes for interactivity; only write JS for CodeMirror glue
- **No npm:** All frontend deps from CDN

## Important Notes

- Modules 1–4 are pure Python -- no framework code, no external deps
- The framework (Ignite) starts at kata 36 and builds incrementally
- ASGI is the foundation (not WSGI) -- modern Python web standard
- Dependency injection is the core innovation of FastAPI -- dedicate significant attention to it
- Type annotations drive both validation and documentation -- this is the key insight
- `inspect.signature()` is the magic behind automatic parameter injection
- `contextvars` replaces thread-local storage for async code
- Each kata should take 15-30 minutes to complete
