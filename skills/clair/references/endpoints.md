# Every endpoint

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

The MCP tool is the path after `/v1/`, with `/` and `-` as `_`. Parameters and response fields are in the linked file.

## [Web Scraper](apis/scrape.md)

- `/v1/scrape`: Any public page as HTML, markdown or text, rendered on request.

## [Screenshot](apis/screenshot.md)

- `/v1/screenshot`: Render any public webpage as PNG, JPEG, or PDF.

## [Site Map](apis/map.md)

- `/v1/map`: Discover public URLs on a website from sitemaps, llms.txt, and page links.

## [Amazon](apis/amazon.md)

- `/v1/amazon/search`: Amazon product cards for a keyword or category.
- `/v1/amazon/product`: Full detail page for one ASIN.
- `/v1/amazon/reviews`: Top customer reviews and the star breakdown for one ASIN, outside amazon.com.
- `/v1/amazon/offers`: Every seller offering one ASIN, new and used.
- `/v1/amazon/lookup`: Find the ASIN for a UPC, EAN, or ISBN.
- `/v1/amazon/seller`: One third-party seller: ratings, business details, and recent feedback.
- `/v1/amazon/bestsellers`: Amazon's live best-seller ranking for a category.
- `/v1/amazon/categories`: Amazon's department and subcategory tree.

## [Google Search](apis/google-search.md)

- `/v1/google-search`: Google results page: organic hits, knowledge graph, People also ask, local pack, videos, and related searches.

## [Google Trends](apis/google-trends.md)

- `/v1/google-trends`: Interest over time, interest by region, and related queries for one to five keywords.

## [Google Maps](apis/google-maps.md)

- `/v1/google-maps/search`: Places for a Maps query, such as plumbers in Denver.
- `/v1/google-maps/area`: Every place for a Maps query in a square around a point, past the 120 one search lists.
- `/v1/google-maps/place`: One business: address, phone, website, hours, rating histogram, and top reviews.
- `/v1/google-maps/contacts`: Businesses from a Maps search with the emails, phones, and social profiles their websites publish.

## [Website Contacts](apis/contacts.md)

- `/v1/contacts`: Emails, phones, social profiles, addresses, and people a company publishes on its site.

## [Domain Intelligence](apis/domain.md)

- `/v1/domain`: DNS records, email/DNS/hosting providers, RDAP registration, and tech stack for any domain.

## [Google AI Overview](apis/google-ai-overview.md)

- `/v1/google-ai-overview`: The AI Overview of one Google search, and the sources it cites, or null when Google shows none.

## [Google AI Mode](apis/google-ai-mode.md)

- `/v1/google-ai-mode`: Google AI Mode's answer to one question, and the sources it cites.

## [YouTube](apis/youtube.md)

- `/v1/youtube/search`: YouTube search results: videos, channels, or playlists.
- `/v1/youtube/video`: One YouTube video’s details and counts.
- `/v1/youtube/channel`: A YouTube channel’s profile and its videos, newest first.
- `/v1/youtube/comments`: A YouTube video’s comments, 20 at a time.
- `/v1/youtube/transcript`: One YouTube video’s transcript.

## [TikTok](apis/tiktok.md)

- `/v1/tiktok/video`: One public TikTok post: a video or a photo post.
- `/v1/tiktok/profile`: One public TikTok account.
- `/v1/tiktok/videos`: A public account’s recent posts, with the profile.
- `/v1/tiktok/hashtag`: A hashtag’s posts, with its view and post counts.
- `/v1/tiktok/search`: TikTok videos that match a keyword, with views, likes, and their authors.
- `/v1/tiktok/comments`: A TikTok video's comments, with their authors, likes, and reply counts.

## [Instagram](apis/instagram.md)

- `/v1/instagram/post`: One public Instagram post: a photo, video, reel, or carousel.
- `/v1/instagram/profile`: One public Instagram account, personal, creator, or business.
- `/v1/instagram/hashtag`: The popular reels under an Instagram hashtag.
- `/v1/instagram/posts`: An account's newest twelve posts, each with its likes, comments, date, and media.
- `/v1/instagram/reels`: An account's newest twelve reels, with plays, likes, and comments.
- `/v1/instagram/comments`: An Instagram post's or reel's comments, with their authors, likes, and reply counts.
- `/v1/instagram/tagged`: Posts other accounts tagged an Instagram account in, with their engagement.
- `/v1/instagram/search`: Instagram reels that match a keyword, with plays, likes, and the video file.
- `/v1/instagram/contact`: The emails and phone numbers an Instagram account shows, with its website and bio links.

