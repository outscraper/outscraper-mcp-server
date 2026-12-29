# Business Enrichment by Outscraper

Enrich the companies you already work with, straight from a conversation. Give Claude a list of company domains, email addresses or phone numbers and it can add company details such as size, industry, revenue and founding year, and check whether emails and phone numbers are valid. Results are charged to your Outscraper account only after you approve a price.

Connecting asks you to sign in to your Outscraper account (OAuth). No API key is needed.

## Install

On claude.ai, add the **Business Enrichment by Outscraper** connector from the directory and sign in to your Outscraper account when asked.

## What it does

The connector has six tools:

- **Company details (paid):** `company_insights` looks up company size, industry, revenue and founding year from company domains or URLs.
- **Email check (paid):** `emails_validator` checks whether email addresses you supply are valid and likely deliverable.
- **Phone check (paid):** `phones_enricher` checks international phone numbers you supply and looks up their carrier and line type.
- **Pricing and account (free):** `pricing_get` shows rates and a cost estimate, `balance_get` shows your account balance, and `requests_get` reads the results of a request.

The plugin also includes a skill, `enrich-business-data`, that tells Claude which tool to use, when to check the price and ask you, and how to report results.

The paid tools run as requests on your Outscraper account. Claude checks the price with `pricing_get` and asks you before it spends.

## Example prompts

- "Check which of these 20 email addresses are deliverable."
- "Roughly how big is example.com, and what industry is it in?"

## What it sends and where

The plugin has no code, hooks or scripts. It adds one remote connector, `https://api.outscraper.com/enrichment/mcp`, run by Outscraper. When you use a tool, Claude sends that tool's inputs (company domains or URLs, email addresses or phone numbers you supply, and request IDs) to that address over HTTPS, signed in with your Outscraper account. The plugin stores nothing and sends nothing anywhere else.

## Data sources and privacy

Outscraper aggregates publicly available information from many public sources, such as Google Maps, Yelp, Facebook, open map data and business websites. Users choose which sources to query and what to retrieve, and the service returns the information as it appears at the source, without alteration. Users are solely responsible for their use of the service and of any information obtained through it, including ensuring they have a lawful basis for any processing of personal data. Outscraper does not provide legal advice and makes no representation that any particular use complies with the GDPR or any other law. Questions or requests about personal data, including removal requests, can be sent to support@outscraper.com. See our Privacy Policy (https://outscraper.com/privacy-policy/), Terms of Service (https://outscraper.com/terms-of-service/) and GDPR Information (https://outscraper.com/gdpr-information/).

## Support

- Setup guide: https://mcp.outscraper.com/
- Support: https://outscraper.com/contact-us/ or support@outscraper.com
- Privacy policy: https://outscraper.com/privacy-policy/
- Terms of service: https://outscraper.com/terms-of-service/

## License

MIT
