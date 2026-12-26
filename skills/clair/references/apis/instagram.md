# Instagram API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

An account's newest posts and reels with their counts, a hashtag's popular reels, reel search, one public post or reel with its comments, or one profile. Docs: https://clair.im/docs/video-api/instagram

## Posts: `GET /v1/instagram/post`

MCP tool: `instagram_post`. Usually 1 to 4 s.

shortcode takes the code in a post's link, such as DeTUk4sDSp-, or the link itself: /p/, /reel/, and /tv/ links all work. A post that is gone, never existed, or is not public returns 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `shortcode` | yes | The post's shortcode, such as `DeTUk4sDSp-`, or an instagram.com /p/, /reel/, or /tv/ link. |

Example: `GET /v1/instagram/post?shortcode=DeTUk4sDSp-`

Returns: post: shortcode, post_id, url, type (photo, video, reel, or carousel), caption, caption_edited, alt_text, hashtags[], mentions[], published_at, duration_ms, cover, media[] {type, image, video_url, width, height, duration_ms}, likes_count, comments_count, author {user_id, username, full_name, verified, url, private, avatar}, coauthors[], tagged_users[], audio {audio_id, title, artist}, latest_comments[] {comment_id, text, published_at, likes_count, author}.

## Profiles: `GET /v1/instagram/profile`

MCP tool: `instagram_profile`. Usually 1 to 6 s.

username takes a name, @name, or an instagram.com profile link. Follower and following counts are exact; the post count is as Instagram shows it, exact below 10,000 and rounded above (32K). An account that is gone or never existed returns 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | The username, such as `nasa` or `@nasa`, or an instagram.com profile link. |

Example: `GET /v1/instagram/profile?username=nasa`

Returns: profile: user_id, username, full_name, url, bio, links[] {title, url}, avatar, verified, private, followers_count, following_count, posts_count, highlights[] {highlight_id, title, cover}, latest_posts[] {shortcode, url, type, caption, alt_text, cover, author_username}.

## Hashtag Posts: `GET /v1/instagram/hashtag`

MCP tool: `instagram_hashtag`. Usually 1 to 5 s.

hashtag takes a tag, #tag, or an instagram.com hashtag link. The response is the twelve popular reels Instagram shows for the tag, with play counts and authors; pass a shortcode to Post for likes, comments, and the date. Instagram has a public page for most tags but not all: brand names and rarely used tags often have none, and those return 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `hashtag` | yes | The hashtag, such as `coffee` or `#coffee`, or an instagram.com /explore/tags/ link. Letters, digits, and underscores. |

Example: `GET /v1/instagram/hashtag?hashtag=thirdwavecoffee`

Returns: hashtag {name, url, related_searches[]}, count, total_results, results[] {position, shortcode, post_id, url, type, caption, hashtags[], cover, video_url, plays_count, author {user_id, username, verified, avatar, url}}, next_cursor.

## Account Posts: `GET /v1/instagram/posts`

MCP tool: `instagram_posts`. Usually 5 to 18 s.

username takes a name, @name, or an instagram.com profile link. Each post comes back as Post returns it: likes, comment count, caption, date, every photo and video, coauthors, tagged accounts, and its newest comments. Instagram's account page lists no more than the newest twelve posts, pinned posts first, so there is no next page. A post that fails to load is left out. An account that is gone or never existed returns 404; a private account returns its profile and no posts.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | The username, such as `nasa` or `@nasa`, or an instagram.com profile link. |
| `newer_than` | no | Only posts published at or after this date (`2026-11-01`, from midnight UTC) or time (`2026-11-01T09:00:00Z`). Posts uploaded more than a day before it are not loaded. A call costs the same with it. |

Example: `GET /v1/instagram/posts?username=nasa`

Returns: profile {user_id, username, full_name, url, bio, links[], avatar, verified, private, followers_count, following_count, posts_count}, count, total_results, results[] {position, and every field of Post's post}, next_cursor.

## Account Reels: `GET /v1/instagram/reels`

MCP tool: `instagram_reels`. Usually 1 to 4 s.

username takes a name, @name, or an instagram.com profile link. The response is the twelve newest reels on the account's reels tab, each with its play, like, and comment counts, from one page. The tab carries no captions: pass a shortcode to Post for the caption and comments, or use Account Posts. Instagram's reels tab lists no more than twelve reels, so there is no next page. An account that is gone or never existed returns 404; a private account returns no reels.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | The username, such as `nasa` or `@nasa`, or an instagram.com profile link. |
| `newer_than` | no | Only reels created at or after this date (`2026-11-01`, from midnight UTC) or time (`2026-11-01T09:00:00Z`). It compares created_at, when the reel was uploaded, which for a scheduled reel is before it went out. A call costs the same with it. |

Example: `GET /v1/instagram/reels?username=nasa`

Returns: count, total_results (null), results[] {position, shortcode, post_id, url, created_at, cover, pinned, plays_count, likes_count, comments_count}, next_cursor.

## Comments: `GET /v1/instagram/comments`

MCP tool: `instagram_comments`. Usually 1 to 5 s.

One page of about 15 to 25 comments on a post or reel, with each comment's author, likes, and, when Instagram shows it, how many replies it has. A post with no comments returns an empty list. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `shortcode` | yes | A post or reel's shortcode, such as `DeTUk4sDSp-`, or its link. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/instagram/comments?shortcode=DeTUk4sDSp-`

Returns: results[]: position, comment_id, text, published_at, likes_count, replies_count, author {user_id, username, full_name, verified, avatar, url}.

## Reels Search: `GET /v1/instagram/search`

MCP tool: `instagram_search`. Usually 6 to 15 s.

One page of up to 24 reels matching q: each reel's caption, cover, video file, likes, comments, length, location, and author, and its plays where Instagram shows them. For a keyword Instagram has no public results for, the reels are ones search engines have indexed, and their plays are null. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | A keyword or phrase. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/instagram/search?q=espresso`

Returns: results[]: position, shortcode, post_id, url, type, caption, hashtags, published_at, duration_ms, cover, video_url, plays_count, likes_count, comments_count, shares_count, location, author, audio.
