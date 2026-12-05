# Outscraper MCP

## Tagline
Search and extract business data with Outscraper from any MCP client.

## Description
Outscraper MCP gives an MCP client business-data tools from Outscraper. Search the Business Catalog by type and location, review a Business Catalog preview, and retrieve Full records for the businesses you select. Check an estimate and the account before a paid request. Run a supported Google Maps, web, or enrichment service, then follow that request and read the completed results in the conversation.

The Hosted MCP endpoint is https://api.outscraper.com/mcp. Sign in with an Outscraper account. This repository is the optional Node bridge for clients that need a local process. The Setup guide is https://mcp.outscraper.com/. Catalog previews may mask some fields. Available tools depend on the connected account.

## Setup Requirements
- `OUTSCRAPER_API_KEY` (required for the Node bridge): Account API key for the local bridge. Create one at https://app.outscraper.com/api-key. A hosted OAuth connection uses https://api.outscraper.com/mcp and does not use this variable.
- `OUTSCRAPER_API_BASE_URL` (optional): API origin for the Node bridge. The default is https://api.outscraper.com. The bridge appends `/mcp/<API_KEY>`.

## Category
Data & Analytics

## Use Cases
Lead research, Local business search, Contact enrichment, Review collection

## Features
- Hosted OAuth connection at the Hosted MCP endpoint
- Official Node bridge for clients that start a local MCP process
- Business Catalog preview with masked fields
- Filters for country, state, city, category, rating, and website
- Full records for businesses you select
- Estimate before a paid retrieval
- Account balance check
- Supported Google Maps, web, and enrichment services
- Request status and completed results by request ID

## Getting Started
- "Find five dentists in Boston, Massachusetts, with websites and ratings of at least 4.2. Show a catalog preview."
- "Estimate the cost of retrieving five full business catalog records. Stop after the estimate."
- "Check the status of my existing Outscraper extraction request and show the results if it has finished."
- Tool: search_businesses — Business Catalog preview when you know the location and business type.
- Tool: fetch — Masked preview for one business ID returned by search.
- Tool: pricing_get — Estimate a paid retrieval or service before running it.
- Tool: search_businesses_full — Full records for selected business IDs after the estimate is approved.
- Tool: requests_get — Status and results for an extraction request.

## Tags
outscraper, business-data, google-maps, lead-generation, local-search, web-scraping, enrichment, reviews, contacts, mcp

## Documentation URL
https://mcp.outscraper.com/
