# Install Real Estate Listings MCP in Kiro or any MCP client

Real Estate Listings MCP is a hosted remote MCP server with 20 read-only real estate tools. It returns live JSON rows for Zillow homes for sale and sold, Zillow property records by URL, ZPID or street address, Realtor.com, Redfin, RentCafe, Zumper, PadMapper, HotPads, Apartments.com, Craigslist, Kijiji, Airbnb, ImmoScout24, Immowelt, Otodom, Imovirtual, Boligsiden, Property Finder and Zonaprop. It runs on our own Apify Actors, so the client needs no portal account, cookie or source API key.

- Server page and API key: https://mcpize.com/mcp/real-estate-listings
- Repository: https://github.com/benthepythondev00/real-estate-listings
- Endpoint: `https://real-estate-listings.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans on MCPize: Free 50 calls/month, pay-as-you-go $0.013/call, Pro $9/month for 1,063 calls, Business $29/month for 3,427 calls.
- Privacy policy: https://mcpize.com/privacy
- Support: https://github.com/benthepythondev00/real-estate-listings/issues or benthepythondev0@gmail.com

## 1. Get a free MCPize key

Open https://mcpize.com/mcp/real-estate-listings and create a free MCPize key. Every tool call counts as one MCPize call. The Free plan includes 50 calls a month and needs no card.

The endpoint requires this key on every request. A request without the Authorization header returns HTTP 401 with message `Bearer token required`.

If the user already gave you a key, use it. Otherwise ask the user for their `MCPIZE_API_KEY` or put the placeholder `YOUR_MCPIZE_API_KEY` in the config and tell the user to replace it before the first tool call.

## 2. Add the server to Kiro

Open the one-click install link:

https://kiro.dev/launch/mcp/add?name=real-estate-listings&config=%7B%22url%22%3A%22https%3A%2F%2Freal-estate-listings.mcpize.run%2Fmcp%22%2C%22headers%22%3A%7B%22Authorization%22%3A%22Bearer%20%24%7BMCPIZE_API_KEY%7D%22%7D%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D

Kiro asks you to approve `MCPIZE_API_KEY`, then adds the remote server to your workspace or user MCP settings. You can also add this entry under `mcpServers` in `.kiro/settings/mcp.json` (workspace) or `~/.kiro/settings/mcp.json` (global):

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

Set `MCPIZE_API_KEY` in the environment Kiro runs in, or in the Kiro Web sandbox environment variables. Kiro expands environment variables after you approve them.

## 3. Add the server to other MCP clients

For Claude Desktop, Cursor or another MCP client that supports remote Streamable HTTP servers, use the same URL and header:

```json
{
  "mcpServers": {
    "real-estate-listings": {
      "url": "https://real-estate-listings.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCPIZE_API_KEY"
      }
    }
  }
}
```

For Cline, the remote server entry uses `"type": "streamableHttp"` and `${env:MCPIZE_API_KEY}` in place of the placeholder key.

## 4. Verify the connection

After adding the server, run `/mcp` in Kiro and confirm 20 tools are loaded. Then ask:

"Run search_zumper_rentals for Austin, TX with limit 2."

The result should include two rows with `source`, `name`, `address`, `price_min`, `price_max`, `beds_min`, `beds_max`, `url` and `lead_score`. A real keyed call on 2026-12-23 returned Mueller Flats Apartments at 1071 Clayton Ln, Austin, TX 78723 with rents $893 to $1,592 and Seabrook Square at 3515 Manor Rd, Austin, TX 78723 with rents $1,206 to $1,932.

Other example calls:

- `search_zillow_homes` `{"locations":["Austin, TX"],"listing_type":"sold","min_beds":3,"limit":10}` returns Zillow sold homes.
- `get_zillow_property_details` `{"homes":["7706 Cloudberry Cir, Austin, TX"],"max_comparables":3}` returns the full Zillow record for one address.
- `search_realtor_com` `{"locations":["78704"],"listing_type":"for_sale","limit":5}` returns Realtor.com for-sale rows.
- `search_redfin_rentals` `{"location":"Austin, TX","max_price":2000,"min_beds":2,"limit":5}` returns Redfin rental rows.
- `search_rentcafe_apartments` `{"locations":["Austin, TX"],"max_rent":1800,"min_beds":1,"limit":5}` returns RentCafe apartment rows.
- `search_craigslist_housing` `{"city":"sfbay","category":"apa","min_bedrooms":1,"max_price":4000,"limit":5}` returns Craigslist housing posts.

## Limits and billing

- Every call returns at most 20 listings (10 for Zumper, HotPads, Craigslist and Immowelt; Zillow property details returns up to 5 homes). Each call accepts at most 5 locations, search links or homes.
- Calls take 4 to 90 seconds; most finish in under 10 seconds.
- Unknown filter values are refused before any paid run starts.
- One tool call counts as one call on the MCPize plan: Free 50 calls/month, pay-as-you-go $0.013/call, Pro $9 for 1,063 calls, Business $29 for 3,427 calls.
- The server is stateless. Saved-search monitoring stays on the Apify Actors directly.
- A field a portal does not publish comes back null or omitted, never guessed.

## Safety and data notes

- All 20 tools are read-only and perform no writes on any connected platform.
- The hosted server runs no local code on the user's machine and stores no data between calls. The MCPize key is sent over HTTPS in the Authorization header.
- No source account, login or cookie is needed. The server runs the portal Actors on its own Apify account and sends no credential to the source portals.
- The server reads public property portal pages and public APIs, and is not affiliated with or endorsed by any of the portals.
- Privacy policy: https://mcpize.com/privacy. Terms: https://mcpize.com/terms.
