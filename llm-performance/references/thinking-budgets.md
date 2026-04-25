---
name: thinking-budgets
description: Disable or cap thinking/reasoning. On by default in modern frontier models — biggest hidden TTFT contributor.
---

# Thinking Budgets

Extended thinking (reasoning) generates internal tokens before the first user-visible token. **NTT** (number of thinking tokens) is often the largest contributor to TTFT in modern frontier models, and it's frequently *on by default*.

If you haven't configured thinking, you're paying this latency tax on every request — including trivial ones.

## Required: configure thinking explicitly

Don't accept the provider default. Decide per use case:

| Task type | Thinking |
|---|---|
| Classification, formatting, lookups | disabled |
| Simple reasoning, light planning | low budget (1024) |
| Multi-step analysis, code generation | medium budget |
| Hard math, complex agent planning | high budget |

## Provider Matrix

### Anthropic — `thinking` object

```jsonc
// disable
{ "thinking": { "type": "disabled" } }

// enable with cap
{ "thinking": { "type": "enabled", "budget_tokens": 1024 } }
```

Thinking tokens count toward `max_tokens`. Reserve budget accordingly.

### OpenAI — `reasoning_effort`

```jsonc
// minimal (effectively disabled where supported)
{ "reasoning_effort": "minimal" }

// graduated levels
{ "reasoning_effort": "low" }     // small budget
{ "reasoning_effort": "medium" }  // default for reasoning models
{ "reasoning_effort": "high" }    // largest budget
```

Use `max_completion_tokens` to cap total output (visible + reasoning).

### Google Gemini — `thinking_config`

```jsonc
// disable (where supported)
{ "thinking_config": { "thinking_budget": 0 } }

// cap
{ "thinking_config": { "thinking_budget": 1024 } }
```

Some models (Gemini 2.5 Pro) **cannot fully disable** — they only allow capping. Test minimum quality at small budgets.

## Required: combine with model routing

Use the routing classifier (`model-selection-and-routing.md`) to set thinking dynamically per request:

```ts
const classification = classify(userMessage);  // SIMPLE | COMPLEX

const config = classification === "SIMPLE"
  ? { thinking: { type: "disabled" } }
  : { thinking: { type: "enabled", budget_tokens: 2048 } };
```

This pairs the model and the thinking budget to the actual task complexity.

## Required: track NTT separately from NOT

Thinking tokens are reported separately:

| Provider | Field |
|---|---|
| Anthropic | `usage.cache_creation_input_tokens` (no — wrong field) — check response shape; reasoning tokens appear in the response content blocks |
| OpenAI | `usage.completion_tokens_details.reasoning_tokens` |
| Gemini | `usageMetadata.thoughtsTokenCount` |

If NTT > NOT for trivial tasks, the budget is mis-configured.

## Anti-Patterns

```jsonc
// ❌ no thinking config — accepts provider default
{ "model": "...", "messages": [...] }

// ❌ high thinking budget for classification tasks
{ "thinking": { "type": "enabled", "budget_tokens": 8192 }, ... "Classify as A/B/C" }

// ❌ thinking enabled with very low max_tokens
// → model thinks, exhausts budget, returns empty visible response
{ "thinking": { "type": "enabled", "budget_tokens": 4096 }, "max_tokens": 4500 }

// ❌ same thinking budget for every request regardless of complexity
```

## Quality regression check

When disabling or lowering thinking, verify quality on a representative eval set. Common failure modes when budget is too low:

- Tasks requiring multi-step arithmetic (model skips steps)
- Code generation with non-trivial logic (model produces incomplete or wrong code)
- Constraint-heavy planning (model violates constraints)

If quality regresses, raise the budget for that task class — don't restore the global default.
