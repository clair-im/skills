# X (Twitter) API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

X (Twitter) search, profiles, posts, replies, and account search. Docs: https://clair.im/docs/video-api/twitter

## Search: `GET /v1/twitter/search`

MCP tool: `twitter_search`. Usually 4 to 18 s.

One page of up to 25 posts matching q, each with its counts as they are now. The posts are ones search engines have indexed, so very new or little-seen posts can be missing: it is not a live feed. q takes words, "a phrase", -word, from:NASA, lang:en, since:2026-01-01, until:2026-02-01, filter:replies, and -filter:replies; another operator returns 400. sort picks latest or top; media keeps photos or videos only. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | Words, `"a phrase"`, `-word`, `from:`, `lang:`, `since:`, `until:`, `filter:replies`, or `-filter:replies`. |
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

MCP tool: `twitter_posts`. Usually 1 to 8 s.

One page of about 20 of an account's posts, newest first, pinned posts marked. For some large accounts X shows only a pick of about 100 of their best posts: those come back in one page, newest first, with recent ones found through search added, and next_cursor is null. A protected account returns an empty list. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `username` | yes | A username such as `NASA`, `@NASA`, or a link to the account. |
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

The first few replies X shows under a post, in its order, each a post of its own with its author and counts. There is no next page: post.replies on Posts counts them all.

| Parameter | Required | Description |
| --- | --- | --- |
| `post` | yes | A post id such as `2129651839171780983`, or the post's link (x.com or twitter.com). |

Example: `GET /v1/twitter/replies?post=2129651839171780983`

Returns: results[]: position, post_id, url, text, author, published_at, likes, reposts, replies, views, media, and more.

## Account Search: `GET /v1/twitter/users`

MCP tool: `twitter_users`. Usually 3 to 12 s.

One page of accounts whose name, username, or bio matches q, each with its bio and counts. The accounts are ones search engines have indexed, so small ones can be missing. There is no next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | A name or keyword. |

Example: `GET /v1/twitter/users?q=nasa`

Returns: results[]: position, user_id, username, url, name, bio, location, image, joined_at, followers, following, verified.
