# free-search for Warp

[![npm](https://img.shields.io/npm/v/free-mcp-search?label=mcp%20server)](https://www.npmjs.com/package/free-mcp-search)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)


**Zero-config web search for Warp.** 25 keyless engines with failure-aware fallback, cross-engine consensus verification, page fetching, and live engine health probes. No API key. No account. Works with any model. *(Unofficial community integration, not affiliated with Warp.)*

## Install

Warp supports MCP servers — add via Warp Settings → MCP, or your Warp MCP config file:

```json
{
  "mcp": {
    "free-search": { "command": "npx", "args": ["-y", "free-mcp-search"] }
  }
}
```

Requires Node.js — the server runs via `npx -y free-mcp-search`. Marketplace submission for one-click install is pending.

## What you get

| Tool | What it does |
|---|---|
| `free_search` | Web search across 25 keyless engines with failure-aware fallback. `engine: "all"` for **consensus-ranked fan-out** — URLs confirmed by multiple independent engines rank higher. |
| `free_fetch` | Fetch any URL → clean markdown. |
| `free_search_test` | Live probe: per-engine latency, results, failure classes. |

## Why, when Warp has built-in web search?

- **Consensus** — Warp's search only works with Claude/GPT models — free-search works with whatever model you route, and it's one pipeline either way; it can't answer "how many independent engines agree?"
- **Model-neutral** — works whatever model you route, including local and non-US models.
- **Failure transparency** — see which engines are healthy right now instead of silent degradation.

## Honest limitations

Consensus favors established pages; freshness is inherited from public indexes; keyless engines get soft-banned routinely — the fallback chain routes around it.

Part of the [free-search family](https://github.com/terry2010/free-search). MIT licensed.
