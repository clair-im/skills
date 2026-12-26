# Google Search API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Organic google.com/search results, paginated 10 at a time. Docs: https://clair.im/docs/search-api/google-search

## Search Results: `GET /v1/google-search`

MCP tool: `google_search`. Usually 6 to 25 s.

One Google results page per request. Organic hits come with their address, source, date, and sitelinks. Page size is 10 organic results. next_cursor, sent back as cursor, opens the next 10 hits; page opens one directly. A search goes 3 pages deep, where Google stops showing results to visitors.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | Search query. Supports operators such as `site:`. |
| `language` | no | ISO 639-1 interface language. Default `en`. |
| `country` | no | ISO 3166-1 alpha-2 country the search is made from. Default `us`. |
| `when` | no | Google's time filter: `1h`, `1d`, `7d`, `1m`, or `1y` for results from the past hour, day, week, month, or year. |
| `from` | no | Start of a custom date range, `YYYY-MM-DD`. Send from, to, or both, instead of when. |
| `to` | no | End of a custom date range, `YYYY-MM-DD`. |
| `page` | no | Page to open, 1 to 3. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/google-search?q=albert+einstein&country=us&page=1`

Returns: results[]: position, title, url, source, displayed_url, date, snippet, duration, sitelinks. Also knowledge_graph (title, type, description, facts), ai_overview (text, sources) when Google's page carries one, people_also_ask[], related_searches[], local_results[] (name, rating, reviews_count, price, type, address), and videos[] (title, url, platform, channel, date, duration). Sections Google does not show are null or empty. next_cursor opens the next page.
