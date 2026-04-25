---
name: model-selection-and-routing
description: Pick the fastest model that's good enough; route harder requests to a frontier model. Strategies from simple LLM classifier to fine-tuned encoder.
---

# Model Selection and Routing

## Default to a fast small variant

Every major family ships a fast small variant. Start there. Promote only when quality fails the task.

| Family | Fast variant | Notes |
|---|---|---|
| Anthropic | [Claude Haiku](https://www.anthropic.com/claude/haiku) | Fastest in family, high throughput |
| OpenAI | [Mini / Nano](https://openai.com/api/) | Strong at structured output |
| Google | [Gemini Flash / Flash Lite](https://deepmind.google/technologies/gemini/flash/) | Best quality-to-speed ratio in many benchmarks |

## Open-source + inference providers

OSS models served on inference-optimised infra often beat hosted APIs on TPS:

| Provider | What |
|---|---|
| [Groq](https://groq.com/) | LPU silicon, exceptional TPS for Llama/Qwen/Kimi |
| [Together](https://www.together.ai/) | Broad OSS catalogue, serverless endpoints |
| [Fireworks](https://fireworks.ai/) | Optimised inference + fine-tuning |
| [OpenRouter](https://openrouter.ai/) | Meta-router across providers without code changes |

OSS model families to consider: [Deepseek](https://deepseek.com/), [Qwen](https://qwen.ai/), [Hermes](https://nousresearch.com/), [Minimax](https://www.minimax.io/), [GLM](https://z.ai), [Mistral](https://mistral.ai/).

## Text diffusion (early stage)

Generate full output in parallel instead of token-by-token. Inherently faster than autoregressive. Worth tracking:

- [InceptionLabs Mercury](https://www.inceptionlabs.ai/)
- [Google Gemini Diffusion](https://deepmind.google/models/gemini-diffusion/)
- [Bytedance Seed Diffusion](https://seed.bytedance.com/en/seed_diffusion)

## Routing strategies (simple → sophisticated)

### 1. LLM classifier

Small fast model returns a category. One extra request, but minimal output.

```
System: Classify the user message as SIMPLE or COMPLEX.
SIMPLE: greetings, lookups, short answers, formatting.
COMPLEX: multi-step reasoning, code generation, analysis.
Respond with one word: SIMPLE or COMPLEX.
```

Then route to fast or frontier model based on the response.

### 2. Logprobs classifier

Faster + cheaper than (1). Request 1 token with `logprobs: true`, decide from probability distribution.

```jsonc
// Response
{ "token": "SIMPLE", "logprob": -0.12 }
// → e^(-0.12) ≈ 0.89 confidence
```

Threshold the probability (e.g. > 0.8 → fast, else frontier). Available on [OpenAI](https://platform.openai.com/docs/api-reference/chat/create) and OpenAI-compatible providers.

### 3. Embedding similarity

No generative call at runtime. Pre-compute reference embeddings; cosine-similarity at request time.

1. Pre-compute embeddings for representative prompts of each category
2. At request time, embed the incoming prompt
3. Compare against references via cosine similarity
4. Route to closest match

Embedding models are far cheaper and faster than generative ones. [Jina AI](https://jina.ai/classifier/) offers this turnkey.

### 4. Fine-tuned classifier

Encoder + dense layer trained on your traffic. Sub-millisecond on CPU, near-perfect on your workload. Requires labelled data.

Base models:
- [EmbeddingGemma](https://ai.google.dev/gemma/docs/embeddinggemma)
- [Jina AI Embeddings](https://jina.ai/embeddings/)
- [Mixedbread Embeddings](https://www.mixedbread.com/docs/inference/embedding)

## Combine routing with thinking budgets

The classifier output drives both **which model** and **how much thinking**:

| Classification | Model | Thinking budget |
|---|---|---|
| Trivial (greeting, format) | small/fast | disabled |
| Simple lookup | small/fast | disabled |
| Multi-step | frontier | low (1024) |
| Deep reasoning | frontier | high |

See `thinking-budgets.md` for per-provider config.

## TPS as the comparison metric

When evaluating models/providers, compare **tokens per second** at your typical NIT/NOT, not just price. [artificialanalysis.ai](https://artificialanalysis.ai/) tracks live benchmarks across providers.
