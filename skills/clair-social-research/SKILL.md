---
name: clair-social-research
description: Research posts, creators, comments and trends on Instagram, TikTok, YouTube, Reddit, X, Facebook and LinkedIn with Clair. Use to find top posts on a topic, analyse a creator or competitor, mine comments for complaints and wording, vet influencers, or turn videos into text.
---

# Social media research

Needs Clair's MCP tools, or `CLAIR_API_KEY` for `https://api.clair.im`. A tool's
name is the path below without `/v1/`, with `/` and `-` as `_`.

## Choose the call

| The user wants | Call |
| --- | --- |
| Posts on a topic | `/v1/tiktok/search`, `/v1/youtube/search`, `/v1/reddit/search`, `/v1/twitter/search`, `/v1/linkedin/posts`, `/v1/instagram/hashtag` |
| One account's recent posts | `/v1/instagram/posts`, `/v1/tiktok/videos`, `/v1/youtube/channel`, `/v1/twitter/posts`, `/v1/facebook/posts`, `/v1/linkedin/company-posts` |
| Follower count and bio | `/v1/instagram/profile`, `/v1/tiktok/profile`, `/v1/twitter/profile` |
| What people say under a post | `/v1/<site>/comments` (on X, `/v1/twitter/replies`) |
| What a video says | `/v1/youtube/transcript` |

Pick the one or two sites where this audience talks. Do not query all seven by
default. `newer_than` keeps an account's list to recent posts at no extra cost.

## Common jobs

**Find what works.** Pull an account's recent posts, take the median views (or
likes), and look at posts at 3 times that or more. Compare within one account:
big accounts make every raw number look good. Read the hooks and formats of the
outliers, and quote them.

**Mine complaints and wording.** Find 3 to 5 busy threads or videos, read their
comments, and group them by theme. Report how many comments support each theme,
and keep people's own words.

**Vet a creator.** Engagement rate is the average of likes plus comments over
the last 12 or so posts, divided by followers. Say how you worked it out. Check
that comments are about the content and not generic, and that posting is recent.

**Study a video.** Get the transcript, then quote with the time from
`segments[].start_ms`. If a video has no captions there is no transcript: say
so, do not summarise from the title.

## Be fair with the numbers

- A count can be `null` when the site hides it. Leave it out of averages.
- Views mean different things on each site. Do not rank across sites by them.
- Search shows what the site's ranking picked, not everything. Do not call it a
  representative sample.
- Searches on X, TikTok and LinkedIn return posts that search engines have
  indexed, so very new or little-seen ones can be missing. For the latest from
  a known account, read the account's posts instead.
- X shows only the first few replies under a post. `post.replies` on
  `/v1/twitter/post` counts them all.
- Work with themes and public creators. Do not build a profile of a private
  person from their posts.

## Deliver

The finding first, then the posts that show it with links and numbers, then the
sample: which sites, how many posts, and what period.
