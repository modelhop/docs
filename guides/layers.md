---
title: Layers
slug: /guides/layers
description: Add middleware layers to the request chain — compression, caching, logging, and more.
order: 4
---

# Layers

Layers are intermediate proxies that requests pass through between ModelHop and the LLM API. They let you add capabilities like context compression, request logging, or caching without modifying ModelHop itself.

## How layers work

```
Claude Code → ModelHop (:4080) → Layer 1 → Layer 2 → api.anthropic.com
                auth rotation     compression   logging     final target
```

ModelHop handles authentication and account rotation, then sends the request to the **first** enabled layer. From there, each layer passes it on, so every layer has to be configured with the address of the next one, and the last layer with the API itself.

ModelHop only contacts `target` directly when no layer is enabled.

## Configuration

Layers are defined in `config.json`:

```json
{
  "port": 4080,
  "target": "https://api.anthropic.com",
  "layers": [
    {
      "name": "headroom",
      "url": "http://127.0.0.1:8787",
      "enabled": true
    },
    {
      "name": "logging-proxy",
      "url": "http://127.0.0.1:9090",
      "enabled": false
    }
  ]
}
```

## Enabling and disabling

Toggle a layer by setting `"enabled": true` or `false`. If you use several layers, update the forwarding address of the layer before it too. Reload without restart:

```bash
kill -HUP $(lsof -ti tcp:4080 -sTCP:LISTEN)
```

## Starting layers

ModelHop does not start layers. Start each enabled layer yourself before sending requests. While the first layer is unreachable, ModelHop answers with a 502.

## Layer requirements

Each layer must:

1. **Accept HTTP requests** on the configured host/port
2. **Forward requests upstream** to the next hop (or the final API)
3. **Pass through response headers and body** (including SSE streaming)

A reverse proxy with a fixed upstream satisfies these requirements. A forward proxy (the kind you set in `HTTPS_PROXY`) does not.

## Layer order

List layers in the order requests pass through them. ModelHop uses the first enabled one, and the status endpoint shows the list as the chain:

```json
{
  "layers": [
    { "name": "cache", "url": "http://127.0.0.1:9000", "enabled": true },
    { "name": "headroom", "url": "http://127.0.0.1:8787", "enabled": true }
  ]
}
```

Chain: `ModelHop → cache → headroom → api.anthropic.com`. Here, `cache` must be configured to forward to `http://127.0.0.1:8787`.

## Checking the chain

```bash
$ claude-proxy-status | jq '.chain'
[
  "headroom (127.0.0.1:8787)",
  "target (api.anthropic.com:443)"
]
```

## Available layers

| Layer | Purpose | Docs |
|-------|---------|------|
| [Headroom](/guides/headroom) | Context compression | [Setup guide](/guides/headroom) |

Want to build a custom layer? Any reverse proxy that forwards requests will work. See the [layer requirements](#layer-requirements) above.
