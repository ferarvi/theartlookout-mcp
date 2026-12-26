# The Art Lookout · MCP Server

[![Glama MCP Score](https://glama.ai/mcp/connectors/app.theartlookout/open-calls/badges/score.svg)](https://glama.ai/mcp/connectors/app.theartlookout/open-calls)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-app.theartlookout%2Fopen--calls-111111)](https://registry.modelcontextprotocol.io/v0/servers?search=app.theartlookout)
[![Protocol](https://img.shields.io/badge/Transport-Streamable_HTTP-0d5136)](https://mcp.theartlookout.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A **read-only, daily-updated Model Context Protocol (MCP) server** for discovering verified **art residencies, grants, fellowships, awards, and open calls** across Europe and internationally — with structured fees, stipends, durations, coverage flags, and direct links to the publishing institutions.

- **Hosted MCP endpoint (Streamable HTTP · JSON-RPC 2.0):** `https://mcp.theartlookout.app/mcp`
- **Landing & live stats:** https://mcp.theartlookout.app/
- **Health endpoint (JSON):** https://mcp.theartlookout.app/health
- **Status:** Open Beta · **No API key required**

---

## Why this exists

General-purpose AI assistants often hallucinate outdated deadlines, miss regional arts councils, or mix paid-entry calls with funded grants. **The Art Lookout MCP** gives Claude, ChatGPT, and any MCP client a clean, factual, daily-synced catalog sourced directly from **17 European arts councils, ministries, universities, and professional associations**:

- **~165+ active open calls** (no-fee grants, funded residencies, awards, and rolling year-round stipends)
- **Structured facts** extracted once per call: participation fee in EUR, application fee, guaranteed stipend/grant, competitive prize, stay duration range (weeks), travel/production/accommodation/exhibition coverage, eligibility requirements, and EN/DE summaries
- **Direct attribution:** every result links straight to the original publishing institution

---

## Connect in 1 minute

### Claude.ai & Claude Desktop
1. Open **Settings → Connectors → Add custom connector**
2. Name it **The Art Lookout**
3. Paste `https://mcp.theartlookout.app/mcp`
4. Leave authentication empty during Open Beta

### ChatGPT
1. Open **Settings → Apps & Connectors → Create**
2. Set the MCP Server URL to `https://mcp.theartlookout.app/mcp`
3. Enable read-only tools

### Generic MCP JSON configuration
```json
{
  "mcpServers": {
    "theartlookout": {
      "url": "https://mcp.theartlookout.app/mcp"
    }
  }
}
```

---

## Try asking your assistant

- **Funded & no-fee across Europe:**
  > “Use The Art Lookout to find funded art residencies or grants in Austria, Germany, Switzerland, or the Netherlands with no fee, and include direct links.”
- **Closing soon:**
  > “Check The Art Lookout for visual art open calls and awards closing in the next 14 days, sorted by deadline with funding amounts.”
- **Matched to an artist profile:**
  > “I am a visual artist working in printmaking and installation. Use The Art Lookout to find matching no-fee residencies (2–12 weeks) or rolling grants.”

---

## Read-only tools

All four tools are annotated `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`.

| Tool | Description | Key inputs |
|---|---|---|
| `get_stats` | Live totals by category, country, source, and upcoming 7/14/30-day deadlines. | *(none)* |
| `search_open_calls` | Free-text search across title, organization, disciplines, summary, and requirements. | `query`, `country`, `category`, `deadline_after`, `deadline_before`, `lang` (`en`/`de`), `limit` (1–20) |
| `find_matching_calls` | Structured filtering by fee, funding, stay duration, coverage flags, countries, and categories. | `max_fee_eur` (`0` = free, excludes positive application fees), `only_funded`, `min_weeks`, `max_weeks`, `countries`, `categories`, `covers_travel`, `covers_production`, `covers_accommodation`, `includes_exhibition`, `deadline_from`, `deadline_to`, `query`, `lang`, `limit` (1–25) |
| `get_open_call` | Full structured fact sheet for one call by numeric ID, including EN/DE summaries and provenance. | `id` *(required)*, `lang` (`en`/`de`) |

### Example response (`find_matching_calls`)

```json
{
  "id": 2684,
  "title": "Artist-in-Residence 2027 in Dötlingen",
  "url": "https://www.doetlinger-gartenkultour.de/bewerbung/2027-artist-in-residence-aussschreibung/",
  "country": "Germany",
  "category": "residency",
  "deadline": "2027-01-31",
  "terms": {
    "fee_eur": 0,
    "grant_eur": 2000,
    "duration_min_weeks": 5,
    "duration_max_weeks": 5,
    "covers_production": "yes",
    "covers_accommodation": "yes",
    "requirements": "Professional artists with a focus on landscape painting. No nationality or age restrictions stated."
  }
}
```

---

## Try & inspect on Glama

You can browse the server’s tools, inspect its quality score, or test live queries online without installing anything via the [Glama MCP connector listing](https://glama.ai/mcp/connectors/app.theartlookout/open-calls) and [MCP Inspector](https://glama.ai/mcp/inspector):

[![Glama MCP Score](https://glama.ai/mcp/connectors/app.theartlookout/open-calls/badges/score.svg)](https://glama.ai/mcp/connectors/app.theartlookout/open-calls)

---

## Published institutional sources

The public MCP catalog includes **only** authorized primary institutional sources:

- **Austria:** BMWKMS (Grants & Open Calls), Stadt Wien Kultur (MA 7), Land Salzburg Kultur, Land Steiermark Kultur, Land Tirol Kultur, Kunst und Kultur Kärnten, Die Angewandte Wien, Kunstuniversität Linz, Kulturvernetzung Niederösterreich
- **Germany:** Stiftung Kunstfonds, Senatsverwaltung für Kultur Berlin, BBK Berlin · Open Calls
- **Switzerland:** Pro Helvetia (Swiss Arts Council)
- **Netherlands:** Mondriaan Fund
- **Denmark:** Danish Arts Foundation (Kunst.dk)
- **Central Europe:** tranzit.org

---

## Attribution, privacy & takedown

- Only factual, objective metadata and original summaries are served, always linking back to the publishing institution.
- No personal data or third-party full-text articles are redistributed.
- Questions, source inclusion requests, or takedowns: **contact@theartlookout.app**
