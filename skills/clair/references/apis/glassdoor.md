# Glassdoor API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Public Glassdoor jobs, company ratings and reviews, and salaries by job title. Docs: https://clair.im/docs/jobs-api/glassdoor

## Jobs: `GET /v1/glassdoor/jobs`

MCP tool: `glassdoor_jobs`. Usually 1 to 7 s.

Public job cards only. job_type, workplace_type, pay band, and skills come from Glassdoor’s embedded listing data. location uses locKeyword, not Glassdoor’s IL/IC slug.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | Keyword Glassdoor searches over job titles. |
| `location` | no | City or region. Mapped to Glassdoor's `locKeyword`. |
| `workplace_type` | no | `remote`, `hybrid`, or `onsite`. `remote` adds Glassdoor’s remote filter. |
| `job_type` | no | `full_time`, `part_time`, `contract`, `internship`, or `temporary`. |
| `posted` | no | `1d`, `3d`, `7d`, or `14d`. |
| `page` | no | Page to open, 1 to 10. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/glassdoor/jobs?q=software+engineer&page=1`

Returns: count, total_results, results[], next_cursor. results[]: position, job_id, title, company, location, workplace_type, job_type, salary_text, salary{min, max, median, currency, period, source}, rating, posted_age, snippet, skills[], employer_id, company_logo, easy_apply, url, apply_url.

## Job Details: `GET /v1/glassdoor/job`

MCP tool: `glassdoor_job`. Usually 24 to 40 s.

job_id is the numeric listing id from a search result.

| Parameter | Required | Description |
| --- | --- | --- |
| `job_id` | yes | Numeric Glassdoor job listing id, from a search result. |

Example: `GET /v1/glassdoor/job?job_id=1010264063760`

Returns: job: job_id, title, company, location, workplace_type, salary_text, salary{min, max, median, currency, period, source}, job_type, posted_at, valid_through, company_logo, company_url, industry, education, experience_months, skills[], coordinates, direct_apply, url, apply_url, highlights{qualifications[], responsibilities[], benefits[]}, paragraphs[].

## Company Search: `GET /v1/glassdoor/companies`

MCP tool: `glassdoor_companies`. Usually 1 to 4 s.

Returns employer_id and slug for Company and Salaries. The slug is case-sensitive; take it from here rather than guessing it.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | Company name, up to 100 characters. |

Example: `GET /v1/glassdoor/companies?q=stripe`

Returns: count, total_results (null), results[], next_cursor (null). results[]: position, employer_id, name, slug, logo, rating, reviews_count, salaries_count, jobs_count, url.

## Company Profiles: `GET /v1/glassdoor/company`

MCP tool: `glassdoor_company`. Usually 13 to 36 s.

Reads the employer’s public reviews page. latest_reviews holds the newest reviews the page shows (usually 3); older reviews are not returned.

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | no | A link to the company on any Glassdoor page: Overview, Reviews, Salaries, Jobs, Interviews, or a review. Send it in place of `employer_id` and `slug`. |
| `employer_id` | no | Numeric Glassdoor employer id from company search. Required with `slug` unless `url` is sent. |
| `slug` | no | Case-sensitive company slug from company search. Required with `employer_id` unless `url` is sent. |

Example: `GET /v1/glassdoor/company?employer_id=9079&slug=Google`

Returns: company: employer_id, name, legal_name, slug, logo, website, headquarters, size, industry, sector, description, ratings{overall, career_opportunities, compensation_and_benefits, culture_and_values, diversity_and_inclusion, senior_management, work_life_balance, recommend_to_friend_percent, ceo_approval_percent, business_outlook_percent}, ceo{name, title, photo}, rating_distribution, reviews_count, rated_reviews_count, salaries_count, latest_reviews[{review_id, ...}], url. A wrong employer_id or slug returns 404; a url that is not a Glassdoor company page returns 400.

## Salaries: `GET /v1/glassdoor/salaries`

MCP tool: `glassdoor_salaries`. Usually 13 to 38 s.

Base and total pay P10–P90 for each job title, in Glassdoor’s order (most reported first). 10 titles per page, up to page 20. Figures are Glassdoor’s estimates from reported salaries, for the employer’s home country unless location names one of the states or cities in locations[].

| Parameter | Required | Description |
| --- | --- | --- |
| `url` | no | A link to the company on any Glassdoor page: Overview, Reviews, Salaries, Jobs, Interviews, or a review. Send it in place of `employer_id` and `slug`. |
| `employer_id` | no | Numeric Glassdoor employer id from company search. Required with `slug` unless `url` is sent. |
| `slug` | no | Case-sensitive company slug from company search. Required with `employer_id` unless `url` is sent. |
| `location` | no | A name or location_id from `locations[]`, such as `London` or `IS2280`. Omit for the employer's home country. |
| `page` | no | Page to open, 1 to 20. Default 1. Send `page` or `cursor`, not both. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/glassdoor/salaries?employer_id=9079&slug=Google&page=2`

Returns: employer{employer_id, name}, location, locations[]{location_id, name, type}, count, total_results (job titles), results[], next_cursor. 10 job titles a page. results[]: position, job_title, job_title_id, salaries_count, currency, period, base_pay{p10, p25, p50, p75, p90}, total_pay{p10, p25, p50, p75, p90}, last_reported_at.
