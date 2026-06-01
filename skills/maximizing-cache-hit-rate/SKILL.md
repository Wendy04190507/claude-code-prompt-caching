---
name: maximizing-cache-hit-rate
description: Use when building Anthropic API apps that use prompt caching, when cache hit rate is below 70%, when structuring prompts for cost optimization, when debugging why cache_read_input_tokens is 0 on repeated calls, or when cache_control is present but cache never hits. Triggers on: anthropic SDK + cache_control, "why isn't my cache working", cache hit rate questions, prompt structure for caching.
---

# Maximizing Cache Hit Rate

## Overview

Anthropic prompt caching stores a **contiguous prefix** of the prompt — from byte 0 up to and including the block marked `cache_control`. Cache hits reduce input cost by 90% and latency by ~85%. The single most important concept: **cache is prefix-based, not block-based.**

```
Byte 0                                               End of prompt
├────────────── CACHED PREFIX ──────────────┤──────── NOT CACHED ──────┤
│  system prompt │ tool defs │ static docs   │  user messages │ query  │
│                │           │ cache_control │                          │
```

Every `cache_control` marker extends the cached prefix further. Two markers don't create two independent caches — they create two prefix lengths (short and long), both starting at byte 0.

## When to Use

- Adding `cache_control: {type: "ephemeral"}` to any Anthropic SDK request
- Cache hit rate is below 70% for repeated calls with shared content
- Structuring a new prompt that will be reused across multiple API calls
- Debugging why cache reads aren't occurring when expected

**When NOT to use:**
- One-off/single requests — caching adds complexity with zero benefit
- Prompts under ~1024 tokens total — too small to meet minimum cacheable threshold
- Completely dynamic prompts where nothing repeats

## The Waterfall Layout

Place content in order: **static → semi-static → dynamic**. Cache breakpoints go AFTER static/semi-static blocks, NEVER on dynamic content.

```
CORRECT (waterfall):
┌─────────────────────────────────────────────────────┐
│ [system prompt]              ← cached (never changes)│
│ [cache_control]                                      │
│ [tool definitions]           ← cached (never changes)│
│ [cache_control]                                      │
│ [retrieved context]          ← varies by query       │
│ [user question]              ← always fresh          │
└─────────────────────────────────────────────────────┘

WRONG:
┌─────────────────────────────────────────────────────┐
│ [user question]               ← varies every call    │
│ [cache_control]  ← USELESS: prefix differs each time │
│ [system prompt]                                      │
└─────────────────────────────────────────────────────┘
```

## Core Patterns

### 1. System Prompt + Tools (95%+ hit rate)
```python
system = [
    {"type": "text", "text": SYSTEM_PROMPT, "cache_control": {"type": "ephemeral"}}
]
tools = [tool_a, tool_b, tool_c]  # last tool carries cache_control
tools[-1]["cache_control"] = {"type": "ephemeral"}

# First call: system + tools written to cache (full price)
# Every subsequent call with identical system + tools: cache HIT (10% price)
client.messages.create(model=..., system=system, tools=tools, messages=[...])
```

### 2. RAG with Document Cache (70-90% hit rate)
Two strategies depending on document size:

**Small docs (fit in context):** Put all documents in system prompt → always cached.
```python
system = [{"type": "text", "text": SYSTEM_PROMPT + "\n\n" + ALL_DOCUMENTS,
           "cache_control": {"type": "ephemeral"}}]
# Only the question varies → maximum cache hit rate
```

