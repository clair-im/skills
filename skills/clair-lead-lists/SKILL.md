---
name: clair-lead-lists
description: Build a list of local businesses or companies with phone numbers, websites, emails and ratings, using Clair. Use when the user asks for leads, prospects, a business list for an area, or contact details for a set of companies.
---

# Lead lists

Needs Clair's MCP tools, or `CLAIR_API_KEY` for `https://api.clair.im`. A tool's
name is the path below without `/v1/`, with `/` and `-` as `_`.

## Settle first

What kind of business, which area, how many, and which fields. Ask only for
what is missing. If the user wants emails, say that Clair returns the ones a
business publishes on its website, so some rows will have none.

## Choose the call

| The user wants | Call | Notes |
| --- | --- | --- |
| Up to 20 businesses with emails | `/v1/google-maps/contacts` with `q` and `location` | Reads each website for you |
| Up to 120 with phone and website | `/v1/google-maps/search` with `q` ("dentists in Denver") and `places` | One call, no paging |
| Everything in a dense area | `/v1/google-maps/area` with `q`, `latitude`, `longitude`, `radius_km` | Billed per map tile, up to 21. Put only the category in `q` |
| Emails for companies already listed | `/v1/contacts` with `domain` | One call each |

For 40 dentists with emails, one Maps search and 40 `contacts` calls cost several
times the search alone. Say so before starting, and offer phone and website
only.

## Clean the list

1. Drop duplicates by `place_id`, then by website domain. Keep one row per
   branch only if the user wants branches.
2. Drop results with `sponsored: true` when they do not match the request.
3. Prefer an email with `domain_match: true` (from `/v1/contacts`) to a
   free-mail address.
4. Leave a missing value empty. Never build an email from a name and a domain.

## Deliver

A table or CSV with name, category, phone, email, website, address, rating,
review count and the Maps `url`. State the search used, how many were found,
and how many lack an email. If the list is shorter than asked, say why (Google
lists at most 120 places per search) and suggest nearby areas.

The user is responsible for contacting people lawfully. If they plan bulk
email, mention that consent rules may apply where the businesses are.
