<p align="center"><img src="icon.png" width="96" height="96" alt="Nöbetçi Eczane"></p>

# Nöbetçi Eczane MCP server

On-duty (after-hours, *nöbetçi*) pharmacies in Turkey, for today and tomorrow, by province, district or location. A free remote MCP server from [nobetcieczane.biz](https://nobetcieczane.biz/). No account or API key is needed.

[Türkçe](README.tr.md) · [Setup page](https://nobetcieczane.biz/yapay-zeka/) · Official MCP Registry: `biz.nobetcieczane/nobetci-eczane`

## Connection

| | |
|---|---|
| URL | `https://mcp.nobetcieczane.biz/mcp` |
| Transport | Streamable HTTP (stateless) |
| Authentication | None |
| Limits | 90 calls a minute and 1,000 a day per IP address (UTC day) |
| Languages | Turkish (default) and English answers |
| Data | Updated twice a day (09:20 and 16:30, Turkey time) from the official on-duty lists |

Answers include each pharmacy's address, phone, duty hours and a link to its page. In Turkey a duty shift runs from 09:00 to 09:00 the next day, so at 02:00 the list in force is the previous day's.

## Tools

### `nobetci_eczaneler`: on-duty pharmacies of a province or district

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `il` | string | | Province name or plate code: `"İstanbul"`, `"istanbul"`, `"34"` |
| `ilce` | string | | District name: `"Kadıköy"`, `"kadikoy"`. On its own it is searched across Turkey |
| `gun` | `"bugun"` \| `"yarin"` | `"bugun"` | Tonight's (or the current) shift, or tomorrow's |
| `sayfa` | integer 1–50 | 1 | 20 results per page |
| `dil` | `"tr"` \| `"en"` | `"tr"` | Answer language |

Give `il`, `ilce` or both. Turkish letters are optional.

### `en_yakin_nobetci_eczane`: nearest on-duty pharmacies

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `lat` | number | | Latitude within Turkey, e.g. `40.98` |
| `lng` | number | | Longitude within Turkey, e.g. `29.05` |
| `adet` | integer 1–5 | 3 | How many pharmacies |
| `dil` | `"tr"` \| `"en"` | `"tr"` | Answer language |

Results come with straight-line distance and walking and driving estimates.

Both tools are read-only.

## Setup

**Claude** (claude.ai, desktop, mobile): Settings → Connectors → Add custom connector. Name: Nöbetçi Eczane, URL: `https://mcp.nobetcieczane.biz/mcp`, no authentication.

**ChatGPT**: Settings → Apps & Connectors → Advanced settings → turn on Developer mode, then Create. MCP server URL: `https://mcp.nobetcieczane.biz/mcp`, authentication: none.

**Claude Code**

```sh
claude mcp add --transport http nobetci-eczane https://mcp.nobetcieczane.biz/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "nobetci-eczane": {
      "url": "https://mcp.nobetcieczane.biz/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "nobetci-eczane": {
      "type": "http",
      "url": "https://mcp.nobetcieczane.biz/mcp"
    }
  }
}
```

**Gemini CLI** (`~/.gemini/settings.json`)

```json
{
  "mcpServers": {
    "nobetci-eczane": {
      "httpUrl": "https://mcp.nobetcieczane.biz/mcp"
    }
  }
}
```

Menu names can differ slightly between app versions. The URL is the same everywhere.

## Example questions

- "Kadıköy'de bu gece hangi eczaneler nöbetçi?"
- "Which pharmacies are open tonight in Antalya Muratpaşa?"
- "List tomorrow's on-duty pharmacies in Ankara Çankaya."
- "What is the nearest on-duty pharmacy to me?" (with your location shared)

## Privacy

We log which tool was called, the province and district asked for, how many results came back and the kind of app that sent the request (e.g. Claude, ChatGPT). We do not log your IP address or the location you share. The IP is only counted in the moment, for the limits. Cloudflare, our infrastructure provider, keeps its own security logs.

## Using the answers

You may use what your assistant tells you for yourself. If you show the data on a site or in an app, link to [nobetcieczane.biz](https://nobetcieczane.biz/) as the source. Bulk copying and republishing are not allowed ([terms, in Turkish](https://nobetcieczane.biz/kullanim-kosullari/)).

Nöbetçi Eczane is independent. It is not affiliated with the Turkish Pharmacists' Association, the pharmacists' chambers or any public body. If you are after a particular medicine, call the pharmacy before you go.

## About this repository

This repository holds the documentation, the [`server.json`](server.json) entry for the official MCP Registry and the icon. The server code and the data are not here. The MIT license covers this documentation only. It does not cover the pharmacy data the server returns.

Need a higher limit, or found a problem? Write to support@nobetcieczane.biz or open an issue.

Made by Hyper App Studios.
