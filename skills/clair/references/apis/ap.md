# Associated Press API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

AP section hubs, topic hubs, or site search, then one article. Docs: https://clair.im/docs/news-api/ap

## Headlines: `GET /v1/ap/search`

MCP tool: `ap_search`. Usually 1 to 2 s.

Pass q, section, or topic, not several. Search pages with page (1 to 20) or cursor. A section or topic hub is one page, so it takes neither. Listing authors[] is empty. Search cards carry a summary; section and topic cards rarely do.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | no | Site search. Omit for a section or topic hub. Do not send `section` or `topic` with `q`. |
| `section` | no | `world-news` (default), `us-news`, `politics`, `business`, `technology`, `science`, `health`, `sports`, `entertainment`, `oddities`, `lifestyle`, `climate-and-environment`, or `religion`. |
| `topic` | no | `apnews.com/hub/` slug. Mutually exclusive with `section` and `q`. |
| `sort` | no | With `q`: `relevance`, `newest`, or `oldest`. |
| `page` | no | With `q` only; a section or topic hub is one page. Page to open, 1 to 20. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | With `q` only; a section or topic hub is one page. `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/ap/search?q=hurricane&sort=newest&page=1`

Returns: listing {title, url}, then results[]: position, article_id, title, url, summary, published_at, authors[] empty, image, content_type, premium false. total_results counts search hits; next_cursor opens the next search page.

## Articles: `GET /v1/ap/article`

MCP tool: `ap_article`. Usually 1 to 5 s.

url must be an https://apnews.com/article/ link. Authors and tags live on this page.

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | yes | Article URL, usually a `url` from a search result on this API. |

Example: `GET /v1/ap/article?url=https%3A%2F%2Fapnews.com%2Farticle%2Fhurricane-polo-mexico-nolo-hawaii-a036e08f59c3f3842aaba2ee69bd9d37`

Returns: article: article_id, title, description, url, language, authors[{name, url}], published_at, updated_at, section, tags[], image, highlights[] empty, paragraphs[], words_count, reading_time_minutes, access free, body_truncated, related[].
