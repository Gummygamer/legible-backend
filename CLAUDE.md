# CLAUDE.md — Legible Backend Framework

## Project Overview

A **web backend framework** written in the **Legible** programming language (`.lbl` files). The framework provides routing, request/response handling, middleware, and JSON API support — all expressed in Legible's readable, pipeline-oriented syntax.

The framework relies on native builtins added to the Legible interpreter (in `../legible/`). These builtins provide low-level HTTP server, JSON, and file I/O primitives. The framework builds high-level abstractions on top of them.

## Project Structure

```
legible-backend/
├── CLAUDE.md
├── lib/                  # Framework library modules (.lbl)
│   ├── server.lbl        # Server lifecycle (start, listen loop)
│   ├── router.lbl        # URL routing and route matching
│   ├── request.lbl       # Request parsing helpers
│   ├── response.lbl      # Response builder helpers
│   ├── middleware.lbl     # Middleware chain system
│   ├── json.lbl          # JSON convenience wrappers
│   └── db.lbl            # SQLite database helpers
├── examples/
│   ├── hello.lbl         # Minimal hello world server
│   ├── json_api.lbl      # JSON REST API example
│   └── todo_api.lbl      # CRUD todo API example
├── tests/
│   ├── db_helpers.lbl / db_helpers.expected
│   └── response_builder.lbl / response_builder.expected
└── README.md
```

## Interpreter Dependencies

The framework requires these builtin modules in the Legible interpreter (`../legible/`):

### HTTP Builtins (`http_builtins.rs`)

Uses the `tiny_http` crate (synchronous, no async runtime needed).

| Function | Signature | Description |
|----------|-----------|-------------|
| `http_start` | `(port: integer): nothing` | Start HTTP server on given port |
| `http_next_request` | `(): Request` | Block until request arrives, return record |
| `http_respond` | `(status: integer, body: text): nothing` | Respond to current request |
| `http_respond_with_headers` | `(status: integer, headers: a mapping from text to text, body: text): nothing` | Respond with custom headers |
| `http_stop` | `(): nothing` | Stop the HTTP server |

`http_next_request()` returns a `Record` with fields:
- `method: text` — HTTP method (GET, POST, etc.)
- `path: text` — Request path (e.g., "/users/123")
- `body: text` — Request body (empty for GET)
- `query: text` — Query string (e.g., "page=1&limit=10")
- `headers: a mapping from text to text` — Request headers

### JSON Builtins (`json_builtins.rs`)

Uses `serde_json` (already a dependency for error reporting).

| Function | Signature | Description |
|----------|-----------|-------------|
| `json_parse` | `(str: text): Value` | Parse JSON string to Legible value |
| `json_encode` | `(value: T): text` | Encode any Legible value as JSON |

JSON ↔ Legible mapping:
- JSON object → `a mapping from text to Value`
- JSON array → `a list of Value`
- JSON string → `text`
- JSON number (int) → `integer`
- JSON number (float) → `decimal`
- JSON boolean → `boolean`
- JSON null → `none`

### File I/O Builtins (`io_builtins.rs`)

| Function | Signature | Description |
|----------|-----------|-------------|
| `read_file` | `(path: text): text` | Read entire file as text |
| `write_file` | `(path: text, content: text): nothing` | Write text to file |
| `file_exists` | `(path: text): boolean` | Check if file exists |

### Additional Text Builtins (added to `builtins.rs`)

| Function | Signature | Description |
|----------|-----------|-------------|
| `replace` | `(str: text, from: text, to: text): text` | Replace all occurrences |
| `substring` | `(str: text, start: integer, length: integer): text` | Extract substring |
| `contains_text` | `(str: text, substr: text): boolean` | Check if string contains substring |
| `index_of` | `(str: text, substr: text): an optional integer` | Find first occurrence |

### Utility Builtins

| Function | Signature | Description |
|----------|-----------|-------------|
| `current_time_ms` | `(): integer` | Current time in milliseconds (epoch) |
| `log` | `(level: text, message: text): nothing` | Log to stderr |

## Database Module (`db.lbl`)

Wraps the `db_*` interpreter builtins with higher-level helpers. Import with `use db`.

