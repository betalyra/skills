# Betalyra Skills

Agent skills used at [Betalyra](https://betalyra.com) for working on production AI applications.

Distributed via [skills.sh](https://skills.sh) — install with `npx skills`.

## Skills

| Skill | Repo | What it does |
|---|---|---|
| [`llm-performance`](./llm-performance) | `betalyra/skills` | Latency, throughput, and cost rules for LLM-calling code. Provider-impartial (Anthropic / OpenAI / Gemini / Groq), framework-agnostic. |
| [`effect-best-practices`](https://github.com/betalyra/effect-skills/tree/main/effect-best-practices) | [`betalyra/effect-skills`](https://github.com/betalyra/effect-skills) | Effect-TS patterns for services, errors, layers, schemas, and atoms. Lives in a separate repo for now; may migrate here. |

More to come.

## Install

Install all skills in this repo:

```bash
npx skills add betalyra/skills
```

Install a specific skill:

```bash
npx skills add betalyra/skills --skill llm-performance
```

Install globally (available across all projects):

```bash
npx skills add betalyra/skills --skill llm-performance -g
```

Install for a specific agent only:

```bash
npx skills add betalyra/skills --skill llm-performance -a claude-code
```

Install `effect-best-practices` (separate repo):

```bash
npx skills add betalyra/effect-skills --skill effect-best-practices
```

See [vercel-labs/skills](https://github.com/vercel-labs/skills) for the full CLI reference.

## License

[MIT](./LICENSE)
