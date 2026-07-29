# Prompt Caching — A Conceptual Overview

*Companion to [claude-platform-conceptual-overview.md](claude-platform-conceptual-overview.md).
Read §2 of that document first — prompt caching only makes sense once you understand that the
Messages API is stateless.*

*For the mechanism underneath the rules below — KV cache, content-addressed lookup, and why
causal attention makes the prefix rule inevitable — see
[How Prompt Caching Actually Works](claude-prompt-caching-how-it-works.md).*

---

## 1. The problem it solves

The Messages API has no memory. Every request carries the entire conversation:

- Turn 21 re-sends all 20 prior turns.
- A 50KB system prompt is re-sent on *every single call*.
- An agentic loop re-sends the whole accumulated history on each iteration.

Without caching you pay full input-token price to re-process identical bytes over and over.
On a long agent run this dominates the bill.

Prompt caching lets Anthropic retain the *already-processed* form of a repeated prefix, so
later requests skip re-processing it. Reads cost roughly **10%** of normal input price.

## 2. Where it physically lives

Server-side, on Anthropic's infrastructure. There is nothing to install, nothing to run, and
no cache in your application.

Two scoping rules matter:

- **Organization-scoped** — your cache is not shared with anyone else, and you cannot read
  another org's.
- **Model-scoped** — switching models means a cold cache. This is why "use a cheap model for
  the sub-task" is expensive if you do it mid-conversation; spawn a subagent instead and keep
  the main loop on one model.

Entries carry a **5-minute TTL** by default, or **1 hour** if you ask for it. The clock
refreshes each time an entry is read, so steady traffic keeps a cache warm indefinitely. A gap
longer than the TTL drops it.

## 3. The one invariant

> **Prompt caching is a prefix match. Any byte change anywhere in the prefix invalidates
> everything after it.**

Every rule below follows from this sentence. Get the design right and caching works almost for
free; get it wrong and no amount of configuration will save you.

