# Trustpilot API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Public Trustpilot company profiles, review listings, company search, and categories. Docs: https://clair.im/docs/reviews-api/trustpilot

## Reviews: `GET /v1/trustpilot/reviews`

MCP tool: `trustpilot_reviews`. Usually 7 to 30 s.

Public Trustpilot profile only. Anonymous listings stop at page 10. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `domain` | yes | Public hostname, with or without `https://`. IPs and localhost are rejected. |
| `stars` | no | Star filter, 1 through 5. Accepts `5`, `1,2`, or repeated `stars=1&stars=2`. |
| `language` | no | ISO 639-1/3 code, or `all`. `.com` defaults to English unless `all` is set. |
| `sort` | no | `recency` (Trustpilot default) or `relevance`. |
| `date` | no | `last30days`, `last3months`, `last6months`, or `last12months`. |
| `verified` | no | `true` to keep verified reviews only. One of: `true`, `false`. |
| `replies` | no | `true` to keep reviews with a company reply. One of: `true`, `false`. |
| `q` | no | Keyword to search the reviews for (Trustpilot's `search=`). |
| `topic` | no | Trustpilot topic id, e.g. `customer_service`. |
| `newer_than` | no | Only reviews published at or after this date (`2026-11-01`, from midnight UTC) or time (`2026-11-01T09:00:00Z`). Paging stops once a page reaches older ones (next_cursor is null), unless sort=relevance, which is not by date. A call costs the same with it. |
| `page` | no | Page to open, 1 to 10. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/trustpilot/reviews?domain=stripe.com&page=1`

Returns: business (trust score, rating distribution, claim, contact, reply_behavior), languages[], ai_summary, similar_businesses[], then count, total_results, results[] of reviews {review_id, title, body, rating, author, country, published_at, date_of_experience, url, language, updated_at, likes_count, is_pending, is_merged, verification {is_verified, level, source, verification_source}, reviewer {reviewer_id, name, country, reviews_count, company_reviews_count, image_url, is_verified, profile_url}, reply {text, published_at, updated_at}}, and next_cursor.

## Business Search: `GET /v1/trustpilot/search`

MCP tool: `trustpilot_search`. Usually 7 to 30 s.

One Trustpilot search page per call. Search country is echoed and does not filter.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | Business name or domain fragment Trustpilot search accepts. |
| `claimed` | no | `true` to keep claimed profiles. One of: `true`, `false`. |
| `min_trust_score` | no | `3.0`, `4.0`, or `4.5`. A bare `4` becomes `4.0`. |
| `min_reviews` | no | `100`, `250`, or `500`. Other values are ignored by Trustpilot. |
| `page` | no | Page to open, 1 to 100. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/trustpilot/search?q=bank`

Returns: categories[] that match q, then count, total_results, results[] of businesses {business_id, name, domain, trust_score, reviews_count, profile_url, ...}, and next_cursor.

## Category Rankings: `GET /v1/trustpilot/categories`

MCP tool: `trustpilot_categories`. Usually 7 to 30 s.

Category country filters. Trustpilot caps the listing around 10,000 hits.

| Parameter | Required | Description |
| --- | --- | --- |
| `category` | yes | Trustpilot category id, e.g. `bank`. |
| `country` | no | ISO-2. `UK` is accepted as `GB`. |
| `sort` | no | `recommended` (default), `latest_review`, or `reviews_count`. |
| `claimed` | no | `true` to keep claimed profiles. One of: `true`, `false`. |
| `min_trust_score` | no | `3.0`, `4.0`, or `4.5`. |
| `page` | no | Page to open, 1 to 500. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/trustpilot/categories?category=bank&country=GB`

Returns: category, parent, top_level, subcategories[], siblings[] (each {category, name, parent_category, businesses_count, url}), then count, total_results, results[] of businesses, and next_cursor.
