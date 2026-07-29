# How Prompt Caching Actually Works

*Companion to [claude-prompt-caching.md](claude-prompt-caching.md), which covers how to use it.
This document covers the mechanism underneath — enough that the rules stop being a list to
memorise and become things you can derive.*

---

## Why bother with the mechanism

The usage rules look arbitrary on first read. Why does one changed byte destroy everything
downstream but nothing upstream? Why is the discount on input tokens only? Why is there a TTL
at all? Why must the render order be fixed?

Every one of those is a consequence of two facts: **prompt caching is retained KV cache**, and
**attention is causal**. Once you have those, you can work the rules out rather than remember
them.

## 1. Prefill and decode

Serving one request splits into two phases with very different characteristics:

| Phase | What happens | Bound by |
|---|---|---|
| **Prefill** | Read the entire input; compute key/value vectors for every input token | compute |
| **Decode** | Generate output tokens one at a time, attending over those vectors | memory bandwidth |

Prefill is parallelisable across the whole prompt — the model can process all input tokens at
once. Decode is inherently sequential: each output token depends on the one before it.

Hold onto this split. It's where the entire pricing model comes from.

## 2. The KV cache

Attention for any given token requires the **key** and **value** vectors of every token
preceding it, at every layer. Recomputing those at each generation step would be quadratic and
wasteful, so they're computed once and retained for the duration of the request. That store is
the **KV cache**.

This is universal. Every transformer served anywhere works this way; it isn't a feature and
you can't turn it off.

Normally those tensors are discarded once the response completes. The next request starts
cold, even if it shares 95% of its prompt with the last one.

## 3. What prompt caching adds

Prompt caching is **retaining the KV tensors across requests** instead of discarding them,
addressed by a hash of the prefix that produced them.

```
  without caching                    with caching
  ───────────────                    ────────────
  request 1: prefill 20 turns        request 1: prefill 20 turns → store
             decode                             decode
  request 2: prefill 21 turns        request 2: load 20 turns from cache
             decode                             prefill turn 21 only
                                                decode
```

Three things are layered on top of the raw mechanism to make it a product: content-addressed
lookup, time-to-live, and a pricing model. Those are the parts you interact with.

So the two terms name different things:

- **KV cache** — the transformer mechanism, present in every request whether you opt in or not.
- **Prompt caching** — the product: cross-request persistence, addressing, breakpoints, TTLs,
  and billing.

## 4. Content-addressed lookup

There is no conversation object on the server, and no session to attach a cache to. The lookup
key is derived from the **exact bytes of the prefix**, scoped by organisation and model.

When a request arrives the server does not ask *"which conversation is this?"* It asks:

> *"Have I already processed these exact bytes, for this org, on this model?"*

```
  request arrives
        │
        ▼
  hash(org + model + prefix bytes up to breakpoint)
        │
        ├── found   ──► load stored K/V, skip that prefill  → cache_read_input_tokens
        └── absent  ──► prefill it, store the result        → cache_creation_input_tokens
```

**The conversation you resend is the lookup key.** This is why "you must send the full history
every time" and "the server is stateless" are not in tension — they're the same fact. Handing
over the whole prefix is precisely what lets a server with no memory of you recognise it.

### It's a chain of prefixes, not one key

Hashing the *entire* conversation would never hit anything — every turn produces a new
conversation, so every request would miss. It works because it keys on **prefixes**, and a
conversation accumulates entries at successive points:

```
[tools][system]                                  ← entry A
[tools][system][turn 1][turn 2]                  ← entry B
[tools][system][turn 1][turn 2][turn 3][turn 4]  ← entry C
```

Turn 5 arrives carrying all of it, matches the longest prefix already stored (entry C), and
prefills only what's new. Hits therefore accrue *incrementally* as a conversation grows, rather
than being all-or-nothing.

The search itself is bounded: each breakpoint walks backward **at most 20 content blocks**
looking for a prior entry. That bound is why an agentic turn appending more than 20 blocks —
many `tool_use`/`tool_result` pairs — pushes the previous entry out of range and silently
misses.

## 5. The important part: causal attention

Attention is **causal**. Token *N*'s key and value vectors are computed from tokens 1…*N* and
nothing after. The future cannot influence them.

