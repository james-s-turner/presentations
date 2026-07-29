# Building with Claude — A Conceptual Overview

*The page that should come before the reference docs. Read this once and the rest of the
documentation becomes navigable.*

This is not a tutorial and not an API reference. It answers a different question: **what are
the pieces, how do they stack, and which one am I actually looking at?**

**Companion documents:**
- [Prompt Caching — A Conceptual Overview](claude-prompt-caching.md)
- [How Prompt Caching Actually Works](claude-prompt-caching-how-it-works.md)
- [Is the API Really Stateless?](claude-is-the-api-really-stateless.md)

---

## 1. There is one endpoint

Everything Anthropic ships for developers bottoms out in a single HTTP call:

```
POST https://api.anthropic.com/v1/messages
```

Tool use, images, PDFs, structured JSON output, extended thinking, prompt caching, web
search — none of these are separate APIs. They are all *parameters on this one request*.

A handful of supporting endpoints feed into it rather than replacing it: Batches
(`/v1/messages/batches`) for async bulk work, Files (`/v1/files`) for uploading documents you
reference by ID, Token Counting (`/v1/messages/count_tokens`), and Models (`/v1/models`) for
discovering context windows and capabilities.

If you understand `/v1/messages`, you understand the foundation of every product above it.

## 2. It is stateless — and that fact generates everything else

The Messages API has no memory. No session, no conversation ID, no server-side history.

You send the **entire conversation** on every request:

```json
{
  "model": "claude-opus-5",
  "max_tokens": 1024,
  "messages": [
    {"role": "user",      "content": "Hello, Claude"},
    {"role": "assistant", "content": "Hello!"},
    {"role": "user",      "content": "Can you describe LLMs to me?"}
  ]
}
```

...and you get back one response:

```json
{
  "role": "assistant",
  "content": [{"type": "text", "text": "Sure, I'd be happy to..."}],
  "stop_reason": "end_turn",
  "usage": {"input_tokens": 30, "output_tokens": 309}
}
```

Note the shape: `content` is an **array of blocks**, not a string. A response may contain text
blocks, thinking blocks, and tool-use blocks interleaved. `stop_reason` tells you *why* the
model stopped, which is how you know what to do next.

Statelessness is the single most load-bearing fact in the whole system. Because the API
remembers nothing:

- Multi-turn conversation is *your* problem — you maintain the array.
- Long conversations get expensive, hence **[prompt caching](claude-prompt-caching.md)** —
  the server retains the processed form of a repeated prefix so you don't pay to re-process
  it every turn.
- Very long conversations exceed the context window, hence **compaction** and **context
  editing**.
- Anything that feels like a persistent "agent" is a program looping over this endpoint.

Every layer above exists to build that array for you and do something with what comes back.

> Caching stores your prompt prefix server-side, which looks like it contradicts all of this.
> It doesn't — but the reason is worth understanding:
> [Is the API Really Stateless?](claude-is-the-api-really-stateless.md)

## 3. The model never executes anything

This is the second fact people miss, and it's what makes "agents" demystifying rather than
magical.

You describe tools in the request. Claude decides *whether* to use one and *with what
arguments* — and then stops. It returns a `tool_use` block and `stop_reason: "tool_use"`. It
has not run anything. It cannot.

**Your code** runs the tool. Then you append the outcome as a `tool_result` block and call the
API again with the now-longer history. Claude sees the result and either answers or asks for
another tool.

```
  ┌────────────────────────────────────────────┐
  │                                            │
  ▼                                            │
POST /v1/messages ──► stop_reason: "tool_use"  │
                          │                    │
                          ▼                    │
                   you execute the tool        │
                          │                    │
                          ▼                    │
                append tool_result ────────────┘
                          │
                          │  (when stop_reason == "end_turn")
                          ▼
                        done
```

**That loop is the entire concept of an agent.** There is no other mechanism. Everything
marketed as an "agent framework" is a program that runs this loop with varying amounts of
scaffolding around it.

One exception worth knowing: **server-side tools** (web search, web fetch, code execution) run
on Anthropic's infrastructure. You declare them and the results come back in the same
response — no client-side execution, no loop iteration on your side.

