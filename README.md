<p align="center">
  <img src="assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Visual IP Watch MCP</h1>

<p align="center">
  Visual trademark and industrial design-patent similarity search over weekly UKIPO and WIPO Hague publications. Available over REST and Streamable HTTP MCP.
</p>

<p align="center">
  <a href="https://mellow-data-portal.pages.dev">Mellow Data Portal</a> &middot;
  <a href="https://mellow-ip-watch.mellow-data.workers.dev/openapi.json">OpenAPI 3.1</a> &middot;
  <a href="https://mellow-ip-watch.mellow-data.workers.dev/.well-known/mcp/server-card.json">MCP Server Card</a> &middot;
  <a href="https://mellow-ip-watch.mellow-data.workers.dev/llms.txt">llms.txt</a>
</p>

---

## What Is Indexed

Most trademark search tools only match text strings. This service indexes figurative logos and industrial design drawings alongside verbal marks so you can catch visual knockoffs before opposition windows close.

- **213,651 live registrations** (`205,936` UKIPO trademarks including Madrid Protocol designations, plus `7,715` WIPO Hague international industrial designs).
- **118,683 searchable logo and design images** indexed for visual similarity search alongside text, Soundex/Metaphone phonetic match, and Nice/Locarno class filters.
- **Phonetic & class filters** covering Soundex/Metaphone matching, Nice classes, Locarno classes, and publication dates.
- **Weekly collision monitoring** for watched brand logos and product SKUs with Qwen2.5-VL risk summaries on paid API keys.

---

## MCP Tools

All six tools run over Streamable HTTP (`POST` JSON-RPC 2.0) at `https://mellow-ip-watch.mellow-data.workers.dev/mcp`.

| Tool | Auth | What It Does |
| --- | --- | --- |
| `search_ip_marks` | Free preview (5 rows) | Search UKIPO trademarks and WIPO Hague designs by text, phonetic match, Nice class, or Locarno class. |
| `find_similar_marks` | Free preview (5 rows) | Run DINOv2 (`768d`) and OpenCLIP (`512d`) visual similarity lookup for an indexed registration. |
| `visual_clearance_search` | Free preview (5 rows) | Run an ad-hoc visual clearance check using an image URL, verbal text, or precomputed vectors. |
| `list_watch_portfolio` | Paid API key | List watched brand logos and product SKUs configured for weekly collision checks. |
| `create_watch_item` | Paid API key | Add a brand logo or product SKU design to your weekly visual watch list. |
| `list_collision_alerts` | Paid API key | Read Qwen2.5-VL verified visual collision alerts and risk summaries for watched items. |

---

## Remote MCP Setup

No API key is required for 5-row preview searches. Pass a paid key in `X-API-Key` for full result limits and watch portfolio tools.

### Claude Desktop & Cursor

Add this entry to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mellow-ip-watch": {
      "type": "http",
      "url": "https://mellow-ip-watch.mellow-data.workers.dev/mcp"
    }
  }
}
```

### VS Code

Add this entry to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mellow-ip-watch": {
      "type": "http",
      "url": "https://mellow-ip-watch.mellow-data.workers.dev/mcp"
    }
  }
}
```

### Passing an Optional API Key

Include `X-API-Key` in `headers` for higher limits and watch portfolio access:

```json
{
  "mcpServers": {
    "mellow-ip-watch": {
      "type": "http",
      "url": "https://mellow-ip-watch.mellow-data.workers.dev/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## REST Quickstart

Check live index health and per-office counts:

```bash
curl -s "https://mellow-ip-watch.mellow-data.workers.dev/v1/health"
```

Search recent figurative UKIPO trademarks (pass your API key in `X-API-Key`):

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://mellow-ip-watch.mellow-data.workers.dev/v1/marks?office=UKIPO&has_image=1&limit=3"
```

Find visually similar trademarks and designs for any indexed registration:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://mellow-ip-watch.mellow-data.workers.dev/v1/similar/UKIPO/UK00004474902?top_k=3"
```

Search WIPO Hague industrial designs:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://mellow-ip-watch.mellow-data.workers.dev/v1/marks?office=WIPO_HAGUE&limit=3"
```

---

## Related Mellow Data Servers

- **Mellow Data MCP (6 Public Datasets, 95,722 Rows):** [mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)
- **Live Portal:** [mellow-data-portal.pages.dev](https://mellow-data-portal.pages.dev)
- **Support:** `y4gamer2@gmail.com`

## License

MIT. See [LICENSE](LICENSE).
