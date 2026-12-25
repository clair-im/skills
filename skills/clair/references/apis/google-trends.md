# Google Trends API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Search interest over time, by region, and related queries for up to five keywords. Docs: https://clair.im/docs/search-api/google-trends

## Trends Reports: `GET /v1/google-trends`

MCP tool: `google_trends`. Usually 3 to 10 s.

One Trends report per request, as the explore page draws it. Several keywords are compared on one scale, as Trends compares them. Values are relative (0 to 100), not search volumes.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | One to five keywords, separated by commas, each 100 characters at most. |
| `geo` | no | ISO 3166 country (`US`) or region (`US-CA`). Default worldwide. |
| `date` | no | `now 1-H`, `now 4-H`, `now 1-d`, `now 7-d`, `today 1-m`, `today 3-m`, `today 12-m`, `today 5-y`, `all`, or two dates such as `2024-01-01 2024-12-31` (from 2004). Default `today 12-m`. |
| `search_type` | no | `web`, `images`, `news`, `shopping`, or `youtube`. Default `web`. |
| `category` | no | A Trends category id, the `cat` in a trends.google.com explore link, such as `71` (Food & Drink) or `18` (Shopping). Interest is then counted within that category, which tells apart meanings of one word (apple the fruit, Apple the company). Default: every category. |

Example: `GET /v1/google-trends?q=coffee&geo=US`

Returns: interest_over_time (timeline[] of { time, label, partial, values[] }, and averages[] in fixed-range comparisons), interest_by_region (resolution, regions[] of { geo_code, name, values[] }), and related_queries[] ({ keyword, top[], rising[] }). Values are 0 to 100 relative interest. interest_over_time is null when Trends has too little data.
