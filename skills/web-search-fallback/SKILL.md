---
name: web-search-fallback
description: Search the web without the built-in websearch tool. Use when websearch is disabled, returns HTTP 402 (no credits), HTTP 429 (rate limit), or otherwise fails and current web information is needed. Uses webfetch against Bing's HTML results — no API key required.
---

# Web Search Fallback

The native `websearch` tool requires a connected search provider with credits. On this machine it returned `HTTP 402 Payment Required` and no search API keys are configured, so it is disabled in `opencode.jsonc` (`"websearch": false`). Use this fallback instead.

## Steps

1. Call `webfetch` with `format: "text"` on:
   `https://www.bing.com/search?q=<URL-encoded query>`
   - Replace spaces with `+`; percent-encode special characters.
   - Arabic queries work as-is.
2. Read the returned text: each result gives a title, URL, and snippet. Ignore the "Uploading image..." placeholder noise.
3. Open the most relevant result URLs with `webfetch` when details are needed.
4. Cite the URLs you actually used in the final answer.

## Notes

- Bing works reliably for many queries but sometimes returns "There are no results" even for valid ones. Rephrase the query, shorten it, or try alternative wording before giving up.
- The following engines are blocked from this environment — do not waste time on them:
  - DuckDuckGo (`lite.` / `html.`) → CAPTCHA
  - Google → generic "problems accessing" page, no results
  - Brave Search → HTTP 429
  - Mojeek → JavaScript CAPTCHA
  - SearXNG public instances (`searx.be`, `search.inetol.net`) → browser verification
- If Bing has no results, fetch a known site directly (e.g. the official docs) when the URL is predictable.
- To restore the native tool later: run `/connect`, pick a provider (Tavily / Exa / Firecrawl / Parallel / TinyFish) with a valid key or account, then remove `"websearch": false` from `opencode.jsonc` and restart OpenCode.
- If Claude Code is installed and logged in, `"websearch": { "provider": "claude-agent" }` works without a separate search key.
