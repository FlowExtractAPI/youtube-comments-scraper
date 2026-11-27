**[YouTube Comments Scraper](https://apify.com/dz_omar/youtube-comments-scraper?fpr=smcx63)** extracts **comments from any YouTube video, Short or live stream** with **author information, likes, timestamps and nested replies**. Paste video URLs and get clean, structured comment data — or call it as an API from your app or AI agent.

Perfect for **sentiment analysis**, **market research**, **content strategy** and **social listening**.

https://www.youtube.com/watch?v=2kje8R6q4-4

## What does YouTube Comments Scraper do?

- **Complete comments** — full text, author name, channel ID, avatar and verification status.
- **Engagement** — like counts, reply counts, and whether the creator hearted or pinned a comment.
- **Nested replies** — optional, with pagination; set how many per comment.
- **Top or newest** — YouTube's relevance order or newest first.
- **Any video format** — watch, `youtu.be`, Shorts, live and bare video IDs.
- **Callable as an API** — stream comments over HTTP with resumable continuation tokens.

### What data can you extract from YouTube comments?

| Category | Fields |
|---|---|
| Video | `videoId`, `videoUrl`, `commentsDisabled`, `sortBy`, `scrapedAt` |
| Comment | `commentId`, `text`, `publishedTime`, `likeCount`, `replyCount` |
| Author | `authorName`, `authorChannelId`, `authorThumbnail`, `isVerified`, `isCreator` |
| Creator signals | `isHearted`, `isPinned` |
| Replies | `replies[]` — `commentId`, `parentCommentId`, `text`, author fields, `publishedTime`, `likeCount`, `isCreator`, `isHearted`, `isPinned` |

### Why use YouTube Comments Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **proxy rotation** without managing infrastructure.

## How to scrape YouTube comments

1. Open [YouTube Comments Scraper](https://apify.com/dz_omar/youtube-comments-scraper?fpr=smcx63) in Apify Console.
2. Paste one or more video URLs into **YouTube URLs**.
3. Choose **Sort by** — `top` or `newest`.
4. Set **Max comments** (start small: `100`) and **Max replies per comment** (`0` turns replies off).
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape YouTube comments?

You pay per comment and per reply delivered:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Comment | $0.003 | $0.0015 | $0.001 | $0.0008 |
| Reply | $0.0015 | $0.0008 | $0.0006 | $0.0004 |
| Actor start (per GB of memory) | $0.01 | $0.001 | $0.001 | $0.001 |

- **1,000 comments** cost about **$3** on the FREE plan price and **$0.80** on GOLD (+ the start fee).
- API requests pay the same per-comment prices and **no start fee**.
- Test with `maxComments: 10` first.

## Input and output examples

### Input

```json
{
  "youtubeUrls": [
    { "url": "https://www.youtube.com/watch?v=kOO31qFmi9A" },
    { "url": "https://youtu.be/VIDEO_ID_2" }
  ],
  "maxComments": 100,
  "sortBy": "top",
  "maxRepliesPerComment": 10
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `youtubeUrls` | array | **Required** | YouTube video URLs to extract comments from |
| `maxComments` | integer | `10` | Top-level comments per video (10–1,000,000) |
| `sortBy` | string | `top` | `top` (most relevant) or `newest` (most recent) |
| `maxRepliesPerComment` | integer | `0` | Replies per comment; `0` disables replies (1–500) |

Supported URL formats: `https://www.youtube.com/watch?v=VIDEO_ID`, `https://youtu.be/VIDEO_ID`, `https://www.youtube.com/shorts/VIDEO_ID`, `https://www.youtube.com/live/VIDEO_ID`, or the bare `VIDEO_ID`.

### Output

```json
{
  "videoId": "kOO31qFmi9A",
  "videoUrl": "https://www.youtube.com/watch?v=kOO31qFmi9A",
  "commentsDisabled": false,
  "sortBy": "top",
  "commentId": "UgxQe-6VK3h-LZaul6x4AaABAg",
  "authorName": "@petertenthije",
  "authorChannelId": "UCjRXzLWPELehRVijzUiX7iQ",
  "authorThumbnail": "https://yt3.ggpht.com/ytc/AIdro_mvTOxNFL9dMAEzBQAvVcn4JgDSYUQHFQTOydPLOY4=s88-c-k-c0x00ffffff-no-rj",
  "text": "30 years later, and nothing has changed:\n\nThe world still uses excel;\nThere is still one guy doing the work;\nThere are still three guys being clueless;\nThere is still one guy pushing to go faster, thinking the project is doomed… and taking the credit when everything works out.",
  "publishedTime": "3 years ago (edited)",
  "likeCount": "28K",
  "replyCount": 229,
  "isVerified": false,
  "isCreator": false,
  "isHearted": false,
  "isPinned": false,
  "replies": [
    {
      "commentId": "UgxQe-6VK3h-LZaul6x4AaABAg.9bBOqHCtsBY9bCzb1v1tt1",
      "authorName": "@arnaboceanatyahoo",
      "authorChannelId": "UCi7-fR2kGX18SCvKI_XV8rQ",
      "authorThumbnail": "https://yt3.ggpht.com/ytc/AIdro_ln6eho2LyWvvi4mCOpvOMntSiPC6DrhVb3fZyb9eY=s88-c-k-c0x00ffffff-no-rj",
      "text": "Hahaha",
      "publishedTime": "3 years ago",
      "likeCount": "78",
      "parentCommentId": "UgxQe-6VK3h-LZaul6x4AaABAg"
    }
  ],
  "scrapedAt": "2025-10-24T18:21:50.350Z"
}
```

`likeCount` is the value as displayed (e.g. `"28K"`); `publishedTime` is relative (e.g. `"2 days ago (edited)"`); `authorThumbnail` is an 88×88 avatar.

### Call it as an API

The same Actor also runs as a long-lived HTTP endpoint you can call from your app, an AI agent or an n8n / Make / Zapier HTTP step:

- Instant responses — no Actor startup per request.
- Comments stream back as they are extracted (NDJSON).
- Interrupted requests resume from a continuation token.
- **No runs appear in your account**, your concurrency and memory limits are not used, and there is **no start fee**.

```
https://dz-omar--youtube-comments-scraper.apify.actor/
```

Authenticate with your Apify token as a Bearer header (get one at https://console.apify.com/account/integrations?fpr=smcx63):

```bash
curl -X POST "https://dz-omar--youtube-comments-scraper.apify.actor/" \
  -H "Authorization: Bearer <YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "youtubeUrls": [{ "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ" }],
    "sortBy": "top",
    "maxComments": 100,
    "maxRepliesPerComment": 0
  }'
```

A real response (abridged) — one JSON object per line:

```
{"type":"batch","videoId":"dQw4w9WgXcQ","batchSize":10,"totalSent":10,"completed":false,"continuationToken":"fx1_uIqvlU…","comments":[{"authorName":"@candycake9531","text":"…","likeCount":"293K","replyCount":120,"publishedTime":"2 years ago"}]}
{"type":"batch","videoId":"dQw4w9WgXcQ","batchSize":10,"totalSent":20,"completed":true,"continuationToken":null,"comments":[…]}
{"type":"video_complete","videoUrl":"https://www.youtube.com/watch?v=dQw4w9WgXcQ"}
{"type":"complete"}
```

| Request parameter | Type | Description |
|-----------|------|-------------|
| `youtubeUrls` | array | **Required.** YouTube video URLs |
| `maxComments` | integer | Maximum comments per video |
| `sortBy` | string | `"top"` or `"newest"` |
| `maxRepliesPerComment` | integer | Max replies per comment (`0` disables replies) |
| `maxCommentsPerRequest` | integer | *Optional.* Bound a **single response** to about this many comments (or ~2 minutes) |
| `continuationToken` | string | *Optional.* Opaque resume token from a previous response |
| `alreadyFetched` | integer | *Optional.* Comments already received, sent with `continuationToken` |

| Event `type` | Meaning |
|---|---|
| `batch` | A batch of comments. `completed: true` marks the last batch for that video |
| `video_complete` | That video finished. Not sent after a `paused` event |
| `paused` | Only with `maxCommentsPerRequest`: the budget was reached and **more remains**; carries a `continuationToken` |
| `complete` | Final line; the connection closes |
| `error` | One video failed (comments disabled, bad URL); the stream continues |
| `migrating` / `aborting` | The server is being replaced or shut down. Save the `continuationToken` and reconnect |

Health check: `GET https://dz-omar--youtube-comments-scraper.apify.actor/heartbeat` with the same Bearer header returns `{ "status": "alive", "activeConnections": 0, "timestamp": "…" }`.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[YouTube Playlist Extractor](https://apify.com/dz_omar/youtube-playlist-extractor?fpr=smcx63)** | Every video in a YouTube playlist with durations, thumbnails & channel info |
| **[YouTube Transcript & Metadata Extractor](https://apify.com/dz_omar/youtube-transcript-metadata-extractor?fpr=smcx63)** | Timestamped transcripts, full metadata & comments from any video or Short, also as a live API |
| **[YouTube Scraper Pro](https://apify.com/dz_omar/Youtube-Scraper-Pro?fpr=smcx63)** | Channels, Videos & Transcripts |
| **[YouTube Shorts Scraper](https://apify.com/dz_omar/youtube-shorts-trend-finder?fpr=smcx63)** | Keyword Search, Views & Date Filter |
| **[YouTube Hashtag Extractor](https://apify.com/dz_omar/youtube-hashtag-extractor?fpr=smcx63)** | Shorts, Transcripts & Countries |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### How do I resume an API request with the continuation token?

Send the same request back with `continuationToken` (and `alreadyFetched`). The token is an **opaque handle** — store it and send it back unchanged. It **expires after 3 hours** and is **bound** to that request's video URL, `sortBy` and `maxRepliesPerComment`; changing `maxComments` or `alreadyFetched` is fine. A rejected token returns `400` with `continuation expired or does not match this input — start again without continuationToken`.

### How do I cap one API request?

Set `maxCommentsPerRequest` when the caller cannot wait on a long response (an agent or a workflow step). The response ends with a `paused` event carrying a `continuationToken`. Both budgets are **soft** and applied at page boundaries, so you may receive slightly more and never a partial page.

### Why are no comments found?

Check that comments are enabled on the video, that the URL is correct and complete, and that the video is not private or age-restricted. The run reports "No comments section found or comments are disabled".

### Why are some fields `null`?

Normal: not every field exists for every comment. `authorChannelId` can be null for deleted accounts and `likeCount` when likes are hidden.

### How do I make runs faster?

Start with 50–100 comments, set `maxRepliesPerComment: 0` when replies aren't needed (the biggest speed-up), and split very large jobs into separate runs. Use `top` for popular opinion and `newest` for monitoring recent activity (newest needs one extra request to fetch its sort token).

### What about rate limiting?

Proxy rotation with session health tracking is on by default. If you still see HTTP 429 errors, split large jobs into smaller runs.

### Is it legal to scrape YouTube comments?

The Actor extracts publicly visible comments. Comply with YouTube's Terms of Service, copyright and data-protection laws (GDPR, CCPA); anonymize usernames before sharing datasets, and don't use the data for harassment or spam. This is not legal advice.

### Can I use YouTube Comments Scraper in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, the Apify API and client libraries, or the HTTP interface above.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — comments visible to any visitor, no login, no cookies.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by YouTube or Google is implied.

---

*YouTube Comments Scraper — by FlowExtract API. Turn any website into structured data.*
