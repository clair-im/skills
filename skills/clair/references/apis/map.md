# Site Map API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Discover every URL on a website from robots.txt, sitemaps, llms.txt, and links. Docs: https://clair.im/docs/scrape-api/site-map

## Site URLs: `GET /v1/map`

MCP tool: `map`. Usually 1 to 4 s.

Fetches robots.txt, follows sitemap indexes (up to 8 XML sitemaps), reads llms.txt, and extracts links from the starting page—all over plain HTTP with zero browser overhead. Static assets (images, CSS, JS, fonts) are filtered out automatically. Use search to narrow the list to docs, pricing, or product pages before calling /v1/scrape.

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | yes | The website domain or starting URL, such as `https://example.com` or `example.com`. Public hostnames only. |
| `search` | no | Case-insensitive keyword filter applied to discovered URLs (space-separated tokens must all appear in the URL). |
| `max_urls` | no | Maximum number of URLs to return (`1` to `1000`). Default `200`. |
| `include_subdomains` | no | `true` to keep URLs on subdomains of the target domain (e.g. `docs.example.com`). Default `false`. |

Example: `GET /v1/map?url=https%3A%2F%2Fclair.im%2F`

Returns: query, sources_checked {robots_txt, sitemaps, llms_txt, html}, count, total_results, results[] {url, source, lastmod}, next_cursor (always null).
