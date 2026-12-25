# Bloomberg API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Section rails or site search on bloomberg.com, then one article. Docs: https://clair.im/docs/news-api/bloomberg

## Headlines: `GET /v1/bloomberg/search`

MCP tool: `bloomberg_search`. Usually 1 to 2 s.

Omit q for a section rail (latest by default). With q, page is 1 to 50. Either way, next_cursor sent back as cursor opens the next page. Search hits may have premium: null.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | no | Site search. Omit for a section rail. Send `q` or `section`, not both. |
| `section` | no | `latest` (default), `markets`, `economics`, `technology`, `politics`, `industries`, `finance`, `wealth`, `pursuits`, `green`, `crypto`, `ai`, `opinion`, `businessweek`, `deals`, or `citylab`. |
| `sort` | no | With `q`: `relevance`, `newest`, or `oldest`. |
| `type` | no | With `q`: `article`, `video`, `audio`, `graphics`, or `businessweek`. |
| `time` | no | With `q`: `1d`, `1w`, or `1m`. |
| `page` | no | With `q`: page to open, 1 to 50. Default 1. A section rail pages by `cursor` only. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response, to open the next page of a search or a section rail. |

Example: `GET /v1/bloomberg/search?section=latest`

Returns: listing {title, url}, then results[]: position, article_id, title, url, summary, published_at, section, kicker, authors[], image, content_type, premium. total_results counts search hits; next_cursor opens the next page.

## Articles: `GET /v1/bloomberg/article`

MCP tool: `bloomberg_article`. Usually 1 to 3 s.

url must be a bloomberg.com /news/articles/ link. Metered stories return public paragraphs and body_truncated true.

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | yes | Article URL, usually a `url` from a search result on this API. |

Example: `GET /v1/bloomberg/article?url=https%3A%2F%2Fwww.bloomberg.com%2Fnews%2Farticles%2F2026-09-22%2Fapollo-caps-private-credit-fund-again-after-14-7-look-to-exit`

Returns: article: article_id, title, description, url, language, authors[{name, url}], published_at, updated_at, section, subsection, tags[], image, highlights[], paragraphs[], words_count, reading_time_minutes, access, body_truncated, related[].
