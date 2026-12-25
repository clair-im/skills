# Amazon API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Amazon search, product details, reviews, offers, sellers, and best sellers. Docs: https://clair.im/docs/products-api/amazon

## Products: `GET /v1/amazon/search`

MCP tool: `amazon_search`. Usually 1 to 5 s.

q maps to Amazon's k parameter. category_id limits results to one browse node; seller_id to one seller's listings, as on their storefront. Price, brand, Prime, rating, condition, and deal filters map to Amazon's own search refinements. Sponsored cards are kept and flagged with sponsored: true.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | no | Product keyword. Required unless `category_id` or `seller_id` is set. |
| `category_id` | no | Numeric browse node, e.g. `12879431`, from `GET /v1/amazon/categories` or a best-seller page. |
| `seller_id` | no | Only this seller's listings, e.g. `AWZI6BA70DZZD`, from `offers[].seller.seller_id` or a product's `sold_by`. Sponsored cards are dropped. |
| `sort_by` | no | `relevance` (default), `price_low_to_high`, `price_high_to_low`, `reviews`, `newest`, or `best_sellers`. |
| `min_price` | no | Lowest price, in the marketplace currency. |
| `max_price` | no | Highest price, in the marketplace currency. |
| `brand` | no | Brand name, e.g. `Logitech`. No commas. |
| `prime` | no | `true` for Prime-eligible items only. Amazon US only; other countries return 400. One of: `true`, `false`. |
| `min_rating` | no | `4` for Amazon's 4 Stars & Up filter. |
| `condition` | no | `new`, `used`, or `renewed`. A condition the marketplace does not offer returns 400. |
| `deals` | no | `coupons`, `todays_deals`, or `all_discounts`. |
| `page` | no | Page to open, 1 to 10. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |
| `country` | no | Marketplace: `us` (default), `gb`, `ca`, `au`, `in`, `de`, `es`, `nl`, `be`, or `jp`. Sets the Amazon domain, currency, and request location. |
| `zip_code` | no | Delivery postal code in that country, e.g. `10001`. Prices, stock, delivery dates, and the buy-box seller follow it. A call with it is billed at the endpoint's delivery-postcode rate. |

Example: `GET /v1/amazon/search?q=wireless+mouse&prime=true&page=1`

Returns: count, results[], next_cursor. results[]: position, asin, title, url, price_text, price, currency, original_price, rating, ratings_count, badge, sales_volume, image_url, sponsored, is_prime (Amazon US; null elsewhere), delivery, coupon{text, price_text, price}, other_offers{min_price_text, min_price, offers_count}. next_cursor opens the next page.

## Product Details: `GET /v1/amazon/product`

MCP tool: `amazon_product`. Usually 2 to 5 s.

Price, availability, monthly sales, Amazon's review summary with the aspects reviews mention, gallery, bullets, description, breadcrumb categories, best-sellers rank, specification tables, identifiers, variants, and book formats from one product page.

| Parameter | Required | Description |
| --- | --- | --- |
| `asin` | yes | 10-character Amazon ASIN. |
| `country` | no | Marketplace: `us` (default), `gb`, `ca`, `au`, `in`, `de`, `es`, `nl`, `be`, or `jp`. Sets the Amazon domain, currency, and request location. |
| `zip_code` | no | Delivery postal code in that country, e.g. `10001`. Prices, stock, delivery dates, and the buy-box seller follow it. A call with it is billed at the endpoint's delivery-postcode rate. |

Example: `GET /v1/amazon/product?asin=B0CF3VGQFL`

Returns: product has asin, title, brand, authors, price, currency, original_price, availability, sold_by, ships_from, delivery, delivery_location, rating, ratings_count, rating_distribution, sales_volume, customers_say, images, bullets, description, categories, best_sellers_rank, specifications, identifiers (ISBN, UPC, model number), variants, and formats. sold_by is {seller_id, name}. customers_say is {summary, aspects[] {name, sentiment, mentions, positive_mentions, negative_mentions, summary}}. Fields Amazon does not show are null or empty.

## Reviews: `GET /v1/amazon/reviews`

MCP tool: `amazon_reviews`. Usually 2 to 4 s.

Reads the reviews a product page shows, up to about 13. country=us is not supported: it returns 400 without a charge. The other nine marketplaces work. The product page shows only its top reviews, so there is no page parameter.

| Parameter | Required | Description |
| --- | --- | --- |
| `asin` | yes | 10-character Amazon ASIN. |
| `country` | yes | Marketplace: `gb`, `ca`, `au`, `in`, `de`, `es`, `nl`, `be`, or `jp`. `us` is not supported. |
| `zip_code` | no | Delivery postal code in that country, e.g. `10001`. Prices, stock, delivery dates, and the buy-box seller follow it. A call with it is billed at the endpoint's delivery-postcode rate. |

Example: `GET /v1/amazon/reviews?asin=B0CF3VGQFL&country=ca`

Returns: product {asin, title, rating, ratings_count, rating_distribution}, then count, results[], next_cursor (null). results[]: review_id, title, body, rating, author, date, country, verified_purchase, variant, helpful_votes_count, url.

