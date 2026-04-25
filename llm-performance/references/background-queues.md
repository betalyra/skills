---
name: background-queues
description: Push side-effects and post-processing out of the request path. Independent calls fan out in parallel.
---

# Background Queues

Only work that *must* complete before the user sees the response belongs in the request loop. Everything else queues.

## Required: queue all side-effectful tools

Tools with side-effects (DB writes, third-party API calls, email/SMS, payment processing) must:

1. Validate the input synchronously
2. Enqueue the work
3. Return an acknowledgement immediately
4. Execute async out-of-band

```ts
// ❌ blocks the agent loop
async function sendEmail({ to, body }) {
  await smtp.send({ to, body });        // 200–2000ms
  await db.logEmail({ to, sentAt });    // 50ms
  return "sent";
}

// ✅ enqueue, return
async function sendEmail({ to, body }) {
  validate({ to, body });
  await queue.enqueue("send-email", { to, body });
  return "queued";
}
```

The agent's next reasoning step doesn't depend on the email actually being sent — it just needs to know the request was accepted.

## Required: post-processing always queues

Operations that happen *after* the user's response:

- Memory compaction (`memory-compaction.md`)
- Embedding updates for new content
- Analytics events
- Audit logging
- Cache warming for next session
- Re-ranking, re-indexing

None of these block the user. All queue.

## Required: parallelise independent calls

Sequential `await` for independent operations is a common anti-pattern. Fan out:

```ts
// ❌ sequential — total = sum of latencies
const user = await getUser(id);
const orders = await getOrders(id);
const billing = await getBilling(id);

// ✅ parallel — total = max of latencies
const [user, orders, billing] = await Promise.all([
  getUser(id),
  getOrders(id),
  getBilling(id),
]);
```

For agent tool calls: most providers support **parallel tool calls** in a single response. The agent emits multiple `tool_use` blocks; the runtime executes all of them concurrently before returning results.

| Provider | Parallel tool calls |
|---|---|
| Anthropic | Multiple `tool_use` blocks in one response |
| OpenAI | `tool_calls` array; execute concurrently |
| Gemini | `functionCalls` array; execute concurrently |

Don't serialise these in your tool executor.

## Queue infrastructure

Use whatever queue your stack already has:

- Per-request job queue (Cloudflare Queues, SQS, BullMQ, Inngest, Trigger.dev)
- Lightweight in-process (`queueMicrotask`, `setImmediate`) when durability isn't required
- Database-backed outbox pattern when transactional consistency matters

Skill is queue-agnostic — pick what fits the rest of the system.

## Required: error handling for queued work

Queued work fails out of the user's view. Required:

- Retry with exponential backoff
- Dead-letter queue for repeated failures
- Alerting on DLQ growth
- Idempotency on the work itself (queues deliver at-least-once)

The agent must not assume queued work succeeded — it eventually might not. For work the agent depends on (rare in this pattern), use synchronous calls instead.

## Anti-Patterns

```ts
// ❌ blocking side-effect in tool execute
async function processPayment({ amount, card }) {
  const result = await stripe.charge({ amount, card });  // 1–5 seconds
  return result;
}

// ❌ sequential awaits for independent reads
const a = await db.users.find(id);
const b = await db.orders.find(id);  // independent of a

// ❌ post-processing in the request path
async function turn(msg) {
  const reply = await llm.complete({ ... });
  await updateAnalytics(reply);     // user waits for analytics
  await updateEmbeddings(reply);    // user waits for embeddings
  return reply;
}

// ❌ awaiting queue work that should be fire-and-forget
await queue.enqueue("send-email", { ... });  // .enqueue should resolve in <5ms; don't await additional confirmations
```
