# Local Business Counts by Outscraper

Estimate how many businesses match a market before you build a list. Ask Claude a question such as "How many dentists are in Boston?" and it returns an estimate from the Outscraper Business Catalog, with the location and filters it applied. Ask for examples and it shows a small sample of matching businesses.

The plugin is free. It needs no Outscraper account, sign-in or API key.

## What it includes

- **Connector:** the Outscraper Public MCP server at `https://api.outscraper.com/public/mcp`, with two read-only tools:
  - `estimate_businesses` returns an estimated count of matching catalog records.
  - `preview_businesses` returns a sample of 1 to 10 matching businesses.
- **Skill:** `estimate-local-businesses` tells Claude how to turn a request into catalog filters, when to call each tool, and how to report the result honestly.

## Install

In Claude Code, add the Outscraper marketplace and install the plugin:

```
/plugin marketplace add outscraper/outscraper-mcp-server
/plugin install outscraper-local-business-counts@outscraper
```

On claude.ai or in Cowork, go to **Customize > Plugins > Add > Add marketplace**, enter `outscraper/outscraper-mcp-server`, install **Local Business Counts by Outscraper**, then add the **outscraper-public** connector from the plugin's **Connectors** tab. It asks for no sign-in.

## Use it

Try prompts like these:

- "Estimate how many dentists are in Boston, Massachusetts."
- "How many plumbers in Austin, Texas, have no website listed? Show five examples."
- "Count coffee shops in Chicago rated 4.5 or higher with at least 100 reviews."

You can filter by country, state, city, county, postal code, business category, name, rating, review count, business status, and whether a website or phone number is listed.

## What it does not do

The counts come from the Outscraper Business Catalog. They are a stored snapshot, so they can lag behind current listings, and they are not a guarantee of how many records any other Outscraper service would return. An unavailable estimate is reported as unavailable, never as zero.

The public tools do not return phone numbers, website addresses, emails, owner contacts, exact addresses or coordinates. They do not export full lists, run live scraping, or use paid Outscraper services. Full records and the other Outscraper services require an Outscraper account and are not part of this plugin.

## Data

When you ask a question, Claude sends the filters it builds from your request (for example the category, location and rating threshold) to `api.outscraper.com`. Outscraper returns the estimate or sample. The plugin sends no account details, files or conversation history, and it stores nothing on your computer. Outscraper's handling of requests is covered by its [privacy policy](https://outscraper.com/privacy-policy/).

## Data sources and removal

Outscraper aggregates publicly available information from many public sources, such as Google Maps, Yelp, Facebook, open map data and business websites. Users choose which sources to query and what to retrieve, and the service returns the information as it appears at the source, without alteration. Users are solely responsible for their use of the service and of any information obtained through it, including ensuring they have a lawful basis for any processing of personal data. Outscraper does not provide legal advice and makes no representation that any particular use complies with the GDPR or any other law. Questions or requests about personal data, including removal requests, can be sent to support@outscraper.com. See our [Privacy Policy](https://outscraper.com/privacy-policy/), [Terms of Service](https://outscraper.com/terms-of-service/) and [GDPR Information](https://outscraper.com/gdpr-information/).

This plugin reads Outscraper's stored Business Catalog. It returns estimated counts and samples of up to 10 businesses with name, category, general location, rating, review count, and whether a phone number or website is listed.

## Support

Setup guide: [mcp.outscraper.com](https://mcp.outscraper.com/). Questions and problems: [Outscraper support](https://outscraper.com/contact-us/).
