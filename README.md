# US Public-Registry Datasets & Zero-Proxy B2B Lead Tools

Fresh, structured B2B lead and company intelligence datasets sourced directly from official US government registries, public ATS job feeds, and lightweight website scans — packaged as fast, zero-proxy [Apify Actors](https://apify.com/maritime-data-lab) and MCP-ready tools.

- **No browser automation or proxy overhead** (typical compute cost is `$0.01–$0.03` per 1,000 records)
- **Clean JSON / CSV / Excel exports** with lead scoring, normalized dates, and deduplicated identifiers
- **AI Agent & MCP compatible** via Apify's hosted MCP server (`https://mcp.apify.com`)
- **Spreadsheet delivery** — Review our [free 15-row sample](https://yanyan44.gumroad.com/l/hccubln) or request a [custom public data workbook](https://yanyan44.gumroad.com/l/stpabq).

---

## Available Actors (`maritime-data-lab`)

| Category | Actor | Data Sources | Pay-per-Event Pricing | Link |
| :--- | :--- | :--- | :--- | :--- |
| **Construction & Trades** | US Building Permits & Contractor Leads | NYC DOB, Chicago, LA, SF, Austin & Seattle open data | `$2.00 / 1,000 permits` | [Open on Apify](https://apify.com/maritime-data-lab/us-building-permits-leads) |
| **Local Business Openings** | US New Liquor Licenses & Openings | TX TABC, NY SLA & Chicago Liquor open portals | `$3.00 / 1,000 leads` | [Open on Apify](https://apify.com/maritime-data-lab/us-new-liquor-licenses-leads) |
| **Local Business Openings** | US New Business Licenses & Openings | Chicago, San Francisco & Los Angeles registries | `$2.00 / 1,000 leads` | [Open on Apify](https://apify.com/maritime-data-lab/us-new-business-licenses-leads) |
| **Lead Enrichment** | B2B Website Contact & Tech Enricher | Direct homepage + `/contact` & `/about` HTTP scan | `$1.50 / 1,000 domains` | [Open on Apify](https://apify.com/maritime-data-lab/b2b-website-contact-tech-enricher) |
| **Tech & AI Hiring** | Tech & AI Startup Jobs Scraper | Greenhouse, Ashby & Lever public JSON feeds | `$1.00 / 1,000 roles` | [Open on Apify](https://apify.com/maritime-data-lab/tech-ats-jobs-scraper) |
| **Trade & Logistics** | US CBP Permitted Customs Brokers | US Customs & Border Protection monthly CSV (~2,589 brokers) | `$3.00 / 1,000 brokers` | [Open on Apify](https://apify.com/maritime-data-lab/us-cbp-customs-brokers) |
| **Trade & Logistics** | US FMC Freight Forwarders & NVOCCs *(upstream currently intermittent/403)* | Federal Maritime Commission `OTI_List.xlsx` (~9,871 records) | `$2.50 / 1,000 records` | [Open on Apify](https://apify.com/maritime-data-lab/fmc-oti-freight-forwarders) |
| **Aviation** | US FAA Part 135 Air Charter Operators | FAA `Part_135_Operators_and_Aircraft.xlsx` (1,687 operators / 10,895 aircraft) | `$3.00 / 1,000 records` | [Open on Apify](https://apify.com/maritime-data-lab/us-faa-part135-charter) |

*(Up to 30% Store tier discounts apply automatically for Bronze, Silver, and Gold Apify subscribers.)*

---

## Free Sample CSV Datasets (Updated Dec 28, 2026)

Inspect real output rows before running an Actor:

- [`samples/us-building-permits-sample.csv`](./samples/us-building-permits-sample.csv) — 25 fresh US building permits (NYC, Chicago, Austin, Seattle) refreshed Dec 28, 2026
- [`samples/us-new-liquor-licenses-sample.csv`](./samples/us-new-liquor-licenses-sample.csv) — 25 newly filed/issued bar, restaurant, and hospitality liquor licenses (TX, NY, Chicago) refreshed Dec 28, 2026
- [`samples/us-new-business-licenses-sample.csv`](./samples/us-new-business-licenses-sample.csv) — 25 newly registered businesses and DBA openings (Chicago, SF, LA) refreshed Dec 28, 2026
- [`samples/ai-startup-jobs-sample.csv`](./samples/ai-startup-jobs-sample.csv) — 20 live roles from Anthropic, OpenAI, Linear, Ramp, Notion, Palantir, Stripe, Databricks, Figma, and Scale AI
- [`samples/us-customs-brokers-sample.csv`](./samples/us-customs-brokers-sample.csv) — 20 US CBP permitted customs brokers with phone numbers, corporate emails, and filer codes

**Custom workbooks** cover one agreed public source, one set of filters and up to 500 records. We include an exceptions list and a short verification note. Confirm the scope and delivery date before ordering. The [$49 commission](https://yanyan44.gumroad.com/l/stpabq) is split into a 50% deposit and a 50% balance on completion. [Weekly feed](https://yanyan44.gumroad.com/l/rluclo)

---

## Quick Start (API, Python & MCP)

### 1. Run synchronously via `cURL`

```bash
curl -X POST "https://api.apify.com/v2/acts/maritime-data-lab~us-building-permits-leads/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "cities": ["nyc", "chicago", "austin"],
    "maxResults": 50
  }'
```

### 2. Run via Python (`apify-client`)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("maritime-data-lab/us-new-liquor-licenses-leads").call(
    run_input={
        "states": ["TX", "NY", "IL"],
        "maxResults": 100,
    }
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["state"], item["recordStatus"], item["businessName"], item["city"])
```

### 3. Connect to AI Agents (MCP) — Claude Desktop, Cursor & Windsurf

All Actors work directly through Apify's hosted MCP server (`https://mcp.apify.com`). Drop this into your MCP config (replace `YOUR_APIFY_TOKEN`):

```json
{
  "mcpServers": {
    "apify-us-leads": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "maritime-data-lab/us-building-permits-leads,maritime-data-lab/b2b-website-contact-tech-enricher"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Then ask your AI agent things like: *"Pull the latest commercial building permits in Austin and enrich the contractor domains for public emails and tech stack."*

---

## Data Compliance

All datasets come strictly from public government open-data portals, official public agency spreadsheets/CSVs, public ATS job board endpoints, or direct public homepage metadata. No logins, paywalls, or anti-bot protections are bypassed.
