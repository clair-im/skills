# Screenshot API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Capture any public webpage as a PNG, JPEG, or PDF in a real Chromium browser. Docs: https://clair.im/docs/scrape-api/screenshot

## Page Screenshot & PDF: `GET /v1/screenshot`

MCP tool: `screenshot`. Usually 3 to 9 s.

Opens the page in headless Chromium with images, stylesheets, and web fonts enabled while blocking third-party ad and analytics trackers. Returns the capture as base64 alongside final_url, HTTP status, title, dimensions, and byte size. When called through Clair's remote MCP server, PNG and JPEG captures are returned directly as MCP image content blocks.

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | yes | The page to capture, with `http://` or `https://`. Public hostnames only. |
| `format` | no | Output format: `png` (default), `jpeg`, or `pdf`. |
| `width` | no | Viewport width in pixels (`320` to `1920`). Default `1280`. |
| `height` | no | Viewport height in pixels (`320` to `1440`). Default `800`. |
| `full_page` | no | `true` to capture the full scrollable page height (for `png` and `jpeg`). Default `false`. |
| `dark_mode` | no | `true` to emulate `prefers-color-scheme: dark`. Default `false`. |
| `delay_ms` | no | Extra milliseconds to wait after load before capturing (`0` to `5000`). Default `0`. |

Example: `GET /v1/screenshot?url=https%3A%2F%2Flinear.app%2F`

Returns: query {url, format, width, height, full_page, dark_mode, delay_ms}, then capture {final_url, status, title, format, content_type, width, height, bytes, data_base64}.