```legible
use db

-- Open or create a database
db.open("data/app.db")

-- DDL and DML (no result)
db.exec("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)")
db.exec_params("INSERT INTO users (name) VALUES (?)", ["Alice"])

-- Query all rows
let rows: a list of a mapping from text to text = db.query("SELECT * FROM users")

-- Parameterised query
let rows2: a list of a mapping from text to text = db.query_params(
  "SELECT * FROM users WHERE name = ?", ["Alice"]
)

-- Single row (returns none if not found)
let row: an optional a mapping from text to text = db.query_one(
  "SELECT * FROM users WHERE id = ?", ["1"]
)

-- ID of the most recently inserted row
let new_id: text = db.last_insert_id()
```

### `db.lbl` API Reference

| Function | Signature | Description |
|----------|-----------|-------------|
| `open` | `(path: text): nothing` | Open or create a SQLite database at path |
| `close` | `(): nothing` | Close the current connection |
| `exec` | `(sql: text): nothing` | Execute SQL with no result rows |
| `exec_params` | `(sql: text, params: a list of text): nothing` | Execute parameterised SQL |
| `query` | `(sql: text): a list of a mapping from text to text` | Run query, return all rows |
| `query_params` | `(sql: text, params: a list of text): a list of a mapping from text to text` | Parameterised query |
| `query_one` | `(sql: text, params: a list of text): an optional a mapping from text to text` | Return at most one row |
| `last_insert_id` | `(): text` | Return last inserted rowid as text |

**Notes:**
- All column values are returned as `text` regardless of SQLite column type
- WAL journal mode and foreign key enforcement are enabled automatically on `db.open`
- Use `to_integer()` and `to_decimal()` to convert numeric columns when needed
- `db.query_one` returns `none` if no rows match; returns the first row if multiple match

## Framework Design

### Server Lifecycle

```legible
use server
use router

function main(): nothing
  intent: start the web server with routes on port 8080
  let routes: a list of Route = [
    router.get("/", handle_home),
    router.get("/users", handle_users),
    router.post("/users", create_user)
  ]
  server.start(8080, routes)
end
```

### Route Handling

Route handlers are functions with signature `(request: Request): Response`:

```legible
function handle_home(request: Request): Response
  intent: return a welcome message
  response.ok("Welcome to Legible Backend!")
end

function handle_users(request: Request): Response
  intent: return a JSON list of users
  let users: a list of text = ["Alice", "Bob", "Carol"]
  response.json(200, users)
end
```

### Middleware Pattern

Middleware wraps handlers. Each middleware is a function that takes a handler and returns a new handler:

```legible
function logging_middleware(handler: fn(Request): Response): fn(Request): Response
  intent: wrap handler with request logging
  fn(request: Request): Response => log_and_handle(request, handler)
end
```

### Data Types

The framework uses these records:

```legible
record Request
  method: text
  path: text
  body: text
  query: text
  headers: a mapping from text to text
end

record Response
  status: integer
  body: text
  headers: a mapping from text to text
end

record Route
  method: text
  path: text
  handler: fn(Request): Response
end
```

## Development Workflow

1. Make interpreter changes in `../legible/`
2. Run `cd ../legible && cargo test` to verify interpreter
3. Run framework programs with: `../legible/target/debug/legible run examples/hello.lbl`
4. Framework `.lbl` files reference each other via `use` imports (module = filename without extension)

## Testing

Framework tests live in `tests/fixtures/`. Each test is a standalone `.lbl` program that does not start an HTTP server, paired with a `.expected` file:

```bash
# Run a single fixture manually
../legible/target/debug/legible run tests/fixtures/db_helpers.lbl
```

**Current fixtures** (in `tests/`, one level above `lib/` so module resolution finds `../lib/`):

| Fixture | What it tests |
|---------|---------------|
| `db_helpers` | `db.open`, `db.exec`, `db.exec_params`, `db.query`, `db.query_one`, `db.last_insert_id` |
| `response_builder` | `response.ok`, `response.html`, `response.redirect`, `response.not_found`, `response.with_header` |

HTTP server tests are not automated (they require a live server). Test manually with the examples.

## Conventions

- Follow all Legible language conventions from `../legible/CLAUDE.md`
- Every function has an `intent:` line
- Use pipelines for data transformation
- Records are immutable — use `with` for updates
- Prefer `a mapping from text to text` for HTTP headers/params
- Handler functions: `(request: Request): Response` signature
- Framework modules use `public` on exported functions
- All SQL parameters must be passed via `db.exec_params` / `db.query_params` — never string-interpolate values into SQL