## 4. The layers

```
        ┌─────────────────────────────────────────────────┐
        │  Claude Code  ·  claude.ai  ·  desktop app      │  finished products
        ├─────────────────────────────────────────────────┤
        │  Claude Agent SDK        │  Managed Agents      │  agent harnesses
        │  (Claude Code as a lib)  │  (Anthropic-hosted)  │
        ├──────────────────────────┴──────────────────────┤
        │  Tool Runner  ·  your own hand-written loop     │  loop mechanics
        ├─────────────────────────────────────────────────┤
        │  Anthropic SDKs (python, typescript, go, …)     │  HTTP convenience
        ├─────────────────────────────────────────────────┤
        │  Messages API   POST /v1/messages   (stateless) │
        ├─────────────────────────────────────────────────┤
        │  the model (claude-opus-5, claude-sonnet-5, …)  │
        └─────────────────────────────────────────────────┘
```

You can stop at any layer. Most applications should stop lower than they think.

### The official SDKs

`anthropic` (Python), `@anthropic-ai/sdk` (TypeScript), and equivalents for Go, Java, Ruby,
C#, and PHP. These are **thin**: auth, retries, streaming, typed request/response objects.
`client.messages.create(...)` is the same call as the raw curl.

All of them are generated from one OpenAPI spec, which is why field names map 1:1 across
languages with only case-convention differences (`max_tokens` → `maxTokens` → `MaxTokens`).

**Stop here if:** you're doing classification, summarization, extraction, Q&A, or any
single-call task. This covers most real use cases.

### Tool Runner

`client.beta.messages.tool_runner(...)` — a helper *inside the regular SDK*. You write the tool
functions; it runs the request → execute → loop cycle for you.

It has **no built-in tools**, no filesystem access, no sandbox. Only what you define, running
on your own machine. It's a thin convenience over `/v1/messages`, not a separate product.

Per-turn hooks let you intervene before a tool runs, so "I need approval gates / logging /
retries" is *not* a reason to hand-write the loop.

**Stop here if:** you want a custom-tool agent without writing the loop yourself. This is the
right default for most agent work.

### Claude Agent SDK

`claude-agent-sdk` / `@anthropic-ai/claude-agent-sdk` — a **different package**. This is Claude
Code packaged as a library.

It ships the built-in tools (file read/write/edit, bash, glob, grep, web search), the full
agent loop, context management, subagents, permissions, hooks, and sessions. You call
`query(prompt, options)` and it drives everything. It still runs on *your* infrastructure.

**Stop here if:** you want a batteries-included coding or filesystem agent and you're happy
hosting it.

### Managed Agents

The only option where Anthropic supplies **both** the harness and the deployment.

You create a persisted, versioned Agent config (`POST /v1/agents`) holding the model, system
prompt, tools, and MCP servers. Then you start Sessions against it (`POST /v1/sessions`). Each
session provisions a container as the agent's workspace — bash, file operations, and code
execution happen *there*, not on your machine. The session emits an event stream you consume;
you send messages and tool results back into it.

The mandatory shape is **Agent once → Session per run**. Creating a new agent on every
invocation is the classic mistake — it defeats the versioning model that's the whole point of
agents being separate objects.

**Stop here if:** you want long-running or scheduled agents with a hosted sandbox, persisted
configs, and no infrastructure of your own.

### The products

**Claude Code** (CLI, desktop, IDE extensions, web) is built on the Agent SDK harness.
**claude.ai** and the desktop/mobile apps are the consumer surface. These are the top of the
stack — things you *use*, not things you build against.

When you type into Claude Code, it assembles a Messages API request for you: system prompt,
tool definitions, conversation history, file context. It sends it, executes whatever tools
come back, and loops. You never see the raw `messages` array. That's the difference between
using the product and using the API.

## 5. The distinction people get wrong

Two independent questions separate the agent options: **who supplies the harness** (the loop
and context management) and **who supplies the deployment** (the infrastructure it runs on).

