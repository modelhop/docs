---
title: Headroom Integration
slug: /guides/headroom
description: Reduce token usage with Headroom context compression.
order: 5
---

# Headroom Integration

[Headroom](https://github.com/headroomlabs-ai/headroom) is a context compression layer. It compresses tool outputs, large code blocks, and conversation context before they reach the LLM. How much it saves depends on your sessions, so [check your own numbers](#monitoring-savings).

## How it fits

```
Claude Code → ModelHop (:4080) → Headroom (:8787) → api.anthropic.com
               auth rotation      compression        LLM API
```

ModelHop handles account rotation. Headroom compresses the request context. The LLM sees optimized input and responds normally.

## Install Headroom

```bash
pipx install "headroom-ai[proxy]"
```

This installs the `headroom` CLI with proxy support. Requires Python 3.11+.

> **Note**: The package name on PyPI is `headroom-ai`, not `headroom`. The CLI command is `headroom`.

## Configure ModelHop

Add Headroom as a layer in `config.json`:

```json
{
  "port": 4080,
  "target": "https://api.anthropic.com",
  "layers": [
    {
      "name": "headroom",
      "url": "http://127.0.0.1:8787",
      "enabled": true
    }
  ]
}
```

## Start Headroom

ModelHop does not start layers for you. Start Headroom first, then start or reload ModelHop:

```bash
headroom proxy --port 8787 > /tmp/headroom.log 2>&1 &

# Check that it is ready
curl http://127.0.0.1:8787/health
```

While Headroom is enabled but not running, ModelHop answers with a 502.

### Headroom options

```bash
# With a daily budget cap
headroom proxy --port 8787 --budget 50.0

# Audit mode (observe without compressing)
headroom proxy --port 8787 --no-optimize

# With structured logging
headroom proxy --port 8787 --log-file /tmp/headroom.jsonl

# With persistent memory
headroom proxy --port 8787 --memory

# With traffic learning (extracts error patterns)
headroom proxy --port 8787 --learn
```

## Verify the chain

```bash
$ claude-proxy-status | jq '.chain'
[
  "headroom (127.0.0.1:8787)",
  "target (api.anthropic.com:443)"
]
```

## Headroom MCP tools (optional)

Headroom also provides MCP tools for on-demand compression within Claude Code. This is separate from the proxy layer and lets Claude request compression explicitly:

```bash
# Register Headroom's MCP tools with Claude Code
headroom mcp install
```

This adds three tools:

| Tool | Purpose |
|------|---------|
| `headroom_compress` | On-demand compression with hash-based retrieval |
| `headroom_retrieve` | Fetch original uncompressed content by hash |
| `headroom_stats` | Session statistics (compressions, savings, costs) |

## Monitoring savings

Headroom tracks token savings, cost reduction, and cache hit rates.

For a detailed breakdown by model, compression layer, and request history:

```bash
curl -s http://127.0.0.1:8787/stats | python3 -m json.tool
```

Key fields in the response:

| Path | Description |
|------|-------------|
| `tokens.saved` | Total tokens removed by compression |
| `tokens.savings_percent` | Overall reduction percentage |
| `cost.savings_usd` | Direct savings from compression |
| `cost.cache_savings_usd` | Savings from improved prefix cache hit rates |
| `cost.per_model` | Breakdown per model (opus, sonnet, haiku) |
| `prefix_cache.totals.hit_rate` | Cache hit rate (Headroom's CacheAligner improves this) |
| `savings.by_layer` | Breakdown: CLI filtering, compression, prefix cache |

### Other endpoints

```bash
# Health check
curl http://127.0.0.1:8787/health

# View Headroom logs
tail -f /tmp/headroom.log
```

## Disabling Headroom

Set `"enabled": false` in config.json:

```json
{
  "layers": [
    {
      "name": "headroom",
      "url": "http://127.0.0.1:8787",
      "enabled": false
    }
  ]
}
```

Reload the proxy:

```bash
kill -HUP $(lsof -ti tcp:4080 -sTCP:LISTEN)
```

ModelHop will skip Headroom and send requests directly to the API.
