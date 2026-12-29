---
name: enrich-business-data
description: Enrich a list of company domains with size, industry, revenue and founding year, and validate the emails and phone numbers in it, using Outscraper. Also use for a single domain, email or phone check.
---

# Enrich a company list with Outscraper

Take a list the user already has, add company details for each domain, check the emails and phone numbers in it, and return the same list with the results added.

The `outscraper-enrichment` connector has six tools. They run on the user's Outscraper account.

| Tool | Use it for | Arguments | Cost |
| --- | --- | --- | --- |
| `company_insights` | Company size, industry, revenue, founding year | `query`: company domains or website addresses | Paid |
| `emails_validator` | Whether emails are valid and likely deliverable | `query`: email addresses | Paid |
| `phones_enricher` | Carrier name and line type of phone numbers | `query`: international phone numbers | Paid |
| `pricing_get` | Rates, free allowance and cost estimate for one service | `service_id` (a paid tool's name), optional `quantity` | Free |
| `balance_get` | Account balance and billing page | none | Free |
| `requests_get` | Status and results of a request | `id`, optional `cursor`, `limit` (1 to 100, default 50) | Free |

If these tools are missing, ask the user to connect Business Enrichment by Outscraper and sign in. Never ask for sign-in details in the chat.

## 1. Decide which checks to run

- "Enrich this list" or "clean this list" covers every type of value in it: domains, emails and phone numbers. Offer the checks together in one quote, so the user can drop any of them.
- If the user names specific checks, run only those. "Check these emails" does not include the domains or phone numbers beside them.
- A question about price or balance calls only `pricing_get` or `balance_get`.

## 2. Prepare the list

1. Read the pasted text, table or file, and find the domain, email and phone columns. A row can have several values or none. Give each row a number, so results can be put back in the right place.
2. Use only values the user supplied. Never guess a domain from a company name or an email from a person's name. If a row has a work email but no domain, you may offer to use the email's domain. Don't offer this for personal mail providers such as Gmail or Outlook.
3. Clean the values:
   - **Domains:** trim spaces and lowercase. If a value is a full website address, send only its domain, without the part before the domain, a leading "www" or the page path. Two addresses with the same domain are one company. Keep other subdomains as given.
   - **Emails:** trim spaces and remove any mail prefix in front of the address. Set aside values that are clearly not an email address, such as one with no `@`, and list them as **not checked: badly formed**.
   - **Phones:** write them in international format, such as `+1 281 236 8208`. Use a country column or the user's own words for the country code. If the country is unclear, ask once for the whole list. Don't assume one.
4. Send each distinct value once, even if several rows share it. Copy its result to all of those rows.

## 3. Quote once, then wait

1. Call `pricing_get` for each check, with `quantity` set to the number of distinct values across all batches.
2. Show one short quote, with a line for each check and a total:

   > | Check | Values | Estimated cost |
   > | --- | --- | --- |
   > | Company details | 48 domains | (from `pricing_get`) |
   > | Email check | 61 emails | (from `pricing_get`) |
   > | Phone check | 40 numbers | (from `pricing_get`) |
   >
   > I removed 5 duplicates and set aside 2 badly formed emails. Shall I run all three?

3. Take prices and free allowances only from the tool, never from memory. Say that the total is an estimate and the final charge can differ.
4. Wait for a clear yes. If the user already approved a budget that covers the total, go ahead without asking again.
5. Call `balance_get` if the user asks, or if the run is large. If the balance looks too low, say so and offer a smaller run.

Approval covers only what you quoted. Ask again if the list grows, a check is added, or the cost goes above what was approved. For a list of several hundred rows or more, offer to run about 10 rows first.

## 4. Run the checks

1. Call each approved tool with its values in `query`. One call takes 1 to 1,000 values, so split longer lists into batches. Leave out `fields`.
2. Note the request ID that each call returns, along with the check and batch it belongs to.
3. Read each ID with `requests_get`. If it is still pending, wait briefly and check again. Requests often take 1 to 3 minutes. Never submit a paid call again because its results are slow.
4. If a request is still pending after a few checks, give the user its ID and share the results that are ready. Tell them to come back soon, because Outscraper's API documentation says results are kept for 4 hours after a request completes.
5. If a result includes a cursor, pass it back as `cursor` with the same `id` until every page is read. Join marked JSON fragments before parsing.

## 5. Put the results back in the list

Match each result to its input by its index, and confirm with the returned `query` value. The returned value may be formatted differently, such as a phone number without `+` or spaces. Keep the user's original rows, order and columns, and add these:

| Check | Columns to add | How to read them |
| --- | --- | --- |
| Company | Employees, Revenue, Industry, Founded | Reported figures, not audited accounts |
| Email | Email status, Reason | See the statuses below |
| Phone | Carrier, Line type | A returned carrier does not prove that the number is in service or belongs to the company |

Email statuses:

- `RECEIVING`: can accept mail. This is not a guarantee that a message will arrive. If the reason is `Catch All`, the domain accepts mail for any address, so this mailbox may not exist. Report it as **accepts all mail, mailbox not confirmed**, and count it separately.
- `INVALID`: cannot be delivered to.
- `BLACKLISTED`: flagged for spam or abuse.
- `UNKNOWN`: could not be confirmed. This is not the same as invalid.

Show any other status as returned.

- A field with no value is often left out of the result. Write **not available** for it, never zero or a guess. If a company result has nothing but the `query` value, write **not found**.
- Read the carrier and the line type separately, because one can be missing. If there is no carrier name, or only a placeholder such as `See available results` or `MULTIPLE OCN LISTING`, write **no carrier found**. The tool gives no valid or invalid result for phone numbers, so never call a number valid or invalid.
- Company figures come from publicly available data, so they can be missing, rough or out of date, especially for private or very large companies. Say this once when you report them. Very round figures, such as 10,000 employees or 1,000,000,000 in revenue, may be estimates or size ranges, so don't present them as exact. Report them as returned, and point out any that look implausible together, such as 5,000 employees with 1,000,000 in revenue. The result gives no currency for revenue, so don't add one.
- If the result has other company fields, such as an address or social pages, add them only if the user asks.
- If a company name in the result clearly differs from the one in the user's row, flag the row. Don't overwrite the user's data.

## 6. Report

Lead with the outcome in one or two sentences, using counts from the results, such as how many companies were found and how many emails can receive mail. Then give the list:

- Up to about 25 rows: a table in the chat.
- Longer lists, or when the user supplied a file: a CSV or spreadsheet with all rows, if you can create files. Show the rows that need attention in the chat.

Finish with the rows that need attention: companies not found, emails that are `INVALID`, `BLACKLISTED`, `UNKNOWN` or `Catch All`, figures that look implausible, and values that were not checked. Don't delete any rows unless the user asks.

## What this connector can't do

It works on values the user already has. It does not find new companies, people, email addresses or phone numbers, and it does not scrape websites or maps. If the user asks for that, say so and offer what it can do. Never present another tool's data as a result from this connector.

## Errors

- **Sign-in needed:** ask the user to reconnect the connector.
- **Invalid input:** fix the value, and quote again if the number of values changed. Don't repeat an unchanged call.
- **Timeout or unclear failure on a paid tool:** don't retry automatically, because the first call may have run and been charged. If you have its request ID, check that. If not, tell the user and ask before running it again.
- **One check fails:** report the checks that worked, and say which one didn't.
- **Not enough balance:** say so and share the billing page from `balance_get`.
