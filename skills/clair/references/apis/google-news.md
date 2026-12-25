# Google News API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Live headlines from news.google.com, with publisher URLs, topics, and clusters. Docs: https://clair.im/docs/news-api/google-news

## Articles: `GET /v1/google-news`

MCP tool: `google_news`. Usually 4 to 19 s.

A listing is one page. Keyword search reads up to 10 pages of about 10 results: next_cursor, sent back as cursor, opens the next one. Results carry the publisher url and google_url.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | no | Search query, run on Google Search's News tab. Omit for home, `topic`, or token listings. |
| `when` | no | With `q`: `1h`, `1d`, `7d`, or `1y`. |
| `topic` | no | `HEADLINES`, `WORLD`, `NATION`, `BUSINESS`, `TECHNOLOGY`, `ENTERTAINMENT`, `SPORTS`, `SCIENCE`, or `HEALTH`. |
| `topic_token` | no | Google News `/topics/<token>` from the listing. |
| `section_token` | no | Needs `topic_token` or `publication_token`. |
| `story_token` | no | Full Coverage cluster from `results[].story.story_token`. |
| `publication_token` | no | Publisher page from `results[].source.publication_token`. |
| `location` | no | Geo section slug, e.g. `New York`. |
| `language` | no | ISO 639-1. Default `en`. Edition language. |
| `country` | no | ISO 3166-1 alpha-2. Default `us`. Edition country. |
| `page` | no | With `q` only, about 10 results a page; a listing is one page. Page to open, 1 to 10. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | With `q` only, about 10 results a page; a listing is one page. `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/google-news?topic=WORLD&country=nz`

Returns: title, sections[], related_topics[], results[] with position, title, url, google_url, source {name, domain, icon, publication_token}, published_at, image_url, authors, story, related[]. next_cursor is the next search page, else null. Search results carry the story title, and the publisher icon once the link resolves, but no image, authors, or tokens: Google's News tab does not print them.
