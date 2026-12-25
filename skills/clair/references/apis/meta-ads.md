# Meta Ad Library API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Ads in Meta's Ad Library by keyword or by Page, in any country, with their copy, media, platforms, and run dates. Docs: https://clair.im/docs/ads-api/meta-ad-library

## Ads: `GET /v1/facebook/ads`

MCP tool: `facebook_ads`. Usually 5 to 14 s.

Searches the Ad Library as its website does: query by keyword, page_id for one Page's ads (Facebook Pages returns a Page's page_id), or both. Each request returns about fifty ads; send next_cursor back as cursor for the next fifty. total_results is the Library's own count, which stops at 50,000 (50001 means more). Ads run on Facebook, Instagram, Messenger, Threads, and the Audience Network alike. ad_type=political searches political and issue ads, which carry who paid for them, spend, impressions, and reach; from and to keep the ads that ran in a date window.

| Parameter | Required | Description |
| --- | --- | --- |
| `query` | no | Keywords, as typed in the Library's search box. Give query, page_id, or both. |
| `page_id` | no | A Page's numeric id, such as `20409006880`, for that Page's ads only. Facebook Pages returns it as page.page_id. |
| `country` | no | Where the ads ran: an ISO 3166-1 alpha-2 code such as `US` or `GB`, or `ALL`. Default `US`. |
| `active_status` | no | `active` (default), `inactive`, or `all`. |
| `media_type` | no | `all` (default), `image`, `video`, `meme`, or `none`. |
| `ad_type` | no | `all` (default), or `political` for political and issue ads, which carry paid_for_by, spend, impressions, and reach. |
| `exact_phrase` | no | `true` to match query as an exact phrase. Default `false`, any of its words. Needs query. |
| `from` | no | Keep ads that ran on or after this day, `YYYY-MM-DD`, whenever they started. |
| `to` | no | Keep ads that ran on or before this day, `YYYY-MM-DD`. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. It grows as you page: a search goes about 800 ads deep. |

Example: `GET /v1/facebook/ads?query=nike`

Returns: count, total_results, results[] {position, ad_archive_id, url, active, started_at, ended_at, platforms[], format, versions_count, page {page_id, name, url, avatar, likes_count, categories[]}, title, body, caption, link_url, link_description, cta_text, cta_type, images[], videos[] {video_url, preview_image}, cards[] {title, body, link_url, cta_text, image, video_url}, categories[], paid_for_by, spend {text, lower, upper, currency}, impressions {text, lower, upper}, reach {text, lower, upper}}, next_cursor.
