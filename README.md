# Real Estate Listings MCP

Hosted Model Context Protocol server with 20 read-only real estate tools across 18 portals. It returns live JSON rows for Zillow homes for sale and sold, Zillow property records by URL, ZPID or street address, Realtor.com, Redfin, RentCafe, Zumper, PadMapper, HotPads, Apartments.com, Craigslist, Kijiji, Airbnb, ImmoScout24, Immowelt, Otodom, Imovirtual, Boligsiden, Property Finder and Zonaprop.

- Server page and API keys: https://mcpize.com/mcp/real-estate-listings
- MCP endpoint: `https://real-estate-listings.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans: Free 50 calls/month ($0), pay-as-you-go $0.013/call, Pro $9/month for 1,063 calls, Business $29/month for 3,427 calls.
- Install guide for agents: [llms-install.md](llms-install.md)
- Privacy policy: https://mcpize.com/privacy
- Support: open an issue at https://github.com/benthepythondev00/real-estate-listings/issues or email benthepythondev0@gmail.com

The server runs its own Apify Actors at call time. It needs no Zillow, Realtor.com, Redfin, RentCafe, Zumper, PadMapper, HotPads, Apartments.com, Craigslist, Kijiji, Airbnb, ImmoScout24, Immowelt, Otodom, Imovirtual, Boligsiden, Property Finder or Zonaprop login, cookie or API key. It is an independent product and is not affiliated with or endorsed by any of those portals.

## Connect in Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=real-estate-listings&config=%7B%22url%22%3A%22https%3A%2F%2Freal-estate-listings.mcpize.run%2Fmcp%22%2C%22headers%22%3A%7B%22Authorization%22%3A%22Bearer%20%24%7BMCPIZE_API_KEY%7D%22%7D%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Get a free MCPize key on https://mcpize.com/mcp/real-estate-listings first, then click Add to Kiro or open the [one-click install link](https://kiro.dev/launch/mcp/add?name=real-estate-listings&config=%7B%22url%22%3A%22https%3A%2F%2Freal-estate-listings.mcpize.run%2Fmcp%22%2C%22headers%22%3A%7B%22Authorization%22%3A%22Bearer%20%24%7BMCPIZE_API_KEY%7D%22%7D%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D). Kiro asks you to approve the `MCPIZE_API_KEY` environment variable, then adds the remote server to your workspace or user MCP settings.

Alternatively, add this entry under `mcpServers` in `.kiro/settings/mcp.json` (workspace) or `~/.kiro/settings/mcp.json` (global):

```json
{
  "mcpServers": {
    "real-estate-listings": {
      "url": "https://real-estate-listings.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${MCPIZE_API_KEY}"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `MCPIZE_API_KEY` in the environment Kiro runs in, or in the Kiro Web sandbox environment variables. Kiro expands environment variables after you approve them. Then run `/mcp` in Kiro to confirm 20 tools are loaded, and ask: "Run search_zumper_rentals for Austin, TX with limit 2."

## Tools

| Tool | Source | What it returns |
|---|---|---|
| `search_zumper_rentals` | Zumper (US, CA) | Rentals by city slug, rent, beds, Airbnb-friendly filter, optional photos; phone, agent, lead score |
| `search_padmapper_rentals` | PadMapper (US, CA) | Rentals by city slug, rent, beds, optional photos |
| `search_hotpads_rentals` | HotPads (US) | Rentals with sqft, units available, specials and pets |
| `search_zillow_rentals` | Zillow (US) | Rentals by city or ZIP, rent and unit types |
| `search_apartments_com` | Apartments.com (US) | Properties with rents, fees, specials, optional floor plans and units |
| `search_redfin_rentals` | Redfin (US) | Rentals by city, ZIP or search link, or 1-5 direct listing URLs; price, bed, bath and pet filters; amenities, floor plans, specials and a 0-100 value score |
| `search_rentcafe_apartments` | RentCafe (US) | Apartments by city, ZIP or search URLs; rents, floor plans, move-in specials, fees, pet policy and phone |
| `search_craigslist_housing` | Craigslist (US, CA) | Housing posts with neighborhood price-vs-median, possibleScam flag, sqft from the post when present, optional contacts and a 0-100 lead score, photos and direct posting URLs with removed-post rows |
| `search_kijiji` | Kijiji (CA) | Listings from any Kijiji search link |
| `search_zillow_homes` | Zillow (US) | For sale or sold, price, beds, home type, days on Zillow |
| `get_zillow_property_details` | Zillow (US) | Full record by URL, ZPID or street address: price, Zestimate, rent Zestimate, gross rental yield, price and tax history, agent, schools, climate risk and photos; optional comps, 10-year Zestimate history and Walk, Transit and Bike scores |
| `search_realtor_com` | Realtor.com (US) | For sale, for rent, sold, pending and off market; MLS id and agent |
| `search_airbnb` | Airbnb | Stays for a place and dates with nightly and total price |
| `search_immobilienscout24` | ImmoScout24 (DE) | Rent or buy, apartments, houses, rooms, offices; agent contact |
| `search_immowelt` | Immowelt (DE) | Rent or buy with price, size and room filters |
| `search_otodom` | Otodom (PL) | Rent or sale by location slug and property kind |
| `search_imovirtual` | Imovirtual (PT) | Buy or rent by region |
| `search_boligsiden` | Boligsiden (DK) | Homes from any Boligsiden search link, agent contact |
| `search_propertyfinder` | Property Finder (AE) | Buy or rent by area, RERA permit, agent and broker contact |
| `search_zonaprop` | Zonaprop (AR) | Listings from any Zonaprop search link, agency phones |

Every tool returns at most 20 listings per call (10 for Zumper, HotPads, Craigslist and Immowelt; Zillow property details returns up to 5 homes) and refuses unknown filter values before anything runs.

```json
{"tool": "search_zillow_homes", "arguments": {"locations": ["Austin, TX"], "listing_type": "sold", "min_beds": 3, "limit": 10}}
```

## Limits

- Calls take 4 to 90 seconds; most finish in under 10.
- At most 5 locations, search links or homes per call.
- The server is stateless. It stores no history between calls, so saved-search monitoring for Redfin, Zumper and Apartments.com stays on the Apify Actors directly: https://apify.com/benthepythondev
- Values keep each portal's own formats. A field a portal does not publish comes back null or omitted, never guessed.

## Plans

| Plan | Quota and price |
|---|---|
| Free | 50 calls/month ($0) |
| Pay-as-you-go | $0.013 per call, no monthly commitment |
| Pro | 1,063 calls/month ($9/month, $0.0085/call) |
| Business | 3,427 calls/month ($29/month, $0.0085/call) |

See https://mcpize.com/mcp/real-estate-listings for the current plans and key.

## Example prompts

- "Find 2-bedroom Redfin rentals in Austin under $2,000 with move-in specials and floor plans."
- "Look up the full Zillow record for 7706 Cloudberry Cir, Austin, TX: price, Zestimate, rent Zestimate, tax history and the listing agent's phone."
- "List RentCafe apartments in Austin, TX with one-bedroom floor plans and a rent special, showing pet fees."
- "Find 2-bedroom apartments in Austin under $1,800 on Zillow and Apartments.com and compare move-in specials."
- "Which homes in 78704 sold in the last 90 days, and what did they sell for?"
- "List rentals in Berlin with at least 3 rooms on ImmoScout24, with the agent's phone."
- "What does an Airbnb in Lisbon cost for 2 adults from June 10 to 14?"
- "Show villas for sale in Dubai Marina with the broker's contact."

## Security and data notes

- The server has 20 read-only tools and performs no writes on any connected platform.
- The only credential Kiro stores is your MCPize API key in the local MCP settings or Kiro sandbox environment. The endpoint sees that header over HTTPS; no credential is sent to the source portals.
- The tools read public pages only and never ask for or use a Zillow, Realtor.com, Redfin, RentCafe, Zumper, PadMapper, HotPads, Apartments.com, Craigslist, Kijiji, Airbnb, ImmoScout24, Immowelt, Otodom, Imovirtual, Boligsiden, Property Finder or Zonaprop password, cookie or developer key.
- MCPize privacy policy: https://mcpize.com/privacy. MCPize terms: https://mcpize.com/terms.
- The endpoint is hosted at `https://real-estate-listings.mcpize.run/mcp`; there is no local binary or code download.

## Feedback and issues

Open an issue at https://github.com/benthepythondev00/real-estate-listings/issues or email benthepythondev0@gmail.com for support.

Independent server by benthepythondev. Not affiliated with or endorsed by Zillow, Realtor.com, Redfin, RentCafe, Zumper, PadMapper, HotPads, Apartments.com, Craigslist, Kijiji, Airbnb, ImmoScout24, Immowelt, Otodom, Imovirtual, Boligsiden, Property Finder or Zonaprop. The same property data is available through Apify Actors: https://apify.com/benthepythondev
