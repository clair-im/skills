# Google Ads Transparency API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

The ads an advertiser or a domain runs on Google, with format and first and last shown dates. Docs: https://clair.im/docs/search-api/google-ads-transparency

## Ads: `GET /v1/google-ads/ads`

MCP tool: `google_ads_ads`. Usually 1 to 3 s.

One page of 40 ads from the Ads Transparency Center, the newest shown first as the Center lists them. advertiser_id takes an id from Advertisers or a link to the advertiser in the Center; domain takes the site the ads lead to, and finds every advertiser that runs ads for it. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `advertiser_id` | no | An advertiser id such as `AR16735076323512287233`, from Advertisers, or a link to the advertiser in the Center. Give it, `domain`, or both. |
| `domain` | no | The site the ads lead to, such as `nike.com`; a link works too. |
| `region` | no | Ads shown in one country, ISO 3166-1 alpha-2 such as `US`. Default anywhere. |
| `format` | no | `text`, `image`, or `video`. Default all. |
| `from` | no | Ads shown on or after this day, `YYYY-MM-DD`, within the last year. Needs `to`. |
| `to` | no | Ads shown on or before this day, `YYYY-MM-DD`, today at the latest. Needs `from`. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/google-ads/ads?advertiser_id=AR16735076323512287233`

Returns: results[]: creative_id, url, advertiser_id, advertiser_name, format, first_shown_at, last_shown_at, image, width, height, preview_url. total_results and total_range are the Center's count.

## Advertisers: `GET /v1/google-ads/advertisers`

MCP tool: `google_ads_advertisers`. Usually 1 to 3 s.

Up to 50 advertisers whose verified name matches q, the ones with the most ads first, so the brand you mean comes before small advertisers with a similar name. Send an advertiser_id to Ads.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | An advertiser's name, or part of it. |

Example: `GET /v1/google-ads/advertisers?q=nike`

Returns: results[]: advertiser_id, name, country, ads_count { min, max }, url.
