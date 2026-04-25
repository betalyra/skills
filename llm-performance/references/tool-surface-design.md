---
name: tool-surface-design
description: Design tools per use-case, return only what the model needs, audit MCP cost. Each tool call interrupts generation and risks a cache miss.
---

# Tool Surface Design

Every tool call:
1. Interrupts generation
2. Adds a round-trip
3. Risks a prompt cache miss on the next turn (if the conversation moves to a new replica/region)

Minimise tool calls per task and minimise tokens per call.

## Required: design tools per use-case, not per CRUD endpoint

The model needs to *accomplish goals*, not browse your data structures. Don't expose the REST API.

```jsonc
// ❌ CRUD passthrough — 3+ round-trips to book a flight
[
  { "name": "flights.search", "input_schema": {...} },
  { "name": "flights.get", "input_schema": {...} },
  { "name": "flights.book", "input_schema": {...} }
]

// ✅ use-case tool — 1 round-trip
{ "name": "bookFlight", "description": "Search and book a flight in one call", "input_schema": {...} }
```

When in doubt: read the tool list and ask "what would a junior engineer have to chain to complete a real user task?" That chain is your use-case tool.

## Required: tool output rules

Every tool implementation must:

- **Return only what the model needs** for the current task — never raw API dumps
- **Paginate** — 5 items if 5 are needed, never 500
- **Pre-format values** — currency strings, ISO dates → human dates, locale-aware translations
- **Truncate verbose fields** — long descriptions, embedded HTML, base64 blobs, debug metadata
- **Strip identifiers the model won't use** — internal DB UUIDs, audit timestamps, version numbers

```jsonc
// ❌ raw API response (typical 2KB+ per item)
{
  "id": "01HXYZ...", "createdAt": "...", "updatedAt": "...", "version": 7,
  "rawHtml": "<div>...</div>", "metadata": {...},
  "name": "...", "price": 2999, "currency": "USD"
}

// ✅ what the model needs
{ "n": "...", "p": "$29.99" }
```

## MCP: audit token cost before production

MCP token costs compound from multiple sources:

- **Schema injection** — every tool definition lives in the prompt
- **Tool count** — connecting one MCP server loads *all* its tools, even unused ones
- **Serialisation overhead** — protocol-level wrapping around every call/result
- **Result payload size** — MCP tools commonly return more data than the model needs

Multiple MCP providers easily add **tens of thousands of tokens** per request.

Required workflow:

1. Connect MCP for development / prototyping
2. Before production: count tokens per request with full MCP attached
3. Replace with direct integrations exposing only the use-case tools you need
4. Trim returned payloads at the integration boundary

## Code execution sandboxes (consider over tool zoos)

Anthropic reports up to [98.7% token reduction](https://www.anthropic.com/engineering/code-execution-with-mcp) when replacing MCP tool chains with code execution. The model writes and executes code in a sandbox using a few SDKs instead of orchestrating dozens of tools.

| Provider | Type | Boot time |
|---|---|---|
| [E2B](https://e2b.dev/) | Firecracker microVMs | ~150ms |
| [Daytona](https://www.daytona.io/) | Docker sandboxes | ~90ms |
| [Vercel Sandbox](https://vercel.com/docs/vercel-sandbox) | Ephemeral microVMs | — |
| [Cloudflare Workers](https://developers.cloudflare.com/workers-ai/) | V8 isolates | sub-ms |
| [Boxlite](https://github.com/nichochar/boxlite) | Local-first microVM | — |
| [Microsandbox](https://github.com/nichochar/microsandbox) | Self-hosted Rust microVM | < 200ms |

Stick to **Python or TypeScript** — LLMs know them well and they don't require compile steps that slow the interaction loop.

## Tool descriptions: be terse but unambiguous

The description goes in the prompt prefix. Cavemanning helps caching.

```jsonc
// ❌ verbose
"description": "This tool allows you to search for flights between two airports. It takes a departure airport code, an arrival airport code, and a date, and returns a list of flights matching the criteria."

// ✅ terse
"description": "Search flights. Input: from, to, date. Returns top 5 matches."
```

Don't compress so far that semantics blur — the description must still let the model pick the right tool.

## Anti-Patterns

```jsonc
// ❌ CRUD passthrough
[{name:"users.list"},{name:"users.get"},{name:"users.update"},{name:"users.delete"}]

// ❌ unbounded list returns
function list_orders() { return db.orders.findAll(); }  // → 5,000 items

// ❌ raw payload return
function getProduct(id) { return await api.get(`/products/${id}`); }  // → 2KB of metadata

// ❌ MCP shipped as-is to production without token audit

// ❌ tool description duplicating the schema
"description": "This tool takes a string parameter called 'query' which is the search query..."
// the schema already says that
```