**Large docs (can't fit all):** Cache system prompt only. Retrieved chunks vary too much to benefit from caching — don't waste a cache_control on them.
```python
system = [{"type": "text", "text": SYSTEM_PROMPT,
           "cache_control": {"type": "ephemeral"}}]
messages = [{"role": "user", "content": [
    {"type": "text", "text": retrieved_chunks},  # NO cache_control — changes per query
    {"type": "text", "text": question},           # NO cache_control
]}]
```

### 3. Few-Shot Examples (shared across calls)
```python
messages = [
    {"role": "user", "content": [
        {"type": "text", "text": EXAMPLE_1, "cache_control": {"type": "ephemeral"}},
        {"type": "text", "text": EXAMPLE_2, "cache_control": {"type": "ephemeral"}},
        {"type": "text", "text": actual_query},  # No cache_control — fresh
    ]},
]
```

### 4. Multi-Turn Conversation
```python
# System + tools cached; messages grow below — prefix still matches
system = [{"type": "text", "text": SYSTEM, "cache_control": {"type": "ephemeral"}}]
tools[-1]["cache_control"] = {"type": "ephemeral"}

messages = []  # grows with each turn
for user_msg in conversation:
    messages.append({"role": "user", "content": user_msg})
    resp = client.messages.create(model=..., system=system, tools=tools, messages=messages)
    messages.append({"role": "assistant", "content": resp.content})  # preserve FULL content
```

## Critical Constraints

| Constraint | Value | Impact |
|-----------|-------|--------|
| Minimum cacheable tokens | 1,024 per side of breakpoint | Content below threshold silently NOT cached |
| Cache TTL (ephemeral) | 5 minutes inactivity | Pre-warm before traffic; batch requests |
| Max cached blocks | 4 per request | Use breakpoints sparingly |
| Cache scope | Per API key + model | Different keys/models = separate caches |

## Measuring Hit Rate

```python
usage = response.usage
cache_read = usage.cache_read_input_tokens or 0
cache_write = usage.cache_creation_input_tokens or 0
total_input = usage.input_tokens

hit_rate = cache_read / total_input if total_input > 0 else 0
# Target: >80% for system+tools pattern, >50% for RAG pattern
```

- `cache_read_input_tokens` — tokens served from cache this call (10% cost)
- `cache_creation_input_tokens` — tokens written to cache this call (full cost)
- **Cache MISS** = `input_tokens` present but `cache_read_input_tokens` = 0 for content you expected cached

## Common Mistakes

| Mistake | Why Wrong | Fix |
|---------|-----------|-----|
| `cache_control` on dynamic content | Prefix changes → never hits | Move cache_control BEFORE dynamic content |
| Thinking each breakpoint is independent | Cache is ONE prefix from byte 0 | Multiple breakpoints = multiple prefix lengths, same start |
| Caching retrieved chunks in RAG | Chunks change per query → cache always misses | Cache system prompt only; accept that chunks are fresh |
| Forgetting 1024-token minimum | Undersized blocks silently not cached | Verify block sizes; merge small blocks before caching |
| Ignoring 5-min TTL | Cache expires between sparse requests | Batch requests within 5-min window; pre-warm before peak |
| Truncating assistant content in history | Breaks prefix consistency across turns | Store FULL assistant content including tool_use blocks |

## Cache Warming

Send a dummy request before real traffic to populate the cache:

```python
# Warm the cache before production traffic
warm_msg = [{"role": "user", "content": "ping"}]
client.messages.create(model=..., system=system, tools=tools, messages=warm_msg)
# Now system + tools are cached for subsequent real requests (within 5 min)
```

## Troubleshooting: Cache Not Hitting

```dot
digraph cache_debug {
    "cache_read == 0 on second+ call?" [shape=diamond];
    "Is system prompt >= 1024 tokens?" [shape=diamond];
    "Is cache_control placed AFTER static content?" [shape=diamond];
    "Same model + API key as prior call?" [shape=diamond];
    "Within 5 minutes of prior call?" [shape=diamond];
    "cache miss: content too small" [shape=box];
    "cache miss: cache_control on dynamic content" [shape=box];
    "cache miss: different cache scope" [shape=box];
    "cache miss: TTL expired" [shape=box];
    "Check: is prefix byte-identical to prior call?" [shape=box];

    "cache_read == 0 on second+ call?" -> "Is system prompt >= 1024 tokens?" [label="yes"];
    "Is system prompt >= 1024 tokens?" -> "Is cache_control placed AFTER static content?" [label="yes"];
    "Is system prompt >= 1024 tokens?" -> "cache miss: content too small" [label="no"];
    "Is cache_control placed AFTER static content?" -> "Same model + API key as prior call?" [label="yes"];
    "Is cache_control placed AFTER static content?" -> "cache miss: cache_control on dynamic content" [label="no"];
    "Same model + API key as prior call?" -> "Within 5 minutes of prior call?" [label="yes"];
    "Same model + API key as prior call?" -> "cache miss: different cache scope" [label="no"];
    "Within 5 minutes of prior call?" -> "Check: is prefix byte-identical to prior call?" [label="yes"];
    "Within 5 minutes of prior call?" -> "cache miss: TTL expired" [label="no"];
}
```

## Rationalizations That Sabotage Cache Hit Rate

| Excuse | Reality |
|--------|---------|
| "I'll add cache_control on retrieved chunks — sometimes they repeat" | They change per query → prefix differs → cache NEVER hits. Cache system prompt only. |
| "I'll put cache_control on everything, the API will sort it out" | API caches prefix from byte 0 to LAST marker. Extra markers don't create independent caches. Wastes breakpoint slots. |
| "My system prompt is ~500 tokens, but I'll add cache_control anyway" | Below 1024 tokens the API SILENTLY ignores cache_control. No error, no cache. Verify token counts. |
| "The cache will work across different models" | Cache is scoped per API key + model. Different model = different cache. |
| "I cached it once, it'll work forever" | Ephemeral cache TTL is 5 minutes. Stale cache = cache miss with no warning. |
| "I'll just trim assistant messages to save tokens" | Partial message history breaks prefix consistency. Next turn: prefix differs → cache miss. Store FULL content. |
| "The code works on first call, so caching is set up right" | First call NEVER reads from cache (nothing cached yet). Only second+ call reveals cache behavior. |
| "I don't need to measure hit rate — I can tell it's working" | Silent failures (undersized blocks, TTL expiry) give no error. You MUST read `cache_read_input_tokens` to confirm. |

## Red Flags — Cache Is Probably Misconfigured

- `cache_read_input_tokens` is 0 on second+ call with identical system prompt
- Hit rate stays at 0% after first request
- You placed `cache_control` on the last block in messages (user question)
- System prompt is under 1024 tokens but you expect caching
- Different model or API key used between cache write and attempted read
- More than 5 minutes elapsed between calls with ephemeral cache
- You modified the system prompt between calls (even one character breaks the cache)
