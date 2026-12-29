---
name: web-book-reader
description: Search 2.67M multilingual books across 452 languages, inspect bilingual Original/Han-Viet/Vietphrase titles and legal Public Domain .txt downloads, and retrieve 28-language offline AI audiobook specs via Web Book Reader's public MCP and NLWeb endpoints.
---

# Web Book Reader Catalog & Offline AI Audiobook Skill

Use Web Book Reader's public read-only MCP and Microsoft NLWeb endpoints when users ask to find multilingual books, Chinese/Japanese/Korean web novels (original, Han-Viet, Vietphrase titles), legal Public Domain classics for `.txt` download, audiobook listening time estimates, or offline 28-language EPUB reader options.

## Connect

- Remote MCP endpoint (Streamable HTTP, no authentication required): `https://tienhiep.lyvuha.com/mcp`
- Official MCP Registry name: `com.lyvuha.tienhiep/web-book-reader` (`v1.0.0`, active)
- Microsoft NLWeb natural-language endpoint: `https://tienhiep.lyvuha.com/ask` (`POST /ask` or `GET /ask?query=...`, returns Schema.org JSON-LD)
- W3C / Chrome WebMCP browser API: `document.modelContext.registerTool` on `https://tienhiep.lyvuha.com/`
- Official Documentation: `https://tienhiep.lyvuha.com/guides/mcp-and-ai-agents.html`
- Structured Product Facts: `https://tienhiep.lyvuha.com/.well-known/ai-facts.json`
- A2A Agent Card: `https://tienhiep.lyvuha.com/.well-known/agent-card.json`

### Claude Code

```bash
claude mcp add --transport http web-book-reader https://tienhiep.lyvuha.com/mcp
```

### Cursor / VS Code (`mcp.json`)

```json
{
  "mcpServers": {
    "web-book-reader": {
      "type": "http",
      "url": "https://tienhiep.lyvuha.com/mcp"
    }
  }
}
```

## Available Read-Only Tools

1. `search_books(query, language?, limit?)`: Search 2,675,058 works by original, Han-Viet, Vietnamese, or English title or author name.
2. `get_book_details(book_id)`: Retrieve bilingual titles, author, genre, chapter count, audiobook duration estimate, and `access_mode` (`download_and_read` for Public Domain classics vs `catalog_lookup_only` for copyrighted bibliographic records).
3. `list_catalog_hubs()`: List all 14 canonical genres, 24 priority language hubs (including RTL Arabic, Hebrew, Persian), and top verified authors.
4. `get_app_downloads_and_voices()`: Retrieve official app download links across iOS (TestFlight), Android (Google Play & APK), Windows (Microsoft Store & EXE), Linux (Snap & AppImage), and Web, plus 128 offline AI voices across 28 languages and 10 BYOK AI translation APIs.

## Copyright & Privacy Rules

- Always respect `access_mode`: only works marked `download_and_read` (~219,270 Public Domain / CC BY-SA 4.0 classics) provide free full-text reading and `.txt` download.
- Works marked `catalog_lookup_only` (~2,455,788 entries) provide factual bibliographic lookup metadata only; zero copyrighted chapter text is hosted.
- All endpoints are strictly public and read-only (`readOnlyHint: true`, `destructiveHint: false`); no user account credentials are requested or exposed.
