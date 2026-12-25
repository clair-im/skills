# Facebook API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

A public Page or profile, its posts and reels with reactions and comments, or one post. Docs: https://clair.im/docs/video-api/facebook

## Pages: `GET /v1/facebook/page`

MCP tool: `facebook_page`. Usually 1 to 6 s.

page takes a username such as NASA, a numeric id, or a facebook.com link, profile.php?id= links included. A business's intro adds its phone, email, address, price range, and rating. page_id is the id the Ad Library knows the Page by: pass it to Ads for the Page's ads. A Page or profile that does not exist, or is not public, returns 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `page` | yes | The Page's or profile's username, such as `NASA`, its numeric id, or a facebook.com link to it. |

Example: `GET /v1/facebook/page?page=NASA`

Returns: page: profile_id, page_id, name, url, type (page or profile), category, bio, verified, followers_count, following_count, avatar, cover_photo, email, phone, address, websites[], social_links[] {platform, url}, price_range, rating {recommend_percent, reviews_count}, intro[], latest_post.

## Posts: `GET /v1/facebook/posts`

MCP tool: `facebook_posts`. Usually 5 to 32 s.

page takes the same username, id, or link as Pages. Each request returns about ten posts, newest first; send next_cursor back as cursor for the ten before them. Reaction, comment, and share counts are exact. Photos and videos come with their links, which Facebook signs and which stop working after a few days. Comments returns a post's top comments.

| Parameter | Required | Description |
| --- | --- | --- |
| `page` | yes | The Page's or profile's username, such as `NASA`, its numeric id, or a facebook.com link to it. |
| `newer_than` | no | Only posts published at or after this date (`2026-11-01`, from midnight UTC) or time (`2026-11-01T09:00:00Z`). Pinned posts older than it are dropped too. Paging stops once a page reaches older ones (next_cursor is null), so a pull of what is new since your last run ends by itself. A call costs the same with it. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/facebook/posts?page=NASA`

Returns: page {profile_id, name, url}, count, results[] {position, post_id, url, text, published_at, media[] {type, image, video_url, width, height}, media_count, link {url, title}, reactions_count, top_reactions[] {name, count}, comments_count, shares_count, video_views_count, author {profile_id, name, url}, shared_post {post_id, url, text, media[], media_count, link, author}}, next_cursor.

## Comments: `GET /v1/facebook/comments`

MCP tool: `facebook_comments`. Usually 1 to 8 s.

post takes a link to a post or photo on a Page, a profile, or a public group: a /posts/ link as Posts returns it, a permalink.php or story.php link, or a photo link. A request returns the ten or so most relevant comments Facebook shows on the post page and no next_cursor; total_results is how many the post has. Replies are not read, only how many each comment has. Reels and videos are not supported. A post that does not exist, or is not public, returns 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `post` | yes | A link to the post or photo, such as `https://www.facebook.com/NASA/posts/pfbid0…`. Posts returns it as results[].url. |

Example: `GET /v1/facebook/comments?post=https%3A%2F%2Fwww.facebook.com%2FNASA%2Fposts%2Fpfbid02agzdfha1rfxszzJ1uK6TnN5oyL5wwNMNTrrUTyzj1aQZF9oZ2qfw3bLoHeJwhgw1l`

Returns: post (shaped as a Posts result), count, total_results, results[] {position, comment_id, url, author {profile_id, name, url, avatar}, text, image, published_at, reactions_count, replies_count}, next_cursor (always null).

## Post Details: `GET /v1/facebook/post`

MCP tool: `facebook_post`. Usually 1 to 6 s.

post takes a link to a post or photo, as Posts returns it in results[].url. The post comes back shaped as a Posts result: its text, photos and video, reaction counts by type, comment and share counts, and its author. A post that does not exist, or is not public, returns 404 and is not charged. Its comments are the Comments endpoint.

| Parameter | Required | Description |
| --- | --- | --- |
| `post` | yes | A link to the post or photo, such as `https://www.facebook.com/NASA/posts/pfbid0…`. Posts returns it as results[].url. |

Example: `GET /v1/facebook/post?post=https%3A%2F%2Fwww.facebook.com%2FNASA%2Fposts%2Fpfbid02agzdfha1rfxszzJ1uK6TnN5oyL5wwNMNTrrUTyzj1aQZF9oZ2qfw3bLoHeJwhgw1l`

Returns: post: post_id, url, text, published_at, media, media_count, link, reactions_count, top_reactions, comments_count, shares_count, video_views_count, author, shared_post.

## Reels: `GET /v1/facebook/reels`

MCP tool: `facebook_reels`. Usually 2 to 10 s.

One page of about ten reels from a page or profile, newest first: each reel's caption, date, duration, cover image, video file, and views, likes, comments, and shares where Facebook shows them. A page with no reels returns an empty list. next_cursor, sent back as cursor, opens the next page.

| Parameter | Required | Description |
| --- | --- | --- |
| `page` | yes | A page or profile: a username such as `natgeo`, a numeric id, or a link to it. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/facebook/reels?page=natgeo`

Returns: results[]: position, reel_id, url, text, published_at, duration_ms, cover, video_url, views_count, likes_count, comments_count, shares_count, author.
