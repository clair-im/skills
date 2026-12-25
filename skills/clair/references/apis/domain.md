# Domain Intelligence API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

DNS, email/hosting providers, RDAP registration, tech stack, and llms.txt for any domain. Docs: https://clair.im/docs/contacts-api/domain-intelligence

## Domain Profile: `GET /v1/domain`

MCP tool: `domain`. Usually 1 to 3 s.

Runs live DNS lookups (A, AAAA, MX, NS, TXT SPF/DMARC), queries official RDAP registration data, and inspects the site's headers, homepage signatures, robots.txt, sitemap.xml, and llms.txt. Built for B2B lead enrichment, security triage, and AI research agents.

| Parameter | Required | Description |
| --- | --- | --- |
| `domain` | yes | Public domain or website URL, such as `stripe.com` or `https://stripe.com`. |

Example: `GET /v1/domain?domain=vercel.com`

Returns: query {domain}, then domain: dns {a, aaaa, mx, ns, spf, dmarc}, providers {email, dns, hosting}, registration {registrar, created_at, updated_at, expires_at, statuses} (or null), and site {reachable, status, final_url, title, description, language, has_robots_txt, has_sitemap_xml, has_llms_txt, technologies}.
