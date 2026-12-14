# Repit MCP server: U.S. real estate market data

Repit's hosted MCP server gives Claude, ChatGPT, Cursor and other AI assistants ZIP-level U.S. housing data: home values, rents, cap rates, cash flow, empty-home and rental vacancy rates, schools, colleges, flood claims, crime, landlord laws and price history. It covers about 26,000 ZIP codes, plus cities, counties and states.

It is a remote server. There is nothing to install or run.

| | |
|---|---|
| Sign-in (OAuth) endpoint | `https://repit.org/wp-json/repit/v1/connect` |
| API-key endpoint | `https://repit.org/wp-json/repit/v1/mcp` |
| Transport | Streamable HTTP (stateless JSON-RPC 2.0) |
| Docs and keys | https://repit.org/mcp/ |
| Registry name | `org.repit/market-data` |
| Support | support@repit.org |

## Connect

**Claude (web, desktop, mobile):** Settings → Connectors → Add custom connector. Paste `https://repit.org/wp-json/repit/v1/connect`, then sign in to Repit and press Allow. Access follows your Repit plan. Free accounts work.

**Claude Code:**

```
claude mcp add --transport http repit https://repit.org/wp-json/repit/v1/connect
```

**Cursor, or any client that takes an API key:** get a free key at https://repit.org/mcp/ and add the server with an `Authorization: Bearer rmk_...` header:

```json
{
  "mcpServers": {
    "repit": {
      "url": "https://repit.org/wp-json/repit/v1/mcp",
      "headers": { "Authorization": "Bearer rmk_YOUR_KEY" }
    }
  }
}
```

Without a key, the open tools still answer 5 calls a day per IP.

## Tools

All tools are read-only.

| Tool | What it returns | Plan |
|---|---|---|
| `zip_snapshot` | Full ZIP profile: value, rent, cap rate, cash flow at today's mortgage rate, growth, empty homes, rental vacancy, days to contract, people, tax, flood claims, crime, 5-year trends, landlord rules | Open |
| `area_snapshot` | City, county or state summary with its best ZIPs | Open |
| `nearby_zips` | ZIPs within a radius (up to 25 miles) with key numbers | Open |
| `landlord_laws` | A state's landlord-friendliness rating, eviction notice, rent control and security deposit rules, plus rent-increase caps and notice periods where covered, with statute links | Open |
| `schools_near_zip` | Public schools in or near a ZIP: grade, class size, spending | Open |
| `colleges_near_zip` | Colleges near a ZIP: acceptance, graduation, tuition, earnings, students renting off campus | Open |
| `neighborhoods` | Neighborhoods for a ZIP or a city | Open |
| `market_watch` | Prices by home type and bedroom count, distance from peak, 2008 and 2022 drops, Redfin price per sq ft | Open |
| `zip_history` | Year-by-year home value and rent history for a ZIP | Investor |
| `search_markets` | Filter ZIPs by price, cap rate, growth, vacancy, state and more | Investor |
| `top_markets` | Best ZIP markets for an investing strategy, ranked with the reasons | Investor |
| `compare_zips` | Side-by-side comparison of 2 to 10 ZIPs | Investor |
| `export_markets_csv` | CSV of a market search | Investor |
| `get_pricing_info` | Plans and limits | Open |

## Plans

| Plan | Calls per day |
|---|---|
| No key | 5 (open tools only) |
| Free account | 50 |
| Investor ($19/mo) | 500, plus search, history and CSV export |
| Investor Pro+ ($49/mo) | 2,000, plus bigger exports |

## Example prompts

- "Find 15 ZIP codes under $250,000 with a cap rate above 6% and positive 5-year growth. Export them as CSV."
- "Compare 78745, 29607 and 37211 for a buy-and-hold rental."
- "What are Tennessee's landlord rules, and how does Shelby County look for rentals?"
- "Which schools and colleges are near 38138?"

## Where the numbers come from

Zillow (ZHVI home values, ZORI rents), HUD Fair Market Rents, U.S. Census American Community Survey, NCES and the College Scorecard, FEMA flood insurance claims, FBI crime data, Redfin, FHFA, Freddie Mac and FRED mortgage rates. Each answer names its source and links to the matching page on repit.org.

## About this repository

This repository holds the registry metadata (`server.json`) and documentation. The server itself runs on repit.org.
