# Python Katas -- Core Python → Build a FastAPI-like Framework

A step-by-step tutorial series: master core Python, then build a FastAPI-like web framework from scratch.

## Reference Projects

- **Node.js version:** `~/lab/tutorial/node-byowf` (59 steps, "Blaze" -- Phoenix+LiveView clone)
- **Build plan:** `todo.md` (full kata listing with progress tracking)

## Project Conventions

- **Runtime:** Python 3.12+ (leverage modern features: type hints, match, dataclasses, etc.)
- **Framework name:** Ignite (Python edition)
- **Port:** 8000 (default for ASGI)
- **Zero external deps** for Module 1–4 (pure stdlib, core Python mastery)
- **Each kata** = 1 markdown tutorial in `tutorial/` with live runnable code
- **Tutorial filenames:** `NN-topic-name.md` (e.g., `00-project-setup.md`)

## Project Structure

```
tutorial/          -- Step-by-step kata markdown files (live tutorials)
src/ignite/        -- Framework core (built from kata 36 onward)
src/app.py         -- Demo application using the framework
tests/             -- Test files
playground/        -- Standalone runnable scripts for each kata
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

### Live Playground Convention

Every kata includes a `playground/NN_topic_name.py` script that can be run standalone:
```bash
python playground/01_data_model.py
```
Each playground script is self-contained with assertions and printed output so learners can verify understanding immediately.

Within tutorials, runnable code blocks are marked with expected output:
```python
# playground/01_data_model.py
class Card:
    def __init__(self, rank, suit):
        self.rank = rank
        self.suit = suit
    def __repr__(self):
        return f"Card({self.rank!r}, {self.suit!r})"

card = Card("A", "spades")
print(card)
# Output: Card('A', 'spades')
```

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
| 5–12. Build Ignite | 36–78 | FastAPI-like framework from scratch |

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

## Development Rules

- **Playground first:** Every kata MUST have a runnable playground script in `playground/`
- **Tutorial nav links:** Every tutorial must have prev/next navigation links at top and bottom
- **Self-contained examples:** Each code example should be copy-paste runnable
- **Progressive complexity:** Each kata builds on previous ones; no forward references
- **Real output:** Always show expected output in code blocks so learners can verify
- **No magic:** Explain every abstraction before using it; show the "why" not just the "how"

## Important Notes

- Modules 1–4 are pure Python -- no framework code, no external deps
- The framework (Ignite) starts at kata 36 and builds incrementally
- ASGI is the foundation (not WSGI) -- modern Python web standard
- Dependency injection is the core innovation of FastAPI -- dedicate significant attention to it
- Type annotations drive both validation and documentation -- this is the key insight
- `inspect.signature()` is the magic behind automatic parameter injection
- `contextvars` replaces thread-local storage for async code
- Each kata should take 15-30 minutes to complete
