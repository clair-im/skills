# Google AI Mode API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Google AI Mode's answer to one question, and the sources it cites. Docs: https://clair.im/docs/ai-api/google-ai-mode

## Answers: `GET /v1/google-ai-mode`

MCP tool: `google_ai_mode`. Usually 10 to 40 s.

Asks the question in Google's AI Mode tab. Product cards, a product's name linked to some page that mentions it, are not counted as sources.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | The question, as a person would type it, up to 500 characters. |
| `country` | no | Two-letter country code the question is asked from, such as `us` or `gb`. Defaults to `us`. |

Example: `GET /v1/google-ai-mode?q=best+project+management+software+for+small+teams`

Returns: answer: text, citations[] {position, title, url, domain}.