Two consequences follow, and they are the foundation of the whole feature:

**Prefix reuse is mathematically sound.** Cached K/V for turns 1–20 is correct regardless of
what turn 21 turns out to be. The stored tensors don't "assume" anything about the
continuation, so they can be reused against any suffix.

**A change at position *N* invalidates position *N* onward — and nothing before it.**

```
  [────────── unchanged ──────────][X][──── everything after ────]
   K/V still valid, reusable        │   K/V computed over different
                                    │   input — mathematically wrong
                                    └── one byte changed here
```

That "one changed byte destroys everything downstream" rule is not a policy someone chose to
simplify the implementation. It is what causal attention *means*. There is no version of this
system where a mid-prefix edit could preserve the tail.

It also explains why the fix is always *ordering*: put stable content early and volatile
content late, so the invalidation boundary falls as far right as possible.

## 6. What is cached is the input, never the output

The most common misconception: a cache hit does **not** return a stored response.

What's stored is the K/V tensors — the model's digested reading of the prompt. Generation still
runs fresh on every request. Ask the same cached question twice and you can get two different
answers.

```
  cache miss:   [ prefill 20 turns ] + [ generate answer ]
  cache hit:    [ ▓▓▓▓ skipped ▓▓▓▓ ] + [ generate answer ]   ← still fresh
```

Two things fall out of this:

**The pricing shape.** The discount lands on **input** tokens only, because input processing is
the only thing being reused. Output is always full price because output is always newly
generated. There is no plausible pricing model where a cache hit discounts output.

**Semantic transparency.** Because only ingestion is reused, a hit and a miss present the model
with an identical prompt and identical possible responses. This is exactly why prompt caching
doesn't compromise the statelessness of the API — see
[Is the API Really Stateless?](claude-is-the-api-really-stateless.md). If it cached
*responses*, a hit would change what you got back, and the API would genuinely have memory.

## 7. Every rule, derived

| Rule | Why |
|---|---|
| One byte change invalidates everything after it | Causal attention: those K/V are computed over different input |
| ...and nothing before it | Causal attention: earlier tokens can't see later ones |
| It's a prefix match, in fixed `tools → system → messages` order | Position in the token sequence *is* the address; it must be deterministic |
| Discount applies to input tokens only | Only prefill is reused; decode always runs |
| Cache reads cost ~10%, not 0% | Tensors still must be loaded and attended over — free would mean doing nothing |
| Model-scoped; switching models is always a miss | K/V tensors are specific to that model's weights and architecture |
| There's a TTL at all | KV tensors are large; that memory is expensive and can't be held indefinitely |
| 1-hour TTL costs 2× to write vs 1.25× for 5 minutes | You're renting that memory for twelve times as long |
| A minimum cacheable prefix exists | Below some size, storing and fetching costs more than recomputing |
| Parallel identical requests all miss | Nothing exists at that key until a prefill has actually completed |
| You get no cache handle or ID | The content *is* the address — there's nothing else to name |
| Entries are organisation-scoped | Org is part of the key, which is what prevents cross-tenant reuse |
| Adding one tool invalidates the entire cache | Tools render at position 0; every K/V after it is now wrong |

## 8. What isn't public

Anthropic doesn't publish serving internals. The honest framing: the observable behaviour is
precisely what cross-request KV cache reuse produces, and that's the standard industry term for
the technique.

What's *actually* stored — quantised or not, held in GPU memory or tiered to host memory or
disk, how eviction is prioritised under pressure — isn't documented, and none of it changes how
you use the feature. Everything in §7 is derivable from the two public facts (it's a prefix
match; it discounts input) plus how transformers work.

Treat §1–§6 as a model that predicts the documented behaviour correctly, not as a description
of Anthropic's serving stack.

---

## The short version

1. **Prefill** reads the input; **decode** writes the output. Caching skips prefill only.
2. What's stored is the **KV tensors** — the model's digested reading of your prompt, not its
   answer.
3. Lookup is **content-addressed**: hash of `org + model + prefix bytes`. The conversation you
   resend is the key, which is why a stateless server can still recognise it.
4. **Attention is causal**, so a prefix's tensors are valid under any continuation — and a
   mid-prefix edit invalidates the tail and only the tail. Every other rule follows from that.
