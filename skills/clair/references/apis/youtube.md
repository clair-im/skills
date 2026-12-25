# YouTube API

<!-- Generated from Clair's API catalog. Do not edit by hand. -->

YouTube search, video details, channels with their videos, comments, and transcripts. Docs: https://clair.im/docs/video-api/youtube

## Video Search: `GET /v1/youtube/search`

MCP tool: `youtube_search`. Usually 1 to 6 s.

One page of YouTube search results, about 20 at a time, with the filters of YouTube’s own filter menu. type picks videos (the default), channels, playlists, or all, which mixes them as YouTube’s own results page does. sort_by orders by relevance or popularity; upload_date and duration narrow the videos. next_cursor, sent back as cursor, opens the next page with the same filters.

| Parameter | Required | Description |
| --- | --- | --- |
| `q` | yes | The search, as typed into YouTube. |
| `type` | no | `video`, `channel`, `playlist`, or `all`. Default `video`. |
| `sort_by` | no | `relevance` (the default) or `popularity`, most viewed first. |
| `upload_date` | no | Only videos uploaded `today`, this `week`, this `month`, or this `year`. Needs type `video` or `all`. |
| `duration` | no | `short` (under 3 minutes), `medium` (3 to 20 minutes), or `long` (over 20 minutes). Needs type `video` or `all`. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/youtube/search?q=python+tutorial+for+beginners`

Returns: results[], each with a type. A video: video_id, title, url, thumbnail, duration, duration_seconds, views, published, snippet, live, channel. A channel: channel_id, name, handle, url, thumbnail, description, subscribers, verified. A playlist: playlist_id, title, url, thumbnail, videos_count, channel. total_results is YouTube’s estimate.

## Video Details: `GET /v1/youtube/video`

MCP tool: `youtube_video`. Usually 1 to 4 s.

A public video’s title, description, length, views, likes, publish time, category, keywords, and channel with its subscriber count. video_id takes an id or any YouTube link to the video.

| Parameter | Required | Description |
| --- | --- | --- |
| `video_id` | yes | The 11-character id, such as `dQw4w9WgXcQ`, or a watch, shorts, embed, live, or youtu.be link. |

Example: `GET /v1/youtube/video?video_id=aircAruvnKk`

Returns: video: video_id, title, url, description, duration, duration_seconds, views, likes, comments_count, published_at, category, keywords[], thumbnail, live, family_safe, unlisted, channel {channel_id, name, handle, url, verified, subscribers}.

## Channel Videos: `GET /v1/youtube/channel`

MCP tool: `youtube_channel`. Usually 1 to 4 s.

The channel’s name, handle, description, subscribers, and video count, with its videos 30 at a time, newest first. channel takes an @handle, a channel id starting with UC, or a link to the channel. next_cursor opens the next 30 videos; a continued page carries videos only, with channel null.

| Parameter | Required | Description |
| --- | --- | --- |
| `channel` | yes | An @handle such as `@nasa`, a channel id starting with `UC`, or a link to the channel. |
| `newer_than` | no | Only videos published at or after this date (`2026-11-01`, from midnight UTC) or time (`2026-11-01T09:00:00Z`). published_at is counted back from the age YouTube prints ("3 weeks ago"), so the cut is as fine as published_precision. Paging stops once a page reaches older ones (next_cursor is null), so a pull of what is new since your last run ends by itself. A call costs the same with it. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/youtube/channel?channel=%403blue1brown`

Returns: channel: channel_id, name, handle, url, description, subscribers, videos_count, avatar, banner, keywords, family_safe, rss_url. results[]: position, video_id, title, url, thumbnail, duration, duration_seconds, views, published.

## Comments: `GET /v1/youtube/comments`

MCP tool: `youtube_comments`. Usually 1 to 15 s.

Top-level comments on a public video, 20 at a time, by YouTube’s top order or newest first. Each carries its text, likes, reply count, and author. next_cursor opens the next 20. A video with comments turned off returns 404.

| Parameter | Required | Description |
| --- | --- | --- |
| `video_id` | yes | The 11-character id, such as `dQw4w9WgXcQ`, or a watch, shorts, embed, live, or youtu.be link. |
| `sort_by` | no | `top` or `newest`. Default `top`. |
| `cursor` | no | `next_cursor` from the previous response. Send it with the same other parameters. |

Example: `GET /v1/youtube/comments?video_id=aircAruvnKk`

Returns: results[]: position, comment_id, text, published, likes, replies_count, author {channel_id, name, verified, creator}. total_results is the video’s comment count, replies included.

## Transcripts: `GET /v1/youtube/transcript`

MCP tool: `youtube_transcript`. Usually 1 to 10 s.

video_id takes an 11-character id or any watch, shorts, embed, live, or youtu.be link. Without language, English is returned when the video has it, else its first uploaded track. A language such as pt matches a regional track such as pt-BR.

| Parameter | Required | Description |
| --- | --- | --- |
| `video_id` | yes | The 11-character id, such as `dQw4w9WgXcQ`, or a watch, shorts, embed, live, or youtu.be link. |
| `language` | no | Caption language code, such as `en`, `de`, or `pt-BR`. `pt` also matches `pt-BR`. Default: English, else the first uploaded track. |

Example: `GET /v1/youtube/transcript?video_id=jNQXAC9IVRw`

Returns: transcript: language, kind (manual for the uploader’s captions, auto for YouTube’s), text, segments[] {start_ms, duration_ms, text}.
