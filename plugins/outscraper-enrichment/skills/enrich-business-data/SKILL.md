---
name: enrich-business-data
description: Look up company size, industry, revenue and founding year from company domains, check whether email addresses are valid and likely deliverable, and check phone numbers with carrier and line type, using an Outscraper account. Use when the user supplies domains, emails or phone numbers to enrich, verify or clean, or asks about Outscraper enrichment prices, balance or request results.
---

# Enrich business data with Outscraper

The `outscraper-enrichment` connector has six tools. They run on the user's Outscraper account, so the user signs in when connecting.

| Tool | Use it for | Arguments | Cost |
| --- | --- | --- | --- |
| `company_insights` | Company size, industry, revenue and founding year | `query`: list of company domains or URLs | Paid |
| `emails_validator` | Whether emails are valid and likely deliverable | `query`: list of email addresses | Paid |
| `phones_enricher` | Phone number checks, carrier name and line type | `query`: list of international phone numbers | Paid |
| `pricing_get` | Rates, free allowance and a cost estimate for one service | `service_id`, optional `quantity` | Free |
| `balance_get` | Account balance and billing link | none | Free |
| `requests_get` | Status and results of a request | `id`, optional `cursor` and `limit` (1 to 100, default 50) | Free |

## Choose the tool

- Match the tool to what the user supplied: domains go to `company_insights`, emails to `emails_validator`, phone numbers to `phones_enricher`.
- Run only the checks the user asked for. A list with both emails and phone numbers does not mean both should be checked.
- A question about price or balance calls only `pricing_get` or `balance_get`. It is not a request to run anything.

## Prepare the input

1. Use only values the user supplied or pointed to. Never guess a domain from a company name or build an email address from a person's name. If a value is missing, ask for it.
2. Remove blanks and exact duplicates before pricing, and tell the user how many you removed.
3. Write phone numbers in international format with the country code, such as `+1 628 465 2800`. If the country is unclear, ask instead of assuming one.
4. Each call takes 1 to 1,000 values in `query`. Split a longer list into batches and price the whole list first.
5. Leave out `fields` unless the user wants only certain fields and you know their exact names from an earlier result.

## Check the price before a paid run

1. Call `pricing_get` with the `service_id` (the paid tool's name) and `quantity` set to the number of values.
2. Tell the user what will run, how many values it covers and the estimated cost. Mention any free allowance the tool reports. An estimate does not reserve the allowance or guarantee the final charge.
3. Wait for a clear yes. If the user already approved a budget that covers this run, continue without asking again.
4. Call `balance_get` when the user asks about their balance or the run is large. If the balance looks too low, say so and offer a smaller batch.

Approval covers only the run you described. Ask again if the list grows, another service is added or the cost goes above what was approved.

## Read the results

1. A paid tool returns a request ID. Pass it to `requests_get`.
2. If the request is still running, check again after a short wait. Don't start the paid run again. If it stays unfinished after a few checks, give the user the ID so they can ask for it later.
3. If the result includes a cursor, pass it back as `cursor` with the same `id` until all pages are read. Reading results adds no usage charge.
4. Keep the order and indexes so each result stays matched to its input. If a result is split into marked JSON fragments, join them before parsing.

## Report the result

- Lead with the answer, such as how many emails are deliverable. For several values, use a table with one row per input.
- Report only what the tools returned. Show a missing value as **not available**, never as zero or a guess.
- Use the status the tool gives. "Likely deliverable" is not a guarantee that an email will arrive, and an unknown status is not the same as invalid.
- Describe revenue and company size as reported figures, not verified accounts.

## Stay within these tools

The connector checks and enriches data the user already has. It does not find new businesses, people, email addresses or phone numbers, and it does not scrape websites or maps. If the user asks for that, say this plugin can't do it and offer what it can do. Don't present another tool's data as a result from this connector.

## Errors

- **Sign-in needed:** ask the user to connect or reconnect the Outscraper connector. Never ask for a password or API key in the chat.
- **Invalid input:** fix the value and price the corrected run if its size changed. Don't repeat an unchanged invalid call.
- **Timeout or unclear failure on a paid tool:** don't retry automatically, because the first request may have run and been charged. If you have a request ID, check it with `requests_get`. Otherwise, tell the user and ask before running it again.
- **Not enough balance:** say so and share the billing link from `balance_get`.
