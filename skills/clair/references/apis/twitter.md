# X (Twitter) API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

X (Twitter) search, profiles, posts, replies, followers, and account search. Docs: https://clair.im/docs/video-api/twitter

## Search: `GET /v1/twitter/search`

MCP tool: `twitter_search`. Usually 2 to 20 s.

One page of about 20 posts matching q. q takes X's own search operators (from:NASA, lang:en, since:2026-01-01, -filter:replies). sort picks latest or top; media keeps photos or videos only. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | What to search for; X's search operators work. |
| `sort` | no | `latest` or `top`. Default latest. |
| `media` | no | `photos` or `videos`: posts with that media only. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/twitter/search?q=espresso`

Returns: results[]: position, post_id, url, text, author, published_at, likes, reposts, replies, quotes, views, is_reply, media, and more.

## Profiles: `GET /v1/twitter/profile`

MCP tool: `twitter_profile`. Usually 1 to 3 s.

One account by its username or link: its name, bio, location, website, pictures, join date, follower, following, post, and media counts, whether it is verified or private, and its pinned posts.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | A username such as `NASA`, `@NASA`, or a link to the account. |

Example: `GET /v1/twitter/profile?username=NASA`

Returns: profile: user_id, username, url, name, bio, location, website, image, banner, joined_at, followers, following, posts_count, media_count, verified, private, pinned_post_ids.

## Account Posts: `GET /v1/twitter/posts`

MCP tool: `twitter_posts`. Usually 1 to 4 s.

One page of about 20 of an account's posts, newest first, pinned posts marked. replies=true adds its replies to others, as its Replies tab shows them. A protected account returns an empty list. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | A username such as `NASA`, `@NASA`, or a link to the account. |
| `replies` | no | `true` to include its replies to others. Default false. One of: `true`, `false`. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/twitter/posts?username=NASA`

Returns: results[]: position, post_id, url, text, published_at, likes, reposts, replies, quotes, bookmarks, views, pinned, media, and more.

## Posts: `GET /v1/twitter/post`

MCP tool: `twitter_post`. Usually 1 to 3 s.

One post by its id or link, with its author, text, language, photos and video files, and every count X shows. Its replies are the Replies endpoint.

| Parameter | Required | Description |
| --- | --- | --- |
| `post` | yes | A post id such as `2129651839171780983`, or the post's link (x.com or twitter.com). |

Example: `GET /v1/twitter/post?post=2129651839171780983`

Returns: post: post_id, url, text, author, published_at, lang, likes, reposts, replies, quotes, bookmarks, views, is_reply, in_reply_to_id, conversation_id, media.

## Replies: `GET /v1/twitter/replies`

MCP tool: `twitter_replies`. Usually 1 to 5 s.

One page of 20 to 40 replies to a post, in the order X shows them, each a post of its own with its author and counts. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `post` | yes | A post id such as `2129651839171780983`, or the post's link (x.com or twitter.com). |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/twitter/replies?post=2129651839171780983`

Returns: results[]: position, post_id, url, text, author, published_at, likes, reposts, replies, views, media, and more.

## Followers: `GET /v1/twitter/followers`

MCP tool: `twitter_followers`. Usually 1 to 6 s.

One page of about 70 accounts following this one, most recent followers first, each with its bio, location, and counts. A protected account returns an empty list. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | A username such as `NASA`, `@NASA`, or a link to the account. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/twitter/followers?username=NASA`

Returns: results[]: position, user_id, username, url, name, bio, location, image, joined_at, followers, following, verified.

## Following: `GET /v1/twitter/following`

MCP tool: `twitter_following`. Usually 1 to 6 s.

One page of about 70 accounts this one follows, most recently followed first, each with its bio, location, and counts. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | A username such as `NASA`, `@NASA`, or a link to the account. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/twitter/following?username=NASA`

Returns: results[]: position, user_id, username, url, name, bio, location, image, joined_at, followers, following, verified.

## Account Search: `GET /v1/twitter/users`

MCP tool: `twitter_users`. Usually 1 to 5 s.

One page of about 20 accounts matching q, as X's People search ranks them. Counts are null where X's search does not show them; Profiles has them all. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | A name or keyword. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/twitter/users?q=nasa`

Returns: results[]: position, user_id, username, url, name, bio, location, image, joined_at, followers, following, verified.
