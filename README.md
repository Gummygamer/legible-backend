# Legible Backend

A web backend framework written in the [Legible](../legible) programming language. It provides routing, request/response handling, middleware, JSON support, and SQLite database access — all in Legible's readable, pipeline-oriented syntax.

## Prerequisites

- Legible interpreter built at `../legible/target/debug/legible` (run `cd ../legible && cargo build`)

## Quick Start

```bash
# From the legible-backend directory:
../legible/target/debug/legible run examples/hello.lbl
# Open http://localhost:8080
```

## Framework Modules

| Module | Purpose |
|--------|---------|
| `server.lbl` | Server lifecycle: `server.start(port, routes)` |
| `router.lbl` | Route construction: `router.get(path, handler)`, `router.post(...)` |
| `request.lbl` | Request parsing helpers: query params, body parsing |
| `response.lbl` | Response builders: `response.ok`, `response.html`, `response.json_response`, `response.redirect` |
| `middleware.lbl` | Middleware chain composition |
| `json.lbl` | JSON encode/decode wrappers |
| `db.lbl` | SQLite helpers: `db.open`, `db.exec_params`, `db.query_params`, `db.query_one` |

## Hello World Server

```
use server
use router
use response

function handle_home(request: Request): Response
  intent: return a plain text greeting
  response.ok("Hello from Legible Backend!")
end

function main(): nothing
  intent: start server on port 8080 with a single route
  let routes: a list of Route = [
    router.get("/", handle_home)
  ]
  server.start(8080, routes)
end
```

## JSON API

```
use server
use router
use response
use json

function handle_users(request: Request): Response
  intent: return a JSON list of usernames
  let users: a list of text = ["Alice", "Bob", "Carol"]
  let body: text = json.encode(users)
  response.json_response(200, body)
end
```

## SQLite Database

```
use db

-- Open once at startup
db.open("data/app.db")
db.exec("CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT)")

-- Insert
db.exec_params("INSERT INTO items (name) VALUES (?)", ["widget"])
let new_id: text = db.last_insert_id()

-- Query
let rows: a list of a mapping from text to text = db.query("SELECT * FROM items")

-- Single row lookup
let item: an optional a mapping from text to text = db.query_one(
  "SELECT * FROM items WHERE id = ?", [new_id]
)
```

All column values are returned as `text`. Use `to_integer()` and `to_decimal()` to convert numeric values.

## Route Handlers

Every handler has the signature `(request: Request): Response`:

```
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
```

## Running Tests

```bash
# From legible-backend directory:
../legible/target/debug/legible run tests/response_builder.lbl
../legible/target/debug/legible run tests/db_helpers.lbl
```

## Examples

| File | Description |
|------|-------------|
| `examples/hello.lbl` | Minimal single-route server |
| `examples/json_api.lbl` | JSON REST API with multiple endpoints |
| `examples/todo_api.lbl` | Full CRUD todo API with SQLite persistence |