| Approach | Harness | Deployment | Tools available |
|---|---|---|---|
| Hand-written loop | you | you | only yours |
| **Tool Runner** | SDK | **you** | only yours |
| **Claude Agent SDK** | SDK | **you** | built-in + yours |
| **Managed Agents** | Anthropic | **Anthropic** | sandboxed + yours |

Tool Runner and the Agent SDK get conflated constantly, because both say "we handle the loop"
and both leave hosting to you. The difference is **scope of harness**: Tool Runner loops over
tools *you* wrote and gives you nothing else; the Agent SDK arrives with a filesystem, a
shell, and a search tool already wired up.

Only Managed Agents adds managed deployment. That's the axis that actually distinguishes it.

## 6. MCP is orthogonal

The Model Context Protocol doesn't occupy a layer in the diagram. It's a **protocol for
exposing tools and data**, and nearly every layer above the raw API can consume it:

- The Messages API has an MCP connector (`mcp_servers` + an `mcp_toolset` entry in `tools`).
- Managed Agents declare `mcp_servers` on the agent, with credentials held in vaults.
- The Agent SDK and Claude Code both load MCP servers from configuration.

Think of it as a plug shape, not a floor in the building. "Should I use MCP or the Agent SDK?"
is a malformed question — they're answers to different things.

## 7. Where it runs

Independent of everything above, the same API is reachable through several deployment
channels:

| Channel | Operated by | Model ID form |
|---|---|---|
| Claude API (first-party) | Anthropic | `claude-opus-5` |
| Claude Platform on AWS | Anthropic | `claude-opus-5` (bare) |
| Amazon Bedrock | AWS | `anthropic.claude-opus-5` (prefixed) |
| Google Vertex AI | Google | `claude-opus-5` |
| Microsoft Foundry | Microsoft | `claude-opus-5` |

The first two have full feature parity. The partner-operated ones support the core Messages
API but lag on newer features — check availability before assuming something works there.

## 8. Which docs to read now

The documentation is organized by feature, which is why it's hard to navigate without the
above. Here's the map:

| You want | Go to |
|---|---|
| Messages API params, caching, thinking, streaming | `/docs/en/build-with-claude/` |
| Tool use, MCP connector, computer use | `/docs/en/agents-and-tools/` |
| Managed Agents (hosted agents) | `/docs/en/managed-agents/` |
| Claude Agent SDK | `code.claude.com/docs/en/agent-sdk` |
| Claude Code (the CLI product) | `/docs/en/claude-code/` |
| Model IDs, context windows, pricing | `/docs/en/about-claude/models/overview` |

The URL path is the fastest signal for where you are. Anything under `build-with-claude/`
assumes you are writing code that calls the API. Nothing there is about the Claude Code
terminal.

## 9. Vocabulary

Terms the reference docs use without defining:

- **Content block** — one element of the `content` array. Types include `text`, `thinking`,
  `tool_use`, `tool_result`, `image`, `document`.
- **Stop reason** — why generation ended. `end_turn` (done), `tool_use` (wants a tool),
  `max_tokens` (hit your cap), `refusal` (safety decline), `pause_turn` (server-side tool
  loop paused, re-send to continue).
- **Agent loop / agentic loop** — the request → tool → result → request cycle in §3.
- **Harness** — the code that runs the loop and manages context. Not a product; a role.
- **System prompt** — the top-level `system` field, applying from the first turn. Distinct
  from a `role: "system"` message placed mid-conversation.
- **Effort** — `output_config.effort`, controls how much the model thinks and spends. Not the
  same as `max_tokens`, which is a hard cap the model isn't aware of.
- **Beta header** — `anthropic-beta: <flag>`, opts into a pre-GA feature. Usually paired with
  the `client.beta.*` code path.
- **MCP server** — an external process or URL exposing tools/data over the Model Context
  Protocol.

---

## The short version

1. One stateless endpoint. You resend the whole conversation every time.
2. The model requests tools; it never runs them. You do, then loop.
3. Everything above that is a harness over the loop, differing in who writes it and who
   hosts it.
4. MCP is a plug shape, not a layer.

*Note: specific model IDs, beta flags, and feature availability change frequently — treat any
version-specific detail here as illustrative and check the live docs.*
