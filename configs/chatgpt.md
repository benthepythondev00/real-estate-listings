# ChatGPT setup for Real Estate Listings: Zillow, Realtor.com, Redfin & RentCafe

Open Settings -> Connectors -> Advanced -> Developer mode -> Create connector.

- Name: `real-estate-listings`
- MCP server URL: `https://real-estate-listings.mcpize.run/mcp`
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY` when custom headers are available
- Key: https://mcpize.com/mcp/real-estate-listings

For the OpenAI Responses API, copy `configs/chatgpt-responses-api.json` into the request `tools` array and replace `YOUR_MCPIZE_API_KEY`. Keyless x402 pay-per-call is $0.01 USDC on Base per call.
