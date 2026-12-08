# EPKO MCP server

[![EPKO MCP connector](https://glama.ai/mcp/connectors/tech.epko/epko/badges/score.svg)](https://glama.ai/mcp/connectors/tech.epko/epko)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/epko-tech/epko-mcp)
[![Official MCP Registry: tech.epko/epko](https://img.shields.io/badge/MCP%20Registry-tech.epko%2Fepko-C8102E)](https://registry.modelcontextprotocol.io/v0/servers?search=tech.epko)

Public [Model Context Protocol](https://modelcontextprotocol.io) server of **[EPKO](https://epko.tech/en)**. We build custom software, automations and AI assistants for companies, and stay with them after launch. We run our own products in production, so we know what happens to a system in its second and third year.

Connect it to your AI assistant and ask about EPKO: what we do, what it costs, what we have built, what we write about, and how to reach us. Reading needs no sign-in and no API key.

| | |
| --- | --- |
| Endpoint | `https://epko.tech/mcp` |
| Transport | Streamable HTTP (JSON-RPC over POST, stateless, no SSE) |
| Auth | none |
| Server card | [epko.tech/mcp/server-card](https://epko.tech/mcp/server-card) |
| Registry name | `tech.epko/epko` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=tech.epko) |
| Languages | Polish (`pl`, default) and English (`en`) |
| Website | [epko.tech](https://epko.tech) · [English version](https://epko.tech/en) |

This repository holds the public description of the server: this README and [`server.json`](server.json), the manifest published to the MCP Registry. The server itself runs as part of the [epko.tech](https://epko.tech) website.

## Connect

**Claude Code**

```bash
claude mcp add --transport http epko https://epko.tech/mcp
```

**Claude Desktop, Cursor, Windsurf and other clients with remote servers** (`mcp.json` / `claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "epko": {
      "type": "http",
      "url": "https://epko.tech/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "epko": { "type": "http", "url": "https://epko.tech/mcp" }
  }
}
```

**Plain HTTP**

```bash
curl -s https://epko.tech/mcp \
  -H "content-type: application/json" \
  -H "accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_company_info","arguments":{"locale":"en"}}}'
```

## Tools

Read tools are annotated `readOnlyHint: true` and return Markdown plus `structuredContent`.

| Tool | What it returns |
| --- | --- |
| `get_company_info` | Who EPKO is, company registry data, e-mail, a link to book a free call, and how we work with clients. |
| `list_services` | Services (AI implementation, websites, custom software, AI assistants, automations, technical consulting) and industry pages, with URLs. |
| `list_products` | EPKO's own products: description, audience, status and URLs. |
| `list_case_studies` | Case studies and client projects, optionally filtered by a phrase. |
| `get_pricing` | The current price list from our ERP, net amounts. Assistants should quote only these numbers. |
| `search_blog` | Blog posts by phrase, or the latest posts. |
| `get_blog_post` | A full blog post in Markdown, by slug or URL. |
| `list_reports` | EPKO data reports built on Statistics Poland (GUS) and Eurostat data, such as "AI in Polish companies 2026": title, date, URL, licence (CC BY 4.0), sections and datasets with links to CSV files. |
| `get_report` | A report in Markdown: key findings, sections with figures, data tables, methodology, sources and how to cite it. Optionally one section or one dataset. |
| `check_website` | A quick automated check of a homepage: accessibility basics, cookies and privacy, HTTPS and security headers. Returns a preview (score 0–100, three area scores, the top two issues). The full result goes only to someone with an e-mail address in the checked domain. Collects no personal data. |
| `get_sitemap` | Every public URL of epko.tech, grouped by section, with language and last update. |
| `get_page` | Any public epko.tech page as clean Markdown. |
| `send_inquiry` | Sends an inquiry to the EPKO team. Requires the user's explicit consent (`consent: true`). |
| `request_free_audit` | Orders a free website audit (accessibility, cookies, security), delivered by e-mail. Requires explicit consent. |

The two write tools are meant to be called only when the user asks for it, with the user's own details. Without `consent: true` the server refuses. Both share a rate limit.

## Resources and prompts

- Resources `epko://{pl,en}/{company,services,products,case-studies,pricing,sitemap}`, the same text as the matching tools, for clients that prefer to attach documents.
- Resource template `https://epko.tech/{+path}`: any public page as Markdown.
- Prompts `company_overview`, `estimate_project`, `draft_inquiry` and `free_website_audit`. Each one tells the assistant to take prices only from `get_pricing`, not to invent anything and not to send anything without consent.

## Other ways to read EPKO

- [llms.txt](https://epko.tech/llms.txt) and [llms-full.txt](https://epko.tech/llms-full.txt)
- Every page as Markdown: add `.md` to the URL or send `Accept: text/markdown`
- [Sitemap](https://epko.tech/sitemap.xml) and [blog RSS](https://epko.tech/blog/rss.xml) ([English](https://epko.tech/en/blog/rss.xml))

## Where it is listed

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=tech.epko) as `tech.epko/epko`.
- [Glama MCP directory](https://glama.ai/mcp/connectors/tech.epko/epko): browse the tools, check the quality score and test the server online with MCP Inspector before you connect it.
- [mcpservers.org](https://mcpservers.org/servers/epko-tech/epko-mcp).

## Contact

Questions about the server or a project: [epko.tech/en/contact](https://epko.tech/en/contact) or office@epko.tech. Issues in this repository are welcome too.

## License

[MIT](LICENSE), © 2026 [EPKO](https://epko.tech). The license covers this repository (README and `server.json`). The content the server returns comes from [epko.tech](https://epko.tech) and stays EPKO's.
