---
name: prompt-caching
description: Configure providers and structure prompts for maximum cache hit rate. Anthropic, OpenAI, Gemini, Groq.
---

# Prompt Caching

## Provider Matrix

| Provider | Opt-in? | Min prefix tokens | How to enable | Docs |
|---|---|---|---|---|
| OpenAI | Automatic | 1,024 | Nothing | [docs](https://platform.openai.com/docs/guides/prompt-caching) |
| Anthropic | Opt-in | 1,024 (Sonnet/Haiku) / 2,048 (Opus) | `cache_control: { type: "ephemeral" }` breakpoints | [docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) |
| Google Gemini | Opt-in | 32,768 | Create `cachedContent` resource, reference its ID | [docs](https://ai.google.dev/gemini-api/docs/caching) |
| Groq | Automatic | varies | Nothing | [docs](https://console.groq.com/docs/prompt-caching) |

Implications:
- **Automatic providers (OpenAI, Groq)** — code does not opt in, but prompt structure still determines hit rate.
- **Anthropic** — without `cache_control`, no caching happens at all. Always set breakpoints.
- **Gemini** — 32× higher threshold; only worth setting up for long contexts (RAG, big docs).

## Mandatory Prompt Structure

Order content static → dynamic, top to bottom:

```
1. System prompt           (static)
2. Tool definitions        (static)
3. Few-shot examples       (static)
4. RAG / retrieved docs    (semi-dynamic)
5. Conversation history    (semi-dynamic, prefix grows)
6. Current user message    (always dynamic, always last)
```

## Forbidden: Dynamic Content in System Prompt

Any per-request value in the system prompt invalidates the entire cache prefix every request.

```jsonc
// ❌ FORBIDDEN
"system": "You are an assistant. Time: 2026-04-25T19:45Z. Session: 7f2b. User: jan@..."

// ✅ REQUIRED
"system": "You are an assistant.",
"messages": [{
  "role": "user",
  "content": "Time: 2026-04-25T19:45Z\nSession: 7f2b\nUser: jan@...\n\n<request>"
}]
```

Audit checklist for the system prompt — every one of these must be moved to the user message:

- Timestamps, dates
- Request IDs, trace IDs, session IDs
- User identifiers (name, email, ID, locale, plan tier)
- A/B test variant strings
- Random nonces
- Per-request feature flags

## Anthropic: Cache Breakpoints

Anthropic requires explicit `cache_control` markers. Up to **4 breakpoints** per request. Place at natural prefix boundaries:

```jsonc
{
  "system": [
    { "type": "text", "text": "<system prompt>", "cache_control": { "type": "ephemeral" } }
  ],
  "tools": [
    { "name": "search", "input_schema": {...}, "cache_control": { "type": "ephemeral" } }
  ],
  "messages": [
    { "role": "user", "content": [
      { "type": "text", "text": "<RAG context>", "cache_control": { "type": "ephemeral" } },
      { "type": "text", "text": "<user query>" }
    ]}
  ]
}
```

Each breakpoint creates a separately cached prefix. Without breakpoints, **nothing is cached**.

## Gemini: Explicit Cache Resources

Cache is a first-class resource. Create once, reference across requests:

```http
POST /v1beta/cachedContents
{
  "model": "models/gemini-2.5-flash",
  "contents": [{ "role": "user", "parts": [{ "text": "<long context>" }]}],
  "ttl": "3600s"
}
→ { "name": "cachedContents/abc123" }

POST /v1beta/models/gemini-2.5-flash:generateContent
{
  "cachedContent": "cachedContents/abc123",
  "contents": [{ "role": "user", "parts": [{ "text": "<query>" }]}]
}
```

Cache resources have a TTL and storage cost. Tune TTL to traffic pattern. Recreate on expiry.

## Cache Preheating

For session-bound conversations, fire a priming request at session start so the user's first real interaction hits a warm cache:

1. User opens session
2. Send a request with the full system prompt + tools + a trivial user message ("ready")
3. Discard the response
4. First real user request hits a warm cache

Particularly effective with Anthropic's explicit breakpoints — priming creates the cache entries that subsequent turns read from.

## Required: Read Cache Stats from Every Response

| Provider | Field |
|---|---|
| OpenAI | `usage.prompt_tokens_details.cached_tokens` |
| Anthropic | `usage.cache_read_input_tokens` + `usage.cache_creation_input_tokens` |
| Gemini | `usageMetadata.cachedContentTokenCount` |
| Groq | `usage.prompt_tokens_details.cached_tokens` |

Track in client telemetry. If hit rate < 50% in a multi-turn app, the prefix is leaking dynamic content.

## Hit Rate Targets

| App type | Target |
|---|---|
| Single-turn classification / extraction | 50–70% |
| Multi-turn chat with stable system prompt | 80–95% |
| RAG with stable knowledge base | 70–90% |
| Agent with growing tool history | 60–85% |

Below the target band → audit system prompt and tool definitions for dynamic content.

## Compaction Tradeoff

Memory compaction (see `memory-compaction.md`) rewrites history each turn → forces a cache miss on the new (smaller) prefix. Almost always a net win:

- Compacted history is much smaller → cache miss is cheap
- Without compaction, history grows monotonically → eventually too large to cache
- Cache rewarms on the *next* turn after compaction

Net: lose one turn of caching, save tokens on every subsequent turn.
