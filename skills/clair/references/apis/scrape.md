# Web Scraper API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Any public page as HTML, markdown or text, rendered in a browser when you ask. Docs: https://clair.im/docs/scrape-api/web-scraper

## Web Pages: `GET /v1/scrape`

MCP tool: `scrape`. Usually 1 to 5 s.

http and https URLs on public hostnames. A direct fetch first, then unblocking networks that get past bot checks, then a browser as the last resort; render=true goes straight to the browser. format=markdown or format=text returns the main content only, with absolute links; every format costs the same. country, session, wait_for, wait_ms and actions say where the page is loaded from, as whom, and what is done on it first; the last three load it in a browser, at the render rate. rendered says whether a browser loaded the page; status is the code the page answered with.

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | yes | The page, with `http://` or `https://`. Public hostnames only: IP addresses, localhost, custom ports, and URLs with a username or password are rejected. |
| `render` | no | `true` to load the page in a browser first, for content built in JavaScript. Billed at the render rate. Default `false`. |
| `format` | no | `html` (default) for the whole page, `markdown` for its main content as markdown, or `text` for its main content as plain text. Markdown and text leave out scripts, styles, menus, headers and footers, and make links absolute. Same price for each. |
| `include_links` | no | `true` to also return `page.links[]`, the deduplicated absolute HTTP(S) links found on the page (up to 500). Default `false`. |
| `max_chars` | no | Cap the returned content length (`200` to `500000` characters) at a paragraph or word boundary so AI agents stay inside their context budget. Sets `page.truncated: true` when shortened. |
| `country` | no | Load the page from an IP in this country, a two-letter code such as `de`. Same price. Left out, the page is loaded from the United States. |
| `session` | no | A name of your choosing, such as `cart-1` (up to 64 letters, digits, `-` and `_`). Calls with the same name load their pages as one visitor: the same IP, with the cookies the sites set so far, with or without a browser. Kept for 10 minutes after its last page. Its country is set by its first call. |
| `wait_for` | no | Read the page once an element is on it, given as a CSS selector such as `#results`; waits up to 10 seconds. Loads the page in a browser, at the render rate. |
| `wait_ms` | no | Wait this long before the page is read, `100` to `10000` milliseconds. Loads the page in a browser, at the render rate. |
| `actions` | no | Steps to do on the page before it is read: a JSON list of up to 20, URL-encoded, such as `[{"type":"click","selector":"#load-more"}]`. Types: `click` {selector}, `fill` {selector, value}, `select` {selector, value}, `press` {key: Enter, Tab, Escape, an arrow, PageUp, PageDown, Home or End}, `scroll` {to: bottom or top, or selector}, `wait` {ms}, `wait_for` {selector}. After each step the page gets time to answer. Password fields are never filled. Loads the page in a browser, at the render rate. |

Example: `GET /v1/scrape?url=https%3A%2F%2Fnews.ycombinator.com%2F`

Returns: query {url as asked, render, format, and the options you sent}, then page: final_url (after redirects), status (the page’s HTTP status), rendered (true when a browser loaded it), title, metadata, and one of html, markdown or text (plus links when include_links=true and truncated when shortened by max_chars).
