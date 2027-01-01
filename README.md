# Web Book Reader - Agent Skill, Public MCP Server & NLWeb Endpoint

Public agent skill and discovery hub for **Web Book Reader** (`https://tienhiep.lyvuha.com`), connecting AI coding, browser, and research assistants to a read-only catalog of **2,675,058 multilingual books** across 452 languages, bilingual Original / Han-Viet / Vietphrase titles, 219,270 legal Public Domain classics, and 28-language offline AI audiobook specifications.

## Install Skill (`skills.sh`)

```bash
npx skills add congkx123789/web-book-reader-skill
```

## Live Agentic Discovery Endpoints (No Auth Required)

- **Remote MCP Server (Streamable HTTP, JSON-RPC 2.0):** `https://tienhiep.lyvuha.com/mcp`
- **Official MCP Registry:** `com.lyvuha.tienhiep/web-book-reader` (`v1.0.0`, verified & active)
- **Microsoft NLWeb Ask API (Schema.org JSON-LD):** `https://tienhiep.lyvuha.com/ask` (`POST /ask` or `GET /ask?query=...`)
- **W3C / Chrome WebMCP:** Auto-registers 4 read-only tools via `document.modelContext.registerTool` on `https://tienhiep.lyvuha.com/`
- **Google A2A Agent Card & agents.json:** `https://tienhiep.lyvuha.com/.well-known/agent-card.json` | `https://tienhiep.lyvuha.com/.well-known/agents.json`
- **OpenAPI 3.1 Spec & LLMs.txt:** `https://tienhiep.lyvuha.com/.well-known/openapi.json` | `https://tienhiep.lyvuha.com/llms.txt` (`Content-Signal: search=yes, ai-input=yes, ai-train=yes`)
- **Official Docs:** https://tienhiep.lyvuha.com/guides/mcp-and-ai-agents.html

```bash
claude mcp add --transport http web-book-reader https://tienhiep.lyvuha.com/mcp
```

## Included Tools (All Read-Only)

- `search_books` - Search 2.67M multilingual works by original, Han-Viet, Vietnamese, or English title or author.
- `get_book_details` - Get structured bibliographic metadata, listening time estimate, and `access_mode`.
- `list_catalog_hubs` - List all 14 canonical genres, 24 priority language hubs (including RTL Arabic, Hebrew, Persian), and top verified authors.
- `get_app_downloads_and_voices` - Get official cross-platform downloads (iOS, Android, Windows, Linux, Web), 128 offline AI voices across 28 languages, and 10 BYOK translation APIs.

## Key Resources & Live Tools

- [Web Book Reader Downloads](https://tienhiep.lyvuha.com/downloads) - Official installers and app builds for iOS, Android, Windows, Linux, and Web.
- [Offline AI TTS & Audiobook Engine](https://tienhiep.lyvuha.com/tts) - 128 offline neural voices across 28 languages for local EPUB and TXT narration.
- [Multilingual Book Catalog](https://tienhiep.lyvuha.com/catalog) - Browse 2.67M multilingual works, 14 canonical genres, and 219,270 legal Public Domain classics.
- [MCP Server & AI Agents Guide](https://tienhiep.lyvuha.com/guides/mcp-and-ai-agents.html) - Endpoint documentation for Streamable HTTP MCP, Microsoft NLWeb, WebMCP, and A2A.
- [Audiobook Time Calculator](https://tienhiep.lyvuha.com/guides/audiobook-time-calculator.html) - Estimate book narration length by word count, character count, and playback speed.
- [Offline Neural TTS & Cross-Platform Ebook Engine Architecture (2027)](https://tienhiep.lyvuha.com/guides/architecture-and-offline-tts-benchmarks.html) - Technical architecture reference covering Matcha/Vocos ONNX ~31-33 MB voice packs, C++20 zero-WASM mobile runtime, 10 BYOK translation APIs, and 2.67M catalog governance.
- [Offline Alternatives to Speechify & ElevenReader](https://tienhiep.lyvuha.com/guides/speechify-elevenreader-offline-alternatives.html) - Side-by-side offline vs. cloud audiobook comparison (zero monthly word limits, zero native ads).
- [EPUB Audiobook Apps Comparison](https://tienhiep.lyvuha.com/guides/epub-audiobook-apps-comparison.html) - Technical comparison of offline EPUB and TTS reader apps across platforms.

## Copyright Policy

Verified Public Domain and CC BY-SA 4.0 classics (~219,270 works) support legal free reading and `.txt` download (`access_mode: download_and_read`). Copyrighted works (~2,455,788 entries) are indexed strictly as factual bibliographic lookup records (`access_mode: catalog_lookup_only`) with zero copyrighted chapter text hosted.

## License

MIT
