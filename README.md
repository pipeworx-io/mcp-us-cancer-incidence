# @pipeworx/us-cancer-incidence

US cancer incidence from the National Cancer Institute and CDC (State Cancer Profiles): age-adjusted rate per 100,000, 95% confidence interval, average annual case count and recent 5-year trend, for the US, every state and every county, by cancer site, race and ethnicity, sex, age group and stage.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5749+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `cancer_sites()` -- the cancer sites, race/ethnicity groups, sexes, age groups and stages `cancer_incidence` accepts, with codes and aliases.
- `cancer_incidence(cancer?, state?, area?, race?, sex?, age?, stage?, limit?)` -- the US row first, then every state (default) or every county of one `state`, in descending rate order. `area` pulls one state or county out of the list. Example: all sites, 2019-2023, US = 453.4 per 100,000, 1,872,272 average annual cases.

## Auth

Keyless.

## Data sources

- National Cancer Institute and Centers for Disease Control and Prevention, State Cancer Profiles, built from the SEER and National Program of Cancer Registries (NPCR) registries. US-government public data.

Read live from the publisher on every call; nothing is stored. The pack reports the publisher's latest 5-year period (currently 2019-2023) and the registry submission it is based on in `data_as_of`. Incidence only: mortality, survival and screening are separate publisher tables and are not covered. Rates are age-adjusted to the 2000 US standard population. A rate the publisher suppresses (small counts) comes back as null, never as zero. Cancer site codes are the publisher's, not ICD codes: esophagus is 017 and stomach is 018. The publisher's county tables also list the state and US rows; the pack returns them as `state` and `us` and keeps `area_rows` to the areas themselves. One publisher request per call; the host is a government site, so keep callers polite.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "us-cancer-incidence": {
      "url": "https://gateway.pipeworx.io/us-cancer-incidence/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/us-cancer-incidence/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/us-cancer-incidence/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/us-cancer-incidence/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5749+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/cancer_sites \
  -H 'Content-Type: application/json' \
  -d '{}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/cancer_sites`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-us-cancer-incidence` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/us-cancer-incidence/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "us-cancer-incidence": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-us-cancer-incidence"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Us Cancer Incidence data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
