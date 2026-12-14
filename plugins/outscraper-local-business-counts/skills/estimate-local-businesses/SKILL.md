---
name: estimate-local-businesses
description: Estimate how many local businesses match a location, category and criteria, or show a few example businesses, using the free Outscraper Business Catalog. Use when the user asks how many businesses of a type exist in a place, wants to size a local market or lead list, or asks for sample businesses matching filters.
---

# Estimate local businesses with the Outscraper Public MCP

The `outscraper-public` connector has two read-only tools. Both take a structured `filters` object. Neither needs an account.

| Tool | Use it for | Arguments |
| --- | --- | --- |
| `estimate_businesses` | How many catalog businesses match | `filters` |
| `preview_businesses` | A few example businesses | `filters`, optional `limit` from 1 to 10 (default 5) |

## Choose the tool

- A count question ("how many", "estimate", "size of the market") calls `estimate_businesses` only.
- Call `preview_businesses` only when the user asks for examples, a sample, or names. Use the limit the user asked for, capped at 10. If they asked for more than 10, say the free preview shows at most 10.
- When the user wants both a count and examples, call both tools with the **identical** `filters` object.

## Build the filters

Translate the request into filters. Never pass the user's sentence as a single value; the public tools take no free-text `query`.

- **Location:** `country_code` (ISO two-letter, such as `US`), `states` (USPS abbreviations in the US, such as `["MA"]`), `cities` (lowercase names, such as `["boston"]`), `counties`, `postal_codes` (prefixes). Always set a country when you know it. Location arrays are not paired, so for two city and state pairs run separate calls.
- **Category:** `types` with English catalog categories, such as `["dentist"]` or `["plumber"]`. Use the singular, common category name.
- **Reputation:** `rating` and `reviews` take expressions: `"4.2+"` (at least), `"100-"` (at most), `"4.0-4.8"` (range). A bare number such as `"100"` is not "exactly 100", so always use one of the three forms.
- **Status:** `business_statuses` with `operational`, `closed_temporarily`, `closed_permanently`.
- **Presence:** `has_website` and `has_phone` booleans. `has_website: false` means no website is recorded in the catalog, not proof that the business has no web presence.
- **Name:** `name` matches the start of a business name.

Rules:

1. Use only the criteria the user asked for or clearly implied. Do not add a rating, review, status or contact filter on your own. A category and a place do not imply "operational only".
2. If the place or category is too vague to give a meaningful number ("businesses near me", "shops in Springfield"), ask one short question first.
3. If you made an assumption that changes the audience (for example, Portland, Oregon rather than Maine), say so in the answer.

## Report the result

Lead with the number and say what was counted:

> **About 1,108 dentists** in Boston, MA (United States). Filters: category dentist. Source: Outscraper Business Catalog.

- Report `total_estimated` as an estimate. Show a numeric `0` as zero. Show `null` as **estimate unavailable**, never as zero.
- Say once that the count is catalog coverage and can differ from live Google Maps listings.
- For a preview, list only the fields the tool returned (such as name, category, general location, rating, review count, and whether a phone or website is listed). Say how many examples are shown and that they are a sample, not the total. `more_available` means more matches exist; it is not a count.
- Never invent a count, a business, or a field the tools did not return. Never try to reconstruct masked or omitted values.

## Stay within the public tools

The public tools do not return phone numbers, websites, emails, owner contacts, exact addresses or coordinates, and they cannot export lists, page through results, or run live scrapes. When the user asks for any of these, say plainly that this free plugin can't do it and offer what it can do (a count or a sample of up to 10). Don't call other tools or connectors as a fallback.

**No links, sign-up or account mentions unless asked.** Don't include an outscraper.com link, and don't mention an Outscraper account, paid plans or full records, in any answer: not after a count, not after a preview, and not when declining contacts, exports or live scrapes. A request for contacts or an export is not a question about how to get them. Only if the user explicitly asks where or how they can get full data, contacts or exports, say that full records need an Outscraper account at https://outscraper.com/, once.

## Errors

- If a tool rejects a filter, fix the filter once (for example the expression format or a category name) and retry. Don't repeat an unchanged invalid call.
- If the server reports a temporary error, say so and suggest trying again later. Don't present a guess as a result.
- If a search returns zero, say which filters were applied and offer to broaden one of them. Don't broaden it without asking.
