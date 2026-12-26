# Reddit API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

Reddit search, subreddit posts, posts, and comment threads. Docs: https://clair.im/docs/video-api/reddit

## Search: `GET /v1/reddit/search`

MCP tool: `reddit_search`. Usually 2 to 8 s.

One page of posts matching q, searched as you wrote it (Reddit's spelling correction is off): about 20, each with its title, author, score, and comment count. The results do not show a post's text or link: send post_id to Posts for those. sort and time order and narrow them as Reddit's own search does. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | What to search for. |
| `subreddit` | no | Search one subreddit only: a name such as `espresso`, `r/espresso`, or its link. |
| `sort` | no | `relevance`, `hot`, `top`, `new`, or `comments`. Default relevance. |
| `time` | no | `hour`, `day`, `week`, `month`, `year`, or `all`. Default all. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/reddit/search?q=espresso+machine`

Returns: results[]: position, post_id, url, title, author, subreddit, published_at, score, comments_count, nsfw, and more; body and link_url are null in a search.

## Subreddit Posts: `GET /v1/reddit/subreddit`

MCP tool: `reddit_subreddit`. Usually 1 to 5 s.

One page of about 25 posts from a subreddit, in the order you pick. With sort=top, time sets the window (today by default). A subreddit that does not exist returns 404 and is not charged. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `subreddit` | yes | A name such as `espresso`, `r/espresso`, or the subreddit's link. |
| `sort` | no | `hot`, `new`, or `top`. Default hot. |
| `time` | no | With `sort=top` only: `hour`, `day`, `week`, `month`, `year`, or `all`. Default day. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/reddit/subreddit?subreddit=espresso`

Returns: results[]: position, post_id, url, title, author, subreddit, published_at, score, upvote_ratio, comments_count, body, link_url, nsfw, locked, archived, and more.

## Posts: `GET /v1/reddit/post`

MCP tool: `reddit_post`. Usually 1 to 4 s.

One post by its id or link, with when it was posted and edited, its score and upvote ratio, its text or the link it points to, its preview image, and whether it is NSFW, locked, or archived. Its comments are the Comments endpoint.

| Parameter | Required | Description |
| --- | --- | --- |
| `post` | yes | A post id such as `z1c9z`, or the post's link (reddit.com, old.reddit.com, or redd.it). |

Example: `GET /v1/reddit/post?post=z1c9z`

Returns: post: post_id, url, title, author, author_id, subreddit, published_at, edited_at, score, upvote_ratio, comments_count, body, link_url, domain, image, media, nsfw, locked, archived.

## Comments: `GET /v1/reddit/comments`

MCP tool: `reddit_comments`. Usually 1 to 5 s.

One page of comments in thread order, as Reddit shows them: 25 on the first page, up to about 100 on each later one, each top-level comment followed by its replies. Replies Reddit folds under "more replies" are left out. parent_id names the comment a reply answers, null for a reply to the post, so the tree can be rebuilt. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `post` | yes | A post id such as `z1c9z`, or the post's link. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/reddit/comments?post=z1c9z`

Returns: results[]: position, comment_id, url, author, body, score, published_at, parent_id.
