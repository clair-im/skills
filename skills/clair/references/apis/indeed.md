# Indeed API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Indeed job cards and postings, and company profiles with their reviews. Docs: https://clair.im/docs/jobs-api/indeed

## Jobs: `GET /v1/indeed/jobs`

MCP tool: `indeed_jobs`. Usually 1 to 3 s.

q is required. country picks the Indeed site (15 countries; US by default). location maps to Indeed's l parameter. One page per search: narrow with location, job_type, remote, or posted. Job types and posted ages come in the site's own language.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | Job title or keyword. |
| `country` | no | The Indeed site to search, by ISO country code: `us` (default), `gb` (uk.indeed.com), `ca`, `au`, `in`, `de`, `fr`, `es`, `it`, `nl`, `ie`, `ch`, `sg`, `br`, or `jp`. Results and their links are that site's, in its language and currency. |
| `location` | no | City, region, or country. Mapped to Indeed's `l`. |
| `job_type` | no | `full_time`, `part_time`, `contract`, `internship`, or `temporary`. |
| `remote` | no | `true` or `false`. Adds Indeed's remote filter. |
| `posted` | no | `1d`, `3d`, `7d`, or `14d`. |

Example: `GET /v1/indeed/jobs?q=software+engineer&location=New+York%2C+NY`

Returns: count, total_results, unique_results, results[], next_cursor (always null). results[]: position, job_id, title, company, location, workplace_type, remote, salary_text, salary{min, max, median, currency, period, source}, job_type, posted_age, posted_at, snippet, benefits[], company_rating, company_reviews_count, company_url, easy_apply, urgently_hiring, sponsored, url.

## Job Details: `GET /v1/indeed/job`

MCP tool: `indeed_job`. Usually 1 to 2 s.

job_id is the job key from a search result. paragraphs holds the description; highlights are filled when it has headings for them. posted_at is the day the job was posted, null when Indeed says only "30+ days ago". valid_through is null, and company_logo and direct_apply are null when Indeed does not show them. An expired job returns 404 and is not charged.

| Parameter | Required | Description |
| --- | --- | --- |
| `job_id` | yes | 16-character hex Indeed job key, from a search result. |
| `country` | no | The country of the search the job came from (`us` by default): a job opens only on its own country's Indeed site. One of: `us`, `gb`, `ca`, `au`, `in`, `de`, `fr`, `es`, `it`, `nl`, `ie`, `ch`, `sg`, `br`, `jp`. |

Example: `GET /v1/indeed/job?job_id=e6489bd83820f079`

Returns: job has job_id, title, company, location, workplace_type, remote, salary_text, salary{min, max, median, currency, period, source}, job_type, posted_at, valid_through, company_logo, company_url, benefits[], direct_apply, url, highlights{qualifications[], responsibilities[], benefits[]}, and paragraphs[].

## Company Search: `GET /v1/indeed/companies`

MCP tool: `indeed_companies`. Usually 1 to 2 s.

q is a company name. Each hit carries the company id the Company and Reviews endpoints take.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | Company name. |

Example: `GET /v1/indeed/companies?q=blue+bottle`

Returns: count, total_results (always null), results[], next_cursor (always null). results[]: position, company, name, rating, reviews_count, description, logo, url.

## Company Profiles: `GET /v1/indeed/company`

MCP tool: `indeed_company`. Usually 1 to 2 s.

company is a company id from Companies, or an indeed.com/cmp/ link such as a job result's company_url.

| Parameter | Required | Description |
| --- | --- | --- |
| `company` | yes | Indeed company id such as `Google` or `Blue-Bottle-Coffee-db772533`, or an `indeed.com/cmp/` link. |

Example: `GET /v1/indeed/company?company=Google`

Returns: company has company, name, url, logo, rating, reviews_count, ratings{work_life_balance, compensation_benefits, job_security_advancement, management, culture}, rating_history[]{year, rating}, wellbeing_score, wellbeing[]{category, score}, description, industry, headquarters, founded, employees, revenue, website, ceo{name, approval, photo}, jobs_count, salaries[]{category, title, salary_text, salary, period, reports}, locations[]{name, rating}, faqs[]{question, answer}, and similar_companies[]{company, name, rating, reviews_count, url}.

## Company Reviews: `GET /v1/indeed/reviews`

MCP tool: `indeed_reviews`. Usually 1 to 2 s.

company is a company id or an indeed.com/cmp/ link. Reviews come from every country, newest first unless sort_by says otherwise.

| Parameter | Required | Description |
| --- | --- | --- |
| `company` | yes | Indeed company id such as `Google` or `Blue-Bottle-Coffee-db772533`, or an `indeed.com/cmp/` link. |
| `sort_by` | no | `newest` (default), `highest_rating`, or `lowest_rating`. |
| `page` | no | Page to open, 1 to 500. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/indeed/reviews?company=Google`

Returns: company{company, name, rating, reviews_count, url}, count, total_results, results[], next_cursor. results[]: position, review_id, title, text, pros, cons, rating, ratings{work_life_balance, compensation_benefits, job_security_advancement, management, culture}, job_title, location, country, current_employee, date, helpful_count, unhelpful_count, url.
