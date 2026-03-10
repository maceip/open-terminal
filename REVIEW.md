# Open Terminal — Architecture & Security Review

## Architecture Overview

Open Terminal is a lightweight, self-hosted remote terminal API built with
FastAPI + Uvicorn (Python 3.11+). It provides AI agents and automation tools a
dedicated environment to run commands, manage files, and execute code over
REST/WebSocket. Part of the Open WebUI ecosystem.

### High-Level Architecture

```
CLI Layer (click)  cli.py
 ├── run  → Uvicorn → FastAPI app (main.py)
 └── mcp  → FastMCP (wraps FastAPI endpoints)

Configuration   config.py + env.py
 TOML files → env vars → CLI flags (layered precedence)

FastAPI App  main.py  (~1600 lines)
 ├── /health
 ├── /files/*     (CRUD, grep, glob, upload)
 ├── /execute     (background command execution)
 ├── /ports       (port detection + reverse proxy)
 ├── /api/terminals/*   (interactive PTY sessions via WebSocket)
 └── /notebooks/*       (Jupyter kernel sessions)

Utils Layer
 ├── runner.py        (PtyRunner / WinPtyRunner / PipeRunner)
 ├── fs.py            (UserFS — filesystem abstraction)
 ├── port.py          (port detection, process tree traversal)
 ├── user_isolation.py (multi-user OS account provisioning)
 └── notebooks.py     (Jupyter kernel management)
```

### Strengths

- Clean layered design: CLI → Config → App → Utils
- Configuration precedence is well thought out (CLI > env > user TOML > system
  TOML > defaults)
- Docker-secrets support (`_FILE` env var convention) is a nice production touch
- The `UserFS` abstraction cleanly separates single-user and multi-user file I/O
- MCP server is elegantly auto-derived from the FastAPI app via
  `FastMCP.from_fastapi()` — zero duplication

### Weaknesses

- `main.py` is a ~1600 line monolith containing all routes, models, and process
  management. The terminal session logic alone is ~350 lines of
  conditionally-defined functions. This would benefit from being split into
  routers (as was done for notebooks)
- Global mutable state (`_processes`, `_terminal_sessions`, `_sessions`)
  scattered across modules — works fine for single-process but makes horizontal
  scaling impossible
- No test suite is present (dev dependency `pytest` exists but no `tests/`
  directory)

---

## Platform Support

### OS Layer Implementation

Open Terminal implements its own OS layer rather than relying on clients. It
provides three process runner backends:

| Backend | Platform | Module | PTY Support |
|---|---|---|---|
| `PtyRunner` | Linux / macOS (Unix) | `pty`, `fcntl`, `termios` | Full PTY via `openpty()` |
| `WinPtyRunner` | Windows | `pywinpty` (ConPTY) | Full PTY via `PtyProcess.spawn()` |
| `PipeRunner` | Any (fallback) | `asyncio.subprocess` | No PTY — stdin/stdout/stderr pipes |

The factory `create_runner()` (`runner.py:274-287`) selects the backend at
runtime:
1. If `pty`/`fcntl`/`termios` import succeeds → PtyRunner (Unix)
2. Else if `pywinpty` import succeeds → WinPtyRunner (Windows)
3. Else → PipeRunner (universal fallback)

Port detection (`port.py`) similarly branches per-platform:
- Linux: Parses `/proc/net/tcp` and `/proc/net/tcp6` directly (no subprocess)
- macOS: Falls back to `lsof -iTCP -sTCP:LISTEN`
- Windows: Falls back to `netstat -ano -p tcp`

### Supported Platforms

| Platform | Status | Notes |
|---|---|---|
| Linux (amd64) | Primary | Docker image built, full PTY, `/proc` parsing, multi-user isolation |
| Linux (arm64) | Primary | Docker image built (CI matrix) |
| macOS | Supported | Bare metal via pip, PTY works, `lsof` for ports |
| Windows | Supported | Bare metal via pip, requires `pywinpty`, `netstat` for ports. Multi-user mode is explicitly blocked (Linux-only) |

---

## Performance Analysis

### Strengths

- Async-first: all I/O is async via `aiofiles`, `asyncio.to_thread()`, and
  `asyncio.subprocess`. Blocking operations are dispatched to the thread pool
- Background command execution: commands run asynchronously with log-to-disk
  persistence (JSONL). Output is polled via offset-based pagination — keeps
  memory bounded
- Port detection on Linux: direct `/proc/net/tcp` parsing avoids subprocess
  overhead
- Reusable HTTP client: port proxy uses a singleton `httpx.AsyncClient`
- Process auto-expiry: finished processes expire after 5 minutes, preventing
  unbounded memory growth

### Concerns

- `_read_log` reads the entire JSONL file on every poll. For long-running
  processes with substantial output, a byte-offset approach would scale better
- `os.walk` in grep/glob has no mechanism to skip known-heavy directories
  (e.g., `node_modules`, `.git`). The `max_results` cap helps but the walk
  continues until the cap is hit
- No WebSocket backpressure: the PTY reader sends chunks immediately with no
  buffering strategy if the client is slow
- Single-process, in-memory state: all sessions live in global dicts with no
  persistence or clustering support

---

## Security Analysis

### Authentication

- Bearer token auth (HTTPBearer) on all endpoints except `/health`
- Auto-generated API key if none configured (192 bits via
  `secrets.token_urlsafe(24)`)
- WebSocket auth uses first-message pattern — reasonable given browser
  limitations with WebSocket auth headers

### Critical Concerns

1. **Shell injection surface**: Commands from `/execute` are passed to
   `Popen(command, shell=True)`. By design (it's a terminal API), but the API
   key is the only barrier to full RCE

2. **SSRF via upload**: `/files/upload?url=...` fetches arbitrary URLs
   server-side with `follow_redirects=True`. No URL validation or allowlisting
   — can probe internal services (cloud metadata endpoints, internal APIs)

3. **SSRF via port proxy**: `/proxy/{port}/{path}` proxies to
   `localhost:{port}` — authenticated users can access any listening service on
   the host

4. **CORS wildcard with credentials**: `cors_allowed_origins` defaults to `"*"`
   combined with `allow_credentials=True`. Any webpage could make authenticated
   requests if the server is internet-facing

5. **Limited path traversal protection in multi-user mode**: `_check_path` only
   blocks access to `/home/<other_user>/*`. Files outside `/home/` (e.g.,
   `/etc/passwd`, `/var/log/`) are freely accessible

### Moderate Concerns

6. No rate limiting on any endpoint
7. Container user has `NOPASSWD:ALL` sudo (necessary for multi-user but
   eliminates non-root constraint)
8. `CAP_SETGID` granted to the Python binary applies to all Python processes in
   the container
9. Notebook kernels execute arbitrary code with no sandboxing beyond OS user
   isolation
10. `OPEN_TERMINAL_PIP_PACKAGES` env var is passed unsanitized to `pip install`

---

## Summary

| Dimension | Rating | Notes |
|---|---|---|
| Architecture | Good | Clean layering, good abstractions, but monolithic main.py needs splitting |
| Performance | Good | Async-first, efficient Linux `/proc` parsing, but log rereading is a bottleneck |
| Security | Moderate | Appropriate for trusted environments; SSRF, CORS, and rate limiting need hardening for internet-facing use |
| Platform Support | Strong | Linux (amd64/arm64), macOS, and Windows with platform-appropriate backends |
| OS Layer | Server-side | All process/file/port operations happen server-side; clients use pure REST/WebSocket |
