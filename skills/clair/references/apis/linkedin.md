# LinkedIn API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

LinkedIn profiles, company pages and their posts, post search, job postings, and job search. Docs: https://clair.im/docs/video-api/linkedin

## Profiles: `GET /v1/linkedin/profile`

MCP tool: `linkedin_profile`. Usually 1 to 6 s.

One profile: name, headline, about, location, photo, follower and connection counts, and the badges LinkedIn shows, with every role in experience[] (a current role has end_date null), education[], skills, certifications, and languages. Skills, certifications, the badges and profile_id are often empty or null: LinkedIn does not show them on every profile. Dates are as LinkedIn prints them, such as `Feb 2014` or `2000`. A profile that does not exist returns 404 and is not charged.

| Parameter | Required | Description |
| --- | --- | --- |
| `profile` | yes | A profile URL such as `https://www.linkedin.com/in/satyanadella/`, or the id in it, `satyanadella`. |

Example: `GET /v1/linkedin/profile?profile=satyanadella`

Returns: profile: profile_id, public_id, url, first_name, last_name, full_name, headline, about, location, city, state, country, country_code, photo, cover_image, followers_count, connections_count, verified, premium, influencer, creator, open_to_work, hiring, experience[], education[], skills, certifications[], languages.

## Companies: `GET /v1/linkedin/company`

MCP tool: `linkedin_company`. Usually 1 to 6 s.

One company page: name, tagline, description, website, industry, company type, the number of members who list it as their employer and the size band it states, followers, founding year, specialities, every address with the headquarters marked, and logo. verified and funding, from Crunchbase, are often null. company_id is the id Job Search filters by.

| Parameter | Required | Description |
| --- | --- | --- |
| `company` | yes | A company page URL such as `https://www.linkedin.com/company/stripe/`, or the name in it, `stripe`. |

Example: `GET /v1/linkedin/company?company=stripe`

Returns: company: company_id, slug, url, name, tagline, description, website, industry, company_type, employees_count, employees_range, followers_count, founded_year, specialities, locations[], logo, verified, funding.

## Job Details: `GET /v1/linkedin/job`

MCP tool: `linkedin_job`. Usually 1 to 5 s.

One posting: title, full description, the hiring company with its logo and LinkedIn page, location, employment type, seniority, industries, applicants, the day it was posted, and whether it still takes applications. Salary, the employer's own application page, expiry, views, benefits, the hiring team, the company's size and website, and the location split into city, state, and country are usually null.

| Parameter | Required | Description |
| --- | --- | --- |
| `job_id` | yes | A job id such as `4476882191`, from Job Search, or a LinkedIn job URL. |

Example: `GET /v1/linkedin/job?job_id=4476882191`

Returns: job: job_id, url, title, description, company, location, city, state, country, country_code, remote, workplace_type, employment_type, experience_level, industries, salary, applicants_count, views_count, posted_at, expires_at, status, apply_url, easy_apply, applicant_tracking_system, benefits, hiring_team[].

## Job Search: `GET /v1/linkedin/jobs`

MCP tool: `linkedin_jobs`. Usually 1 to 5 s.

One page of 10 jobs, as LinkedIn ranks them, with title, company, location, and posting date. Filter by when it was posted, employment type, seniority, remote, hybrid or on-site, and a company's id from Companies. next_cursor, sent back as cursor, opens the next page. Job Details has the full posting.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | A job title or keywords. |
| `location` | no | A city, region, or country, such as `Berlin` or `United States`. Default anywhere. |
| `posted` | no | Posted within the last `24h`, `week`, or `month`. Default any time. |
| `employment_type` | no | `full-time`, `part-time`, `contract`, `internship`, or `temporary`. |
| `experience_level` | no | `internship`, `entry`, `associate`, `mid-senior`, `director`, or `executive`. |
| `workplace` | no | `remote`, `hybrid`, or `onsite`. |
| `company_id` | no | Jobs at one company: its numeric id, `company.company_id` from Companies. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/linkedin/jobs?q=data+engineer&location=United+States`

Returns: results[]: position, job_id, url, title, company, company_url, logo, location, posted_at.

## Post Search: `GET /v1/linkedin/posts`

MCP tool: `linkedin_posts`. Usually 3 to 18 s.

One page of ten posts matching q, newest first, each with its author, text, reaction and comment counts. posted narrows them to the last hour, day, week, month, or year. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | What to search for. |
| `posted` | no | `hour`, `day`, `week`, `month`, or `year`: posts from that window only. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/linkedin/posts?q=data+engineering`

Returns: results[]: position, post_id, url, text, published_at, author {name, url, image}, reactions_count, comments_count.

## Company Posts: `GET /v1/linkedin/company-posts`

MCP tool: `linkedin_company_posts`. Usually 1 to 5 s.

A company page's posts, newest first, ten a page, with each post's text, date, author, and reaction and comment counts. Reposts name the original author. Pages after the first leave reaction and comment counts null. A company page that does not exist returns 404 and is not charged. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `company` | yes | A company page URL such as `https://www.linkedin.com/company/stripe/`, or the name in it. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/linkedin/company-posts?company=stripe`

Returns: results[]: position, post_id, url, text, published_at, author {name, url, image}, reactions_count, comments_count.
