---
name: clair-company-research
description: Research a company from live sources with Clair, covering what it does, size, hiring, customer and employee reviews, news and ads. Use for account briefs, competitor comparisons, due diligence, interview preparation or a "tell me about this company" request.
---

# Company research

Needs Clair's MCP tools, or `CLAIR_API_KEY` for `https://api.clair.im`. A tool's
name is the path below without `/v1/`, with `/` and `-` as `_`.

## Identify the right company

Names collide. Fix the domain first: use the one given, or find it with
`/v1/google-search`. Then `/v1/contacts` with `domain` returns its published
details and social links, including its LinkedIn page. Use that link's name for
LinkedIn instead of guessing.

## Gather only what the question needs

| Question | Call | Read |
| --- | --- | --- |
| What it does, size, location | `/v1/linkedin/company` | `description`, `industry`, `employees_count`, `locations`, `founded_year` |
| What customers say | `/v1/trustpilot/reviews` with `domain` | `business.trust_score`, `rating_distribution`, recent `results` |
| What employees say | `/v1/glassdoor/companies` with `q`, then `/v1/glassdoor/company` | `ratings`, `latest_reviews` |
| What it is building | `/v1/linkedin/jobs` with `q` and `company_id` | Titles and locations of open roles |
| What happened lately | `/v1/google-news` with `q` and `when` | `title`, `source`, `published_at` |
| How it advertises | `/v1/google-ads/ads` with `domain`, `/v1/facebook/ads` with `query` | Formats, dates, copy |
| Prices and positioning | `/v1/scrape` with `format=markdown` on its pricing page | The page's own words |

`company_id` comes from `/v1/linkedin/company`. `employer_id` and `slug` come
from `/v1/glassdoor/companies`. The calls after the first lookup do not depend
on each other, so run them side by side, up to 5 at once.

A full brief is about 8 calls. For several competitors, tell the user the total
and use the same calls for each, so the comparison is fair.

## Judge what you find

- Check that each result is this company: match the domain, not the name.
- Trustpilot and Glassdoor show people who chose to write. Give the number of
  reviews with every score.
- Open roles are a hint about plans, not proof. Label inferences as inferences.
- LinkedIn's employee count is people who list the company, not its headcount.

## Deliver

Lead with the answer to the user's actual question. Follow with short sections
of facts, each with its source link, then what you could not find. Do not fill
a gap from memory: say it is missing, or mark it as background knowledge.
