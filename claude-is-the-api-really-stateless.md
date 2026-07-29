# Is the API Really Stateless?

*Companion to [claude-platform-conceptual-overview.md](claude-platform-conceptual-overview.md).
An aside for the careful reader who noticed a contradiction.*

---

## The objection

The overview says the Messages API is stateless. The caching document says Anthropic retains
the processed form of your prompt prefix for 5 minutes to an hour, server-side.

Those look incompatible. If the server is storing something derived from my last request, in
what sense is it stateless?

It's a good objection, and the answer is not "well, technically" — it's that **"stateless" is
a claim about the protocol contract, not about whether servers store bytes.**

## The test

> If every cache entry were wiped between two of your requests, would your code break?

No. It would run slower and cost more. Same responses, same conversation, same correctness.
Nothing you'd have to handle.

Now run the same test on a Managed Agents session. Wipe it and the conversation is gone; your
`session_id` refers to nothing; your code is broken.

That difference — **does the client break, or does it just get slower** — is the entire
distinction. State you *depend on* is state. State that only affects cost is an optimization.

## Three properties that keep it stateless

**You still send everything.** The cache never lets you omit a turn. If the API were stateful
you would send a conversation ID plus a delta; instead you send all twenty turns on turn
twenty-one, every single time. Caching changes what it *costs* to send them, not whether you
have to.

**It's keyed by content, not identity.** You never receive a cache handle. There is no ID to
hold, nothing to list, reference, invalidate, or delete. An entry is a pure function of bytes
you already sent — which is why changing one character produces a *different* entry rather
than updating an existing one.

**It's semantically transparent.** A hit and a miss deliver the same prompt to the model.
Nothing about the response content depends on whether an earlier request warmed anything.

The clean analogy is memoizing a pure function. `memoize(f)` stores results across calls, but
`f` is still pure and callers still pass every argument. Or a CDN in front of a stateless web
service: the service is stateless; the cache sits beside it.

## Where there genuinely is state

Being precise cuts both ways. The cache is real server-side state, and it isn't perfectly
invisible:

**It's observable.** `cache_read_input_tokens` tells you whether a previous request happened.
That is information about history leaking back to you — confined to the cost channel, but
real. A theoretically pure stateless API would give you no way to detect that a prior call
occurred.

**It's order-dependent.** An entry becomes readable only once the first response *begins
streaming*. Fire N identical requests in parallel and all N miss, because none can read what
the others are still writing. The timing of earlier requests changes what you pay. That is
genuine order-sensitivity at the performance layer.

**It has retention and security consequences.** Caches are organization-scoped precisely
*because* they are state. Data derived from your prompts persists for minutes to an hour,
which is why zero-data-retention configurations interact with these features at all. "It's
just an optimization" is not an answer to a compliance question.

So the accurate formulation:

> **The Messages API is semantically stateless. Prompt caching is an optimization layer with
> observable cost effects and no observable semantic effects.**

The conversational model is unchanged: you own the history, you resend it, the server has no
idea who you are between calls.

## What's actually stateful on the platform

The word "stateless" applies to `/v1/messages` specifically — not to everything Anthropic
ships. It's worth knowing which is which, because the two demand different code:

| Feature | Stateful? | What persists |
|---|---|---|
| **Messages API** (`/v1/messages`) | **No** | Nothing you depend on |
| Prompt caching | No *(optimization only)* | Processed prefix, 5 min – 1 hr |
| Files API | **Yes** | Uploaded files, until you delete them |
| Message Batches | **Yes** | A batch you poll; results retained for weeks |
| Code execution containers | **Yes** | A container reusable by ID for up to 30 days |
| Managed Agents — agents | **Yes** | Versioned config objects |
| Managed Agents — sessions | **Yes** | Conversation, container, event history |
| Managed Agents — memory stores | **Yes** | Documents surviving across sessions |

The pattern: **stateful things give you an ID.** `file_id`, `batch_id`, `container_id`,
`agent_id`, `session_id`. If a feature hands you a handle, you're holding state — you own its
lifecycle, and you can leak it. Prompt caching hands you nothing, which is the tell.

## Why the distinction earns its keep

This isn't pedantry; three practical properties fall out of it.

**Retries are safe.** Resending an identical request has no side effect on server-side
conversation state, because there isn't any. No idempotency keys, no "did my first attempt
half-commit a turn?" That's why the SDKs retry 429s and 5xxs automatically without asking you.

**No session affinity.** Any request can go to any of your workers. Nothing needs to be
sticky, nothing needs to be shared between processes, and horizontal scaling is trivial —
because the conversation lives in the array *you* hold, not in a server you have to route back
to.

**Conversation state is fully yours to manipulate.** You can edit history, drop turns, splice
in synthetic assistant messages, fork a conversation into three branches, or replay one from
an hour ago. None of that is a supported "feature" — it's just a consequence of the history
being data you own rather than a server resource you query.

Every one of those disappears the moment you move up to Managed Agents, which is the real
trade: you hand over the loop and the sandbox, and in exchange you take on a session lifecycle
to manage.

---

## The short version

1. **Stateless is a contract, not a claim about disks.** The contract is: send everything, and
   the server needs no memory of you.
2. **The test is what breaks.** Wipe the cache and you pay more. Wipe a session and you've
   lost the conversation.
3. Prompt caching stores real bytes, but you can't name them, depend on them, or observe them
   in the response content — only in the bill.
4. **Stateful features hand you an ID.** Caching doesn't. That's the tell.
