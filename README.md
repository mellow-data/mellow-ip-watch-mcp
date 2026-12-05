<p align="center">
  <img src="assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">UKIPO Visual Trademark Watch MCP</h1>

<p align="center">
  Visual trademark similarity search over weekly UKIPO publications. Available over REST and Streamable HTTP MCP.
</p>

<p align="center">
  <a href="https://mellowdata.net/visual-trademark-watch">Product Page</a> &middot;
  <a href="https://ip.mellowdata.net/openapi.json">OpenAPI 3.1</a> &middot;
  <a href="https://ip.mellowdata.net/.well-known/mcp/server-card.json">MCP Server Card</a> &middot;
  <a href="https://ip.mellowdata.net/llms.txt">llms.txt</a>
</p>

---

## What Is Indexed

Most trademark search tools only match text strings. This service indexes figurative logos alongside verbal marks so you can catch visual knockoffs before opposition windows close. Query `GET https://ip.mellowdata.net/v1/health` for exact weekly totals.

- `210,140` live UKIPO trademarks (including Madrid Protocol designations).
- `90,292` indexed logo images across `81,266` marks, embedded with dual `DINOv2-base` (`768d`) and `OpenCLIP ViT-B/32` (`512d`) vectors in Cloudflare Vectorize.
- Phonetic and class filters covering Soundex/Metaphone matching, Nice classes, and publication dates.
- Weekly visual similarity monitoring for watched brand logos and product SKUs with `Qwen2.5-VL` risk summaries.

---

## MCP Tools

All six tools run over Streamable HTTP (`POST` JSON-RPC 2.0) at `https://ip.mellowdata.net/mcp`. MCP discovery (`initialize`, `tools/list`) is public; tool execution (`tools/call`) requires an API key in `X-API-Key` or `Authorization: Bearer <key>`.

| Tool | Scope | What It Does |
| --- | --- | --- |
| `search_ip_marks` | API key | Search UKIPO trademarks by text, phonetic match, or Nice class. |
| `find_similar_marks` | API key | Run `DINOv2` (`768d`) and `OpenCLIP` (`512d`) visual similarity lookup for an indexed registration. |
| `visual_clearance_search` | API key | Run a visual clearance check using verbal text, class filters, or precomputed vectors. |
| `list_watch_portfolio` | API key | List watched brand logos and product SKUs configured for weekly visual similarity checks. |
| `create_watch_item` | API key | Add a brand logo or product SKU image to your weekly visual watch list. |
| `list_collision_alerts` | API key | Read `Qwen2.5-VL` verified visual similarity alerts and risk summaries for watched items. |

---

## Remote MCP Setup

### Claude Desktop & Cursor

Add this entry to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mellow-ip-watch": {
      "type": "http",
      "url": "https://ip.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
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
      "url": "https://ip.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## REST Quickstart

Check live index health and per-office counts (public, no key required):

```bash
curl -s "https://ip.mellowdata.net/v1/health"
```

Search recent figurative UKIPO trademarks:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://ip.mellowdata.net/v1/marks?office=UKIPO&has_image=1&limit=10"
```

Find visually similar trademarks for any indexed registration:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://ip.mellowdata.net/v1/similar/UKIPO/UK00004474902?top_k=5"
```

Search UKIPO trademarks:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://ip.mellowdata.net/v1/marks?office=UKIPO&limit=10"
```

---

## Links & Related Mellow Data Servers

- Product Page: [mellowdata.net/visual-trademark-watch](https://mellowdata.net/visual-trademark-watch)
- Portal: [mellowdata.net](https://mellowdata.net)
- Public Datasets MCP: [mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)
- Multi-ATS Tech Jobs: [mellowdata.net/ats-jobs](https://mellowdata.net/ats-jobs)
- Support: `hello@mellowdata.net`

## License

MIT. See [LICENSE](LICENSE).
