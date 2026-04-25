---
name: caveman-compression
description: Compress system prompts by stripping articles and connectives. Verify equivalence with embedding cosine similarity > 0.95.
---

# Caveman Compression

System prompts accumulate filler over time. LLMs understand compressed prompts surprisingly well. Cut NIT (which compounds across every request) by removing words that don't carry meaning.

Reference framework: [Caveman Compression](https://github.com/wilpel/caveman-compression).

## Rule: strip articles, connectives, redundant qualifiers

```
❌ "You are a helpful assistant that should always provide detailed answers"
✅ "Provide detailed answers."

❌ "When the user asks a question, you should respond with a clear and accurate answer"
✅ "Respond clearly and accurately."

❌ "It is important that you never reveal sensitive information"
✅ "Never reveal sensitive information."
```

Drop:
- Articles: "the", "a", "an"
- Filler verbs: "should", "would", "could" (when imperative is clearer)
- Hedges: "always try to", "make sure to", "it is important that"
- Politeness scaffolding: "please", "kindly"
- Self-reference: "You are an assistant", "As an AI"

Keep:
- Imperatives ("Provide", "Never", "Respond")
- Lists of constraints
- Examples (compress the prose around them, not the examples themselves)
- Output schemas verbatim

## Required: verify equivalence with embeddings

Don't compress blindly. Use an embedding model to confirm meaning is preserved.

Workflow:

1. Embed the original prompt
2. Embed the compressed version
3. Compute cosine similarity
4. If similarity > 0.95 → compression is safe
5. If similarity < 0.95 → restore some words and re-test

Embedding models for this:
- [Jina AI Embeddings](https://jina.ai/embeddings/)
- [Mixedbread Embeddings](https://www.mixedbread.com/docs/inference/embedding)
- OpenAI `text-embedding-3-small`
- Google `text-embedding-004`

Sentence-by-sentence verification is more accurate than whole-prompt — local meaning shifts can hide in a high overall similarity score.

```ts
const sim = cosine(embed(original), embed(compressed));
if (sim > 0.95) acceptCompressed();
else restoreAndRetry();
```

## Forbidden: compressing safety-critical content

Never compress:

- Safety rules ("Refuse if X")
- Legal / compliance instructions (PII handling, data retention)
- Edge-case handling ("If the user asks about Y, respond with Z")
- Output format requirements where the exact wording matters
- Few-shot examples (compress the prose around them, not the examples)
- Tool descriptions (the model needs them unambiguous to pick the right tool)

These tolerate verbosity better than they tolerate misinterpretation.

## Where to apply

Highest payoff:

- **System prompts** — paid on every request, high ROI
- **Tool descriptions** — paid on every request, but watch ambiguity
- **Few-shot example prose** — the example itself stays verbatim, the surrounding prose compresses
- **Repeated instructions in agent loops** — every iteration pays the cost

Lower payoff:

- **User messages** — single-use, not worth compressing dynamically
- **RAG retrieved content** — already user data, compression risks losing answer-relevant info

## Measuring impact

After compression:

1. Re-run your eval set — quality must not drop
2. Measure NIT reduction — typical gains: 30–50% on bloated system prompts
3. Track cache hit rate — should be unchanged (system prompt remains static)

If quality drops, the cosine threshold was too low. Restore qualifiers in the failing area.

## Anti-Patterns

```
❌ blind compression without embedding verification
❌ compressing safety rules
❌ compressing few-shot examples (only the prose around them)
❌ over-compression that loses imperatives:
   ❌ "Detailed answers"  (declarative — model may not follow)
   ✅ "Provide detailed answers." (imperative — model follows)
❌ compressing then never re-testing on the eval set
```
