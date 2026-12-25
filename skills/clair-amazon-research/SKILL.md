---
name: clair-amazon-research
description: Research Amazon products, prices, sellers, reviews and best sellers with Clair. Use for product comparisons, price or minimum-advertised-price checks, category research, finding a product's ASIN from a barcode, and learning what buyers complain about.
---

# Amazon research

Needs Clair's MCP tools, or `CLAIR_API_KEY` for `https://api.clair.im`. A tool's
name is the path below without `/v1/`, with `/` and `-` as `_`.

## Set the marketplace first

Every call takes a `country`. The same product can have another id, price and
seller in each, so never mix marketplaces in one comparison. Send `zip_code`
when delivery or local price matters, and only then: it costs more.

## Choose the call

| The user wants | Call |
| --- | --- |
| Products for a keyword, filtered | `/v1/amazon/search` with `q`, `min_price`, `max_price`, `min_rating`, `brand`, `sort_by` |
| Everything about one product | `/v1/amazon/product` with `asin` |
| Who sells it and for how much | `/v1/amazon/offers` with `asin` |
| The product behind a UPC, EAN or ISBN | `/v1/amazon/lookup` with `gtin` |
| What leads a category | `/v1/amazon/categories` to find it, then `/v1/amazon/bestsellers` |
| Who a seller is | `/v1/amazon/seller` with `seller_id` |
| Review text | `/v1/amazon/reviews` with `asin` and `country` |

An ASIN is the 10 characters after `/dp/` in a product link.

**Reviews on amazon.com:** the reviews endpoint covers the other marketplaces,
not the US one. For a US product, use the `customers_say` summary and
`rating_distribution` from `/v1/amazon/product`, and say that is what you used.

## Do not get fooled

- `price` is the offer Amazon features. `/v1/amazon/offers` can hold a lower
  one: check `condition`, since a used copy is not a price cut.
- `original_price` is the struck-through price Amazon shows, not proof of what
  it sold for before.
- Search mixes in ads. Drop `sponsored: true` when judging rank.
- Compare a rating together with its `ratings_count`: 4.9 from 12 people is not
  better than 4.6 from 20,000.
- One reading is not a trend. For price history, offer to run the same call on
  a schedule and store the results.

## Deliver

A table with title, price and currency, rating with count, seller, and link,
then a recommendation tied to what the user said matters. Name the marketplace
and the date.
