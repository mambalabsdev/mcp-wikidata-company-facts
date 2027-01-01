# Wikidata Company Facts MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-wikidata-company-facts/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-wikidata-company-facts) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-wikidata-company-facts%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-wikidata-company-facts&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-wikidata-company-facts)](https://www.npmjs.com/package/@mambalabsdev/mcp-wikidata-company-facts) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-wikidata-company-facts)](https://www.npmjs.com/package/@mambalabsdev/mcp-wikidata-company-facts) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-wikidata-company-facts)](https://github.com/mambalabsdev/mcp-wikidata-company-facts/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-wikidata-company-facts) <a href="https://serverdex.io/server/com-mambabuilt-mcp-wikidata-company-facts?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Wikidata Company Facts: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-wikidata-company-facts-f93a4f2a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-wikidata-company-facts-f93a4f2a)


An MCP server for the Mamba Labs Wikidata Company Facts actor on Apify. Wikidata company facts as rows.

![Wikidata Company Facts output sample](docs/screenshots/wikidata-company-facts.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes company names, website domains, or Wikidata IDs and returns one row per company found on Wikidata: legal name, website, founded, headquarters, industry, parent and subsidiaries, founders, CEO, employees with headcount change since the prior dated count, revenue, tickers, and identifiers including SEC CIK and OpenCorporates ID.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-wikidata-company-facts": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-wikidata-company-facts"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `lookup_wikidata_company_facts` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "What does Wikidata list as Stripe's headquarters, founders, and parent company?"
- "Give me the ticker, LEI, and employee count for siemens.com."

## Tool

`lookup_wikidata_company_facts`. One tool. Example arguments:

```json
{
  "companies": [
    "Stripe"
  ],
  "domains": [
    "siemens.com"
  ]
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `companies` | array | no | Company names to look up, for example Stripe or Siemens. The best company match on Wikidata is returned; items that are not companies (places, people, products) are skipped. One name per line; commas inside a name are kept. In Clay, put the column inside a one item list. |
| `domains` | array | no | Company websites or domains, for example hubspot.com or https://www.siemens.com. Matched against the official website on Wikidata; when no item stores that exact website, the brand word is searched and kept only if its official website is on the same domain. |
| `qids` | array | no | Wikidata item IDs such as Q7624104, or wikidata.org item links. |
| `max_matches_per_name` | number | no | Most companies returned for one company name, 1 to 5. Default 1, the best match. Raise it for a name that several companies share; each company returned is charged. |
| `include_subsidiaries` | boolean | no | true (default) adds subsidiaries: the item's subsidiary statements plus every item that names it as parent organization, up to 50 names. false skips that lookup. |
| `language` | string | no | Language code for names, labels, and the Wikipedia link, for example en, de, fr, or pt-br. Default en. A label missing in that language falls back to English. |
| `dedupe` | boolean | no | true (default) returns each company once per run, even when two inputs find it. A repeat returns a free row with the Wikidata ID. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Rows for inputs with no match are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `company-row`, one company | $0.002 | $0.0019 | $0.0018 | $0.0017 |
| `apify-actor-start`, per run start | $0.003 | $0.003 | $0.003 | $0.003 |

Inputs with no match, repeats, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/wikidata-company-facts](https://apify.com/mambalabs/wikidata-company-facts)

## License

MIT. See [LICENSE](LICENSE).
