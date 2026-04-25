---
name: model-selection-and-routing
description: Procedure for picking and routing models. Discover the current setup, categorise the workload, propose changes (don't impose). Vendor-neutral — verify current model lineup before recommending names.
---

# Model Selection and Routing

This is a **procedure**, not a list of recommendations. The agent's job is to discover the developer's current setup, categorise the workload, and propose strategy changes — never silently swap providers or break running applications.

## Step 1: Discover the Current Setup

Before recommending anything, find out what's actually in use. In order of reliability:

1. **Read the code.** Look for:
   - Imported SDK / API client (constrains which providers are easily reachable without major refactor)
   - Model identifiers in API calls
   - Existing config: `thinking`, `reasoning_effort`, `max_tokens`, `stream`, `cache_control`, response schema mode
   - Any existing routing logic

2. **Ask the user** to fill gaps the code doesn't answer:
   - Are there constraints on which providers can be used? (vendor lock-in, compliance, billing, latency from EU/US)
   - What models does your provider currently offer in the fast/small tier?
   - Have you measured TTFT/NOT, or is "slow" subjective?

3. **WebFetch the provider's current model lineup** if the user is uncertain. Check the provider's docs or pricing page.

**Required:** treat any model identifier in your training data as potentially stale. Do not propose a specific model name without confirming it exists *now* in the user's provider catalogue (via code, user, or provider docs).

## Step 2: Categorise the Workload

| Workload shape | Strategy | See |
|---|---|---|
| Single task class, all simple (translation, classification, formatting, extraction, lookup) | Downgrade within same family | Step 3a |
| Single task class, all hard (deep analysis, code generation, multi-step reasoning) | Don't change model — apply other levers | Step 3a |
| Multiple distinct task classes with clear semantic boundaries | Classification-first routing | Step 3b |
| Single task class with variable complexity per request | Self-upgrade routing | Step 3c |

If unsure which row fits, ask the user about the request distribution. The shape of the workload determines the strategy.

## Step 3a: Single Task Class

### Simple → propose a downgrade

The current model is likely overkill. Propose:

> "This looks like [task type] — most providers offer a fast/small variant in the same family that handles this class well. Want me to look up your provider's current fast variant and switch to it?"

Then perform Step 1's lookup and confirm before editing the call site.

### Hard → don't change the model

Redirect to other performance levers:

- Prompt cache hit rate (`prompt-caching.md`) — usually the biggest win on stable system prompts
- Thinking budget (`thinking-budgets.md`) — cap rather than disable for hard tasks
- Output token reduction (`output-token-reduction.md`) — schema compaction, brevity instructions
- Streaming (`streaming-patterns.md`) — improves perceived speed without changing total time

## Step 3b: Classification-First Routing

When the app handles distinct task classes (e.g. *translate* vs *summarise* vs *generate report*), classify the request before calling a generative model so each goes to the right tier.

### Pick the classifier technique by app context

| Existing infra in the app | Categories are... | Use |
|---|---|---|
| App already uses embeddings (RAG, semantic search) | Clearly semantically distinct | Embedding similarity |
| App has access to a zero-shot classification API | Distinct enough for zero-shot | Provider-side zero-shot classification |
| No embedding infra, or categories are subtle | Anything | Small fast LLM with classification prompt |

### Embedding similarity (when the app has embeddings)

1. Pre-compute embeddings for representative prompts of each category
2. At request time, embed the incoming prompt
3. Cosine-similarity vs references; route to closest match

Adds an embedding call (much cheaper and faster than a generative call) plus near-zero similarity comparison. Reuses existing infrastructure if the app already embeds for other reasons.

### Small LLM classifier (when there's no embedding infra)

System prompt for the classifier:
```
Classify the user message as one of: TRANSLATE, SUMMARISE, REPORT.
Respond with one word.
```

Constrain tightly: small fast model, `max_tokens: 5`, thinking off. Adds one small-model call per request — predictable overhead.

## Step 3c: Self-Upgrade Routing

When complexity varies *within* a single task class — e.g. "generate analysis report" where some are one-paragraph summaries and others require multi-page reasoning — classify-first guesses badly because the categories aren't separable. Use **self-upgrade**: send everything to the fast model first, watch the stream, escalate when the model signals it can't handle the request.

### Canonical pattern: self-assessment up front

The fast model receives an instruction to assess the task *before* producing output. Implement the escalation as a tool call the application intercepts mid-stream.

Tool definition presented to the fast model:

```jsonc
{
  "system": "<original system prompt>\n\nIf you assess this task as beyond your reliable capability — multi-step reasoning, deep analysis, complex constraints, large code generation — call upgrade_model BEFORE producing any output. Otherwise proceed normally.",
  "tools": [
    {
      "name": "upgrade_model",
      "description": "Escalate to a more capable model. Call before producing output if the task is too complex for reliable handling.",
      "input_schema": {
        "type": "object",
        "properties": {
          "reason": { "type": "string", "description": "Brief reason for escalation" }
        },
        "required": ["reason"]
      }
    }
  ]
}
```

### Streaming application loop (pseudocode)

The agent **always** streams. Watch the stream for the `upgrade_model` tool call; abort and re-run with the bigger model if it appears.

> Pseudocode below — adapt to the codebase's idiomatic style (async iteration, Effect generators, observables, callbacks). Match the surrounding code, don't paste this verbatim.

```
function answerStreaming(messages):
    stream ← fastModel.completeStream(messages, tools=[upgrade_model])

    for each chunk in stream:
        if chunk is tool_call("upgrade_model"):
            abort stream
            upgradeContext ← messages + ["escalating: " + chunk.reason]
            return frontierModel.completeStream(upgradeContext)   # terminal — no upgrade tool
        else:
            emit chunk to client
```

### Secondary path: validation-triggered escalation

Some failures only show up after the fast model starts producing output (schema violation, malformed structured output, contradicted constraint). When fail-fast validation (`fail-fast-validation.md`) trips mid-stream, escalate to the bigger model with the partial output as context, so it can correct rather than redo from scratch.

```
function answerStreaming(messages):
    stream ← fastModel.completeStream(messages, tools=[upgrade_model])
    partial ← ""

    for each chunk in stream:
        if chunk is tool_call("upgrade_model"):
            abort stream
            return frontierModel.completeStream(messages + ["escalating: " + chunk.reason])

        if chunk fails schema validation:
            abort stream
            upgradeContext ← messages
                + ["assistant attempted: " + partial]
                + ["validation failed: " + error + ". Produce valid output."]
            return frontierModel.completeStream(upgradeContext)

        partial ← partial + chunk
        emit chunk to client
```

Note: emitting chunks to the client before they're validated means the UI may need to retract or restart the rendered output if validation later fails. See `streaming-patterns.md` and `fail-fast-validation.md` for the UX patterns.

### Required setup

- **Top model in the chain has no `upgrade_model` tool** — it's terminal. Otherwise infinite escalation.
- **Light thinking budget on the fast model** improves self-assessment accuracy (the model needs to reason about whether it can handle the task before it answers). Pure-zero thinking can hurt escalation quality. Test the trade-off vs latency.
- **Track escalation rate** in client telemetry. If escalation rate > ~30%, the fast model is the wrong tier — promote the default upward, or switch to classification-first.

### Cost profile

- Easy requests: zero overhead (single fast-model call).
- Escalated requests: ~2× cost and latency (one fast attempt + one frontier call).

Optimal when most requests in the workload are easy. Worst case when half the requests escalate — at that point classification-first is cheaper on average.

## Greenfield vs Existing App

The two contexts call for different defaults:

| | Greenfield | Existing app |
|---|---|---|
| Default model | Smallest fast variant in the user's chosen family | Whatever's currently configured |
| Identity change (provider/model swap) | Pick a sensible default; mention the choice | Always ask first |
| Adding routing | Start with no routing; add when workload demands it | Propose; never silently refactor agent loop |
| Safe perf edits (cache breakpoints, prompt restructuring, parallelising independent calls) | Apply directly | Apply directly + mention |
| Risky perf edits (`max_tokens` cap, disabling thinking, schema changes, response-format changes) | Apply with sane defaults | Ask first — could break the application |

**Principle:** be optimistic and assertive on greenfield; conservative on existing apps. Anything that might change behavior in a running production app must be confirmed with the user before editing.

## Anti-Patterns

```
❌ Recommending a specific model name from training data without verifying it exists in the provider's current catalogue
❌ Silently swapping providers in an existing app to optimise latency
❌ Capping max_tokens or disabling thinking on an existing app without asking
❌ Adding classification routing when the workload is a single task class
❌ Adding self-upgrade routing when categories are already clearly separable (use classification — cheaper)
❌ Giving the top model in the upgrade chain access to upgrade_model (infinite escalation)
❌ Self-upgrade with thinking fully off on the fast model (degrades self-assessment quality)
❌ Self-upgrade implemented on non-streaming completions (defeats the early-abort benefit; always stream)
❌ Pasting the pseudocode loop verbatim into a codebase that uses different idioms (Effect generators, RxJS, etc.) — translate, don't transliterate
```
