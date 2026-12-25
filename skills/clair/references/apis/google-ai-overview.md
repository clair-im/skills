# Google AI Overview API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

The AI Overview of one Google search, and the sources it cites. Docs: https://clair.im/docs/ai-api/google-ai-overview

## AI Overviews: `GET /v1/google-ai-overview`

MCP tool: `google_ai_overview`. Usually 10 to 35 s.

Searches Google and reads the AI Overview above the results, the part behind Show more included. Google shows one on some searches only, so answer is null on the rest; that is a successful, billed request. Product cards are not counted as sources.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | The question, as a person would type it, up to 500 characters. |
| `country` | no | Two-letter country code the question is asked from, such as `us` or `gb`. Defaults to `us`. |

Example: `GET /v1/google-ai-overview?q=best+project+management+software+for+small+teams`

Returns: answer (or null): text, citations[] {position, title, url, domain}.