## [Facebook](apis/facebook.md)

- `/v1/facebook/page`: One public Facebook Page or profile, with followers, contacts, and its newest post.
- `/v1/facebook/posts`: A Facebook Page's or profile's posts, newest first, with reactions, comments, and shares.
- `/v1/facebook/comments`: A public Facebook post's top comments, with their authors, likes, and replies.
- `/v1/facebook/post`: One Facebook post: text, media, reactions by type, comments, shares, and views.
- `/v1/facebook/reels`: A Facebook page's reels, newest first, with the video file, views, and duration.

## [LinkedIn](apis/linkedin.md)

- `/v1/linkedin/profile`: A person's LinkedIn profile, with headline, experience, and education.
- `/v1/linkedin/company`: A company's LinkedIn page: size, industry, headquarters, and followers.
- `/v1/linkedin/job`: One LinkedIn job posting: full description, company, seniority, employment type, and applicants.
- `/v1/linkedin/jobs`: LinkedIn job search by keywords, location, date, type, seniority, and workplace.
- `/v1/linkedin/posts`: LinkedIn posts that match a search, with their authors, reactions, and comments.
- `/v1/linkedin/company-posts`: A LinkedIn company page's posts, newest first.

## [Reddit](apis/reddit.md)

- `/v1/reddit/search`: Posts from all of Reddit that match a search, with score and comment counts.
- `/v1/reddit/subreddit`: A subreddit's hot, new, or top posts.
- `/v1/reddit/post`: One Reddit post: title, text or link, score, upvote ratio, and comment count.
- `/v1/reddit/comments`: A Reddit post's comments, with the thread kept.

## [X (Twitter)](apis/twitter.md)

- `/v1/twitter/search`: Posts on X that match a search, newest or top first, with their engagement.
- `/v1/twitter/profile`: One X account: bio, followers, following, post count, and join date.
- `/v1/twitter/posts`: An X account's posts, newest first, with or without its replies.
- `/v1/twitter/post`: One X post: text, author, media, and likes, reposts, replies, quotes, bookmarks, and views.
- `/v1/twitter/replies`: The replies to an X post, with their authors and engagement.
- `/v1/twitter/followers`: The accounts that follow an X account, newest first.
- `/v1/twitter/following`: The accounts an X account follows, newest first.
- `/v1/twitter/users`: X accounts that match a name or keyword.

## [Google Ads Transparency](apis/google-ads.md)

- `/v1/google-ads/ads`: An advertiser's or a domain's ads, with format, preview, and first and last shown dates.
- `/v1/google-ads/advertisers`: Advertisers by name, with their ids and how many ads each runs.

## [Meta Ad Library](apis/meta-ads.md)

- `/v1/facebook/ads`: Ads in Meta's Ad Library, by keyword or by Page, in any country.

## [Glassdoor](apis/glassdoor.md)

- `/v1/glassdoor/jobs`: Live scrape of public Glassdoor job listings.
- `/v1/glassdoor/job`: One Glassdoor job listing.
- `/v1/glassdoor/companies`: Find a Glassdoor employer by name.
- `/v1/glassdoor/company`: Glassdoor ratings, rating distribution, and newest reviews for one employer.
- `/v1/glassdoor/salaries`: Pay percentiles by job title at one Glassdoor employer.

## [Indeed](apis/indeed.md)

- `/v1/indeed/jobs`: Indeed job cards for a query.
- `/v1/indeed/job`: One Indeed job.
- `/v1/indeed/companies`: Indeed companies matching a name.
- `/v1/indeed/company`: One Indeed company profile.
- `/v1/indeed/reviews`: A company's Indeed reviews, 20 a page.

## [Google News](apis/google-news.md)

- `/v1/google-news`: Live headlines from news.google.com.

## [Trustpilot](apis/trustpilot.md)

- `/v1/trustpilot/reviews`: Public Trustpilot profile and one page of reviews for a domain.
- `/v1/trustpilot/search`: Find public Trustpilot businesses by name or domain query.
- `/v1/trustpilot/categories`: Public businesses in a Trustpilot category.

## [Reuters](apis/reuters.md)

- `/v1/reuters/search`: One reuters.com section or author listing.
- `/v1/reuters/article`: One Reuters article.

## [Bloomberg](apis/bloomberg.md)

- `/v1/bloomberg/search`: Bloomberg section rail or site search.
- `/v1/bloomberg/article`: One Bloomberg article.

## [Associated Press](apis/ap.md)

- `/v1/ap/search`: AP section, topic hub, or site search.
- `/v1/ap/article`: One Associated Press article.
