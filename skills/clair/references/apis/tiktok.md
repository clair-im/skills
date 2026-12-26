# TikTok API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Public TikTok posts and their comments, profiles, an account's posts, a hashtag's posts, and keyword search, with their counts. Docs: https://clair.im/docs/video-api/tiktok

## Videos: `GET /v1/tiktok/video`

MCP tool: `tiktok_video`. Usually 1 to 4 s.

video_id takes the post id or a tiktok.com/@user/video/ or /photo/ link. Share links (vm.tiktok.com, tiktok.com/t/) hide the id: open one and pass the address it lands on. Counts are as the post page shows them, which rounds large numbers (35,200 likes). A post that is gone or never existed returns 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `video_id` | yes | The post id, such as `6718335390845095173`, or a tiktok.com/@user/video/ or /photo/ link. |

Example: `GET /v1/tiktok/video?video_id=6718335390845095173`

Returns: video: video_id, url, type (video or photo), description, published_at, duration_ms, cover, images[], hashtags[], mentions[], language, country, is_ad, ai_generated, views_count, likes_count, comments_count, shares_count, saves_count, reposts_count, author {user_id, username, nickname, verified, avatar, url, followers_count, likes_count, videos_count}, music {music_id, title, author, original, duration_ms}.

## Profiles: `GET /v1/tiktok/profile`

MCP tool: `tiktok_profile`. Usually 1 to 7 s.

username takes a name, @name, or a tiktok.com/@name link. Counts are exact. The account’s posts are the Videos endpoint. An account that is gone, banned, or never existed returns 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | The username, such as `nasa` or `@nasa`, or a tiktok.com/@name link. |

Example: `GET /v1/tiktok/profile?username=nasa`

Returns: profile: user_id, sec_uid, username, nickname, url, bio, bio_link, avatar, verified, private, organization, language, created_at, followers_count, following_count, likes_count, videos_count.

## Profile Videos: `GET /v1/tiktok/videos`

MCP tool: `tiktok_videos`. Usually 10 to 25 s.

username takes a name, @name, or a tiktok.com/@name link. One request returns the account’s posts, newest first: all of a small account’s, about the 100 most recent of a large one. A pinned post stands at its own date. It takes 10 to 25 seconds, because the posts are read a few at a time; newer_than with a recent date makes it faster. There is no next page. A private account returns its profile and no posts.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | The username, such as `nasa` or `@nasa`, or a tiktok.com/@name link. |
| `newer_than` | no | Only posts published at or after this date (`2026-11-01`, from midnight UTC) or time (`2026-11-01T09:00:00Z`). The more recent it is, the faster the answer. A call costs the same with it. |

Example: `GET /v1/tiktok/videos?username=nasa`

Returns: profile (as the Profile endpoint returns it), count, total_results, results[], next_cursor. results[]: position, video_id, url, type (video or photo), description, published_at, duration_ms, cover, images[], hashtags[], mentions[], language, country, is_ad, ai_generated, views_count, likes_count, comments_count, shares_count, saves_count, reposts_count, author {user_id, username, nickname, verified, avatar, url, followers_count, likes_count, videos_count}, music {music_id, title, author, original, duration_ms}.

## Hashtag Videos: `GET /v1/tiktok/hashtag`

MCP tool: `tiktok_hashtag`. Usually 4 to 15 s.

hashtag takes a name, #name, or a tiktok.com/tag/ link. One request returns the posts TikTok shows on the hashtag page: about 100 to 120, in TikTok’s own order, which favours popular posts. It takes 5 to 15 seconds. There is no next page. A hashtag nobody has used returns 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `hashtag` | yes | The hashtag’s name, such as `espresso` or `#espresso`, or a tiktok.com/tag/ link. |

Example: `GET /v1/tiktok/hashtag?hashtag=espresso`

Returns: hashtag {hashtag_id, name, url, description, videos_count, views_count}, count, total_results, results[], next_cursor. results[]: position, video_id, url, type (video or photo), description, published_at, duration_ms, cover, images[], hashtags[], mentions[], language, country, is_ad, ai_generated, views_count, likes_count, comments_count, shares_count, saves_count, reposts_count, author {user_id, username, nickname, verified, avatar, url, followers_count, likes_count, videos_count}, music {music_id, title, author, original, duration_ms}.

## Search: `GET /v1/tiktok/search`

MCP tool: `tiktok_search`. Usually 4 to 10 s.

One page of up to 20 videos matching q, by relevance, most liked, or newest. Each video is shaped as a Video result: its description, counts as they are now, cover, sound, and author. The videos are ones search engines have indexed, so very new ones can be missing, and a search ends after about 100. sort orders the videos found, likes within each page. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | A keyword or phrase. |
| `sort` | no | `relevance`, `likes` (within each page), or `date`. Default relevance. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/tiktok/search?q=espresso`

Returns: results[]: position, video_id, url, type (video or photo), description, published_at, duration_ms, cover, images[], hashtags[], mentions[], language, country, is_ad, ai_generated, views_count, likes_count, comments_count, shares_count, saves_count, reposts_count, author {user_id, username, nickname, verified, avatar, url, followers_count, likes_count, videos_count}, music {music_id, title, author, original, duration_ms}

## Comments: `GET /v1/tiktok/comments`

MCP tool: `tiktok_comments`. Usually 1 to 8 s.

One page of about 50 comments on a video, with each comment's author, likes, and how many replies it has. A video with no comments returns an empty list. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `video_id` | yes | A post id such as `6718335390845095173`, or a link to the post. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/tiktok/comments?video_id=6718335390845095173`

Returns: results[]: position, comment_id, text, published_at, likes_count, replies_count, author {user_id, username, nickname, avatar, url}.
