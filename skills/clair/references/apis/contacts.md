# Website Contacts API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

A company's published emails, phones, social profiles, addresses, and people, from its domain. Docs: https://clair.im/docs/contacts-api/website-contacts

## Website Contacts: `GET /v1/contacts`

MCP tool: `contacts`. Usually 1 to 4 s.

The company's own website, read live. The home page first, then up to seven pages it links to on the same site, contact and imprint pages first. Every email, phone, profile, and address lists the pages it came from. Nothing is guessed: an address that is not on the site is not returned.

| Parameter | Required | Description |
| --- | --- | --- |
| `domain` | yes | The site, as `stripe.com` or a full URL; the path is ignored. Public hostnames only: IP addresses and localhost are rejected. |
| `pages` | no | Pages to read at most, the home page included. 1 to 8, default 5. |
| `match_email_domain` | no | `true` to keep only emails on the site's own domain. Default `false`. |

Example: `GET /v1/contacts?domain=stripe.com`

Returns: domain, url (the home page read), pages (each page read and its type), company, then emails, phones, social, addresses, and people, each with the pages it was found on.