## Offers: `GET /v1/amazon/offers`

MCP tool: `amazon_offers`. Usually 2 to 4 s.

Reads Amazon's all-offers panel: condition, price, delivery, ships-from, and the seller with their rating.

| Parameter | Required | Description |
| --- | --- | --- |
| `asin` | yes | 10-character Amazon ASIN. |
| `country` | no | Marketplace: `us` (default), `gb`, `ca`, `au`, `in`, `de`, `es`, `nl`, `be`, or `jp`. Sets the Amazon domain, currency, and request location. |
| `zip_code` | no | Delivery postal code in that country, e.g. `10001`. Prices, stock, delivery dates, and the buy-box seller follow it. A call with it is billed at the endpoint's delivery-postcode rate. |

Example: `GET /v1/amazon/offers?asin=1098145356`

Returns: product {asin, title, rating, ratings_count, url}, then count, results[], next_cursor (null). results[]: position, condition, price, original_price, delivery, ships_from, seller {seller_id, name, rating, ratings_count, positive_percent}. Empty when Amazon lists no offers.

## GTIN Lookup: `GET /v1/amazon/lookup`

MCP tool: `amazon_lookup`. Usually 2 to 4 s.

Searches amazon.com for the barcode and returns the matching product cards.

| Parameter | Required | Description |
| --- | --- | --- |
| `gtin` | yes | UPC (12), EAN (13), GTIN-8, GTIN-14, or ISBN-10. |
| `country` | no | Marketplace: `us` (default), `gb`, `ca`, `au`, `in`, `de`, `es`, `nl`, `be`, or `jp`. Sets the Amazon domain, currency, and request location. |
| `zip_code` | no | Delivery postal code in that country, e.g. `10001`. Prices, stock, delivery dates, and the buy-box seller follow it. A call with it is billed at the endpoint's delivery-postcode rate. |

Example: `GET /v1/amazon/lookup?gtin=9781098145354`

Returns: count, results[] (product cards in the same shape as search), next_cursor (null).

## Seller Profiles: `GET /v1/amazon/seller`

MCP tool: `amazon_seller`. Usually 1 to 3 s.

Reads the seller's page. seller_id comes from GET /v1/amazon/offers.

| Parameter | Required | Description |
| --- | --- | --- |
| `seller_id` | yes | Amazon seller id, e.g. `A245R8VFMDKNT1`, from an offer's `seller.seller_id`. |
| `country` | no | Marketplace: `us` (default), `gb`, `ca`, `au`, `in`, `de`, `es`, `nl`, `be`, or `jp`. Sets the Amazon domain, currency, and request location. |
| `zip_code` | no | Delivery postal code in that country, e.g. `10001`. Prices, stock, delivery dates, and the buy-box seller follow it. A call with it is billed at the endpoint's delivery-postcode rate. |

Example: `GET /v1/amazon/seller?seller_id=AWZI6BA70DZZD`

Returns: seller has seller_id, name, logo_url, rating, ratings_count, positive_percent, ratings for 30 days, 90 days, 12 months and lifetime, rating_distribution, business_name, business_address, about, and feedback[].

## Best Sellers: `GET /v1/amazon/bestsellers`

MCP tool: `amazon_bestsellers`. Usually 1 to 3 s.

Reads one Best Sellers page: 30 ranked products per page, 2 pages per category, plus its subcategories.

| Parameter | Required | Description |
| --- | --- | --- |
| `category` | yes | Best-seller slug, e.g. `electronics` or `books`. |
| `node_id` | no | Subcategory node from `subcategories[]`. |
| `page` | no | Amazon ranks 30 a page, 60 in all. Page to open, 1 to 2. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | Amazon ranks 30 a page, 60 in all. `next_cursor` from the previous response. Send it with the same other parameters. |
| `country` | no | Marketplace: `us` (default), `gb`, `ca`, `au`, `in`, `de`, `es`, `nl`, `be`, or `jp`. Sets the Amazon domain, currency, and request location. |
| `zip_code` | no | Accepted and ignored: best-seller lists are read without a delivery postcode, at the usual rate. |

Example: `GET /v1/amazon/bestsellers?category=electronics&page=1`

Returns: category {name, category, node_id}, subcategories[] {name, category, node_id}, then count, results[], next_cursor. results[]: rank, asin, title, url, price, rating, ratings_count, image_url.

## Categories: `GET /v1/amazon/categories`

MCP tool: `amazon_categories`. Usually 1 to 3 s.

Without parameters, lists top-level departments. With category and node_id, lists that node's children.

| Parameter | Required | Description |
| --- | --- | --- |
| `category` | no | Department slug. Omit for the top level. |
| `node_id` | no | Subcategory node. Needs `category`. |
| `country` | no | Marketplace: `us` (default), `gb`, `ca`, `au`, `in`, `de`, `es`, `nl`, `be`, or `jp`. Sets the Amazon domain, currency, and request location. |
| `zip_code` | no | Accepted and ignored: best-seller lists are read without a delivery postcode, at the usual rate. |

Example: `GET /v1/amazon/categories?`

Returns: parent {name, category, node_id}, then count, results[] {name, category, node_id}, next_cursor (null).