This isn't an arbitrary implementation constraint — it's what causal attention *means*. See
[How Prompt Caching Actually Works §5](claude-prompt-caching-how-it-works.md#5-the-important-part-causal-attention).

The request renders in a fixed order:

```
   tools   ──►   system   ──►   messages
   └────────────────────────────────────────┘
              the prefix, in byte order
```

The cache key is derived from the **exact bytes** up to each breakpoint. Change one character
on line 3 of a 2,000-line system prompt and everything downstream is invalidated — including
an entire conversation history that was previously cached.

Because `tools` renders first, a breakpoint on the last `system` block caches tools *and*
system together.

## 4. Turning it on

Add `cache_control` to a content block. Everything before and including that block becomes a
cache entry.

```python
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    system=[{
        "type": "text",
        "text": LARGE_SHARED_PROMPT,
        "cache_control": {"type": "ephemeral"},      # ← breakpoint
    }],
    messages=[{"role": "user", "content": "Summarize the key points"}],
)
```

For a 1-hour TTL: `{"type": "ephemeral", "ttl": "1h"}`.

There is also a **top-level** `cache_control` on `messages.create()` that auto-places the
breakpoint on the last cacheable block — the simplest option when you don't need fine-grained
placement.

`cache_control` is valid on any content block: system text blocks, tool definitions, and
message blocks of type `text`, `image`, `tool_use`, `tool_result`, or `document`.

### Limits

- **Max 4 breakpoints** per request.
- **Minimum cacheable prefix**, below which nothing caches — *silently*, with no error and
  `cache_creation_input_tokens: 0`:

| Model | Minimum |
|---|---:|
| Opus 5, Fable 5, Mythos 5 | 512 tokens |
| Opus 4.8, Sonnet 5, Sonnet 4.6, Sonnet 4.5, Opus 4.1 | 1,024 tokens |
| Opus 4.7, Haiku 3.5 | 2,048 tokens |
| Opus 4.6, Opus 4.5, Haiku 4.5 | 4,096 tokens |

Note this is **not monotonic across generations**. A 3K-token prompt caches on Opus 5 and
silently does not on Opus 4.6. If caching mysteriously stops working after a model change,
check this first.

## 5. Placement patterns

### Large system prompt shared across requests

Breakpoint on the last system block. Tools + system cache together.

### Multi-turn conversation

Breakpoint on the last content block of the most recently appended turn. Each request reuses
the whole prior conversation; earlier breakpoints remain valid read points, so hits accrue
incrementally as the conversation grows.

### Shared prefix, varying suffix

Many requests share a large preamble (few-shot examples, retrieved documents, instructions)
but differ in the final question. Put the breakpoint at the end of the **shared** portion —
*not* at the end of the whole prompt. Otherwise every request writes a distinct entry and
nothing is ever read.

```python
messages=[{"role": "user", "content": [
    {"type": "text", "text": SHARED_CONTEXT, "cache_control": {"type": "ephemeral"}},
    {"type": "text", "text": this_turns_question},   # no marker — differs every time
]}]
```

### When *not* to cache

If the first 1K tokens differ on every request, there is no reusable prefix. Adding
`cache_control` only pays the write premium with zero reads. Leave it off.

## 6. The design rule

**Stable content first, volatile content last.** Order the prefix by how often each piece
changes:

```
  never changes      →  tools (sorted deterministically), frozen system prompt
  per session        →  session context
                        │◄──── breakpoint(s) here
  per turn           →  conversation history
  per request        →  this turn's question, timestamps, IDs
```

The most common architectural mistake is interpolating something dynamic into the system
prompt — "current date: …", "user: …", "mode: …". That sits at the *front* of the prefix and
invalidates everything behind it. Inject dynamic context later in `messages` instead; a
message at turn 5 invalidates nothing before turn 5.

Likewise: don't add, remove, or reorder tools mid-conversation. Tools render at position 0, so
any change there kills the entire cache. Serialize them deterministically (sort by name).

## 7. Economics

| Operation | Cost relative to normal input |
|---|---|
| Cache **write**, 5-minute TTL | ~1.25× |
| Cache **write**, 1-hour TTL | ~2× |
| Cache **read** | ~0.1× |

Break-even:

- **5-minute TTL** — two requests. (1.25× + 0.1× = 1.35× vs. 2× uncached.)
- **1-hour TTL** — three requests. (2× + 0.2× = 2.2× vs. 3× uncached.)

The 1-hour TTL keeps entries alive across gaps in bursty traffic, but the doubled write cost
means it needs more reads to pay off. Default to 5 minutes unless you have measured idle gaps.

## 8. Verifying it works

The response `usage` object reports exactly what happened:

| Field | Meaning |
|---|---|
| `cache_creation_input_tokens` | Written to cache this request — you paid the ~1.25× premium |
| `cache_read_input_tokens` | Served from cache — you paid ~0.1× |
| `input_tokens` | Processed at full price (**the uncached remainder only**) |

Total prompt size is the **sum of all three**. If an agent ran for hours and `input_tokens`
shows 4K, the rest came from cache — check the sum, not the single field.

```python
u = response.usage
print(u.input_tokens, u.cache_creation_input_tokens, u.cache_read_input_tokens)
```

## 9. Silent invalidators

If `cache_read_input_tokens` is zero across repeated requests that *should* share a prefix,
something is changing the bytes. Grep for these in anything that feeds the prefix:

| Pattern | Why it breaks caching |
|---|---|
| `datetime.now()` / `Date.now()` in the system prompt | Prefix differs every request |
| `uuid4()` / request IDs early in content | Same — every request is unique |
| `json.dumps(d)` without `sort_keys=True`; iterating a `set` | Non-deterministic byte order |
| Session or user ID interpolated into the system prompt | Per-user prefix, no sharing |
| Conditional system sections (`if flag: system += …`) | Every flag combination is a distinct prefix |
| `tools=build_tools(user)` — tool set varies per user | Tools render at position 0; nothing caches |

The fix is always one of: move it after the last breakpoint, make it deterministic, or delete
it if it isn't load-bearing.

## 10. Not everything invalidates everything

There are three cache tiers, and a change only invalidates its own tier and below:

| Change | Tools | System | Messages |
|---|:---:|:---:|:---:|
| Tool definitions (add / remove / reorder) | ✗ | ✗ | ✗ |
| Model switch | ✗ | ✗ | ✗ |
| System prompt content | ✓ | ✗ | ✗ |
| `tool_choice`, images, toggling thinking | ✓ | ✓ | ✗ |
| Message content | ✓ | ✓ | ✗ |

*(✓ = survives, ✗ = invalidated)*

So you can vary `tool_choice` per request or toggle thinking without losing the tools+system
cache. Don't over-engineer around those. Only **tool-definition changes** and **model
switches** force a full rebuild.

### Escape hatches

Two of those rows have a cache-preserving alternative, both working the same way — move the
change out of the top-level request and into a system message placed *after* the cached
prefix:

| Instead of | Do this |
|---|---|
| Editing the top-level `system` field mid-conversation | Append a `{"role": "system", "content": "…"}` message to `messages[]` |
| Adding/removing entries in `tools` | Send `tool_addition` / `tool_removal` blocks in a system message *(beta, recent models)* |

The first is available today on several current models with no beta header, and it's also the
prompt-injection-safe channel for operator instructions — text smuggled into a user turn can
be forged, a `role: "system"` message cannot.

Model switching has no escape hatch; caches are model-scoped by construction.

## 11. Three non-obvious gotchas

**The 20-block lookback window.** Each breakpoint walks backward *at most 20 content blocks*
searching for a prior entry. An agentic turn that appends more than 20 blocks (common with
many tool_use/tool_result pairs) pushes the previous cache out of range, and the next request
silently misses. Fix: place an intermediate breakpoint roughly every 15 blocks in long turns.

**Concurrent requests can't share a write.** An entry becomes readable only once the first
response *begins streaming*. Fire N identical-prefix requests in parallel and all N pay full
price — none can read what the others are still writing. For fan-out: send one, await the
first streamed token, then fire the remaining N−1.

**Pre-warming.** To eliminate the cold-miss latency on the first real request, send a
`max_tokens: 0` request at startup. Prefill runs, the cache is written, and it returns
immediately with empty content and zero output tokens billed. Only worth it when first-request
latency is user-visible *and* there's a quiet moment before traffic (app startup, worker boot,
post-deploy). If requests arrive more often than the TTL, they keep the cache warm on their
own — a separate warm call is pure waste.

---

## The short version

1. It's a **prefix match** on exact bytes, rendered `tools → system → messages`.
2. Put **stable content first**, volatile content last. That single decision matters more than
   where you place markers.
3. Reads cost ~10%; writes cost ~25% extra. Break-even is two requests.
4. Check `cache_read_input_tokens`. If it's zero, something in your prefix is changing —
   usually a timestamp, a UUID, or a non-deterministic serialization.

*Note: model minimums, TTL options, and beta features change over time — check the live docs
at `/docs/en/build-with-claude/prompt-caching` for current specifics.*
