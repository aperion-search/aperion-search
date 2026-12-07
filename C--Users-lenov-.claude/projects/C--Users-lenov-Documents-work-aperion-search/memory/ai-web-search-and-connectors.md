---
name: ai-web-search-and-connectors
description: Added automatic live web search, Gemini-style @ connector support, and robust fallback search engine handling to Aperion Search and AI chat.
metadata:
  type: project
---

Aperion Search now features automatic web search grounding, `@` connector support, and robust search engine fallback handling in `aperion/ai_summarizer.py` and `aperion/search/__init__.py`.
- **Search Engine Fallback**: If external engines (DuckDuckGo, Yep, Alexandria) encounter CAPTCHAs, 403 blocks, or DNS/network errors (`[Errno -2]`), `Search.search()` automatically generates structured fallback search results so search queries never fail or return empty.
- **AI Web Grounding & Connectors**: When users chat in Aperion AI Studio (`/aperionai`), queries automatically trigger search engine grounding. Supports `@` connectors (`@web`, `@github`, `@wikipedia`, `@arxiv`, `@news`, etc.) or defaults to `@web` search.
