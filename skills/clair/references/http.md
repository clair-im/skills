# Calling Clair from code

In Python or JavaScript, prefer the SDK: `clair-sdk` on PyPI and npm. It has a
typed method per endpoint, pages, retries and reports costs. See
https://clair.im/docs/sdks. In other languages, or without a new dependency, use
HTTP as below.

- Origin `https://api.clair.im`. Every endpoint is a `GET` under `/v1/`.
- Header `Authorization: Bearer <key>`. Keep the key in `CLAIR_API_KEY`, on the
  server. Never ship it in a browser or a mobile app.
- OpenAPI 3.1 specs, one per API: `https://clair.im/openapi/<api>.json`, such as
  https://clair.im/openapi/google-search.json. The ids are the file names in
  [apis/](apis/).
- Docs: https://clair.im/docs. Prices: https://clair.im/pricing.

## A client that pages and retries

```python
import os
import time

import requests

API = "https://api.clair.im"
HEADERS = {"Authorization": f"Bearer {os.environ['CLAIR_API_KEY']}"}


def get(path, **params):
    """One call. Retries what is worth retrying: busy limits and 5xx."""
    for attempt in range(3):
        r = requests.get(f"{API}{path}", headers=HEADERS, params=params, timeout=150)
        if r.ok:
            return r.json()
        code = r.json().get("error") if "json" in r.headers.get("content-type", "") else None
        retry = r.status_code >= 500 or code in ("rate_limit_exceeded", "concurrency_limit_exceeded")
        if not retry or attempt == 2:
            raise RuntimeError(f"{path}: {r.status_code} {r.text[:300]}")
        time.sleep(float(r.headers.get("retry-after", 2 ** attempt)))


def pages(path, limit, **params):
    """Yields results from up to `limit` pages. Each page is one billed call."""
    cursor = None
    for _ in range(limit):
        body = get(path, **params, **({"cursor": cursor} if cursor else {}))
        yield from body["results"]
        cursor = body["next_cursor"]
        if not cursor:
            return


for review in pages("/v1/trustpilot/reviews", 2, domain="stripe.com", sort="recency"):
    print(review["rating"], review["title"], review["url"])
```

## What a response holds

- `engine`, `family` and `query` (your request, with defaults filled in).
- One item: a named object, such as `product`, `company` or `article`.
- A list: `count`, `total_results` (often `null`), `results`, `next_cursor`.

`X-Request-Cost-USD` and `X-Balance-Remaining-USD` say what a call cost and
what is left. `X-Request-ID` identifies a call when you contact support.

## Things that go wrong

- Branch on the `error` code, not on `detail`, whose text can change.
- A new filter needs a new first page: a `cursor` works only with the
  parameters it came from.
- Some calls take a while, up to two minutes for a Maps area search. Set the
  timeout past that.
- Run at most 5 calls at once, or 10 after the account's first top-up.
- Amazon product ids differ between marketplaces. Send the right `country`.
