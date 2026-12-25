# Reuters API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

List a reuters.com section or author, then fetch one article. Docs: https://clair.im/docs/news-api/reuters

## Headlines: `GET /v1/reuters/search`

MCP tool: `reuters_search`. Usually 1 to 2 s.

section is a path such as world or business/finance. author is a reuters.com/authors/ slug. Send one, not both. A listing is one page, so there is no page or cursor.

| Parameter | Required | Description |
| --- | --- | --- |
| `section` | no | Path under reuters.com: `world` (default), `business`, `business/finance`, `markets`, `technology`, `sports`, … Mutually exclusive with `author`. |
| `author` | no | `reuters.com/authors/` slug. Mutually exclusive with `section`. |

Example: `GET /v1/reuters/search?section=world`

Returns: listing {title, url}, then results[]: position, article_id, title, url, summary, published_at, updated_at, section, kicker, authors[{name, url}], image, content_type, premium. total_results on author pages; next_cursor is always null.

## Articles: `GET /v1/reuters/article`

MCP tool: `reuters_article`. Usually 1 to 3 s.

url must be a reuters.com story link, usually taken from a listing.

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | yes | Article URL, usually a `url` from a search result on this API. |

Example: `GET /v1/reuters/article?url=https%3A%2F%2Fwww.reuters.com%2Fworld%2Famericas%2Ftrump-set-whirlwind-un-meetings-with-wars-iran-ukraine-agenda-2026-09-22%2F`

Returns: article: article_id, title, description, url, language, authors[{name, url}], published_at, updated_at, section, subsection, tags[], image, highlights[], paragraphs[], words_count, reading_time_minutes, access, body_truncated, related[].
