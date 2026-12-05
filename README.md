# HK Speedrun strats export

Machine-readable copy of the strats channels from the **HK Speedrun and Racing Community** Discord, published with the server admins' approval:

| File | Channel |
|---|---|
| [`data/hk-strats.json`](data/hk-strats.json) | `#hk-strats` |
| [`data/silk-strats.json`](data/silk-strats.json) | `#silk-strats` |

[`index.json`](index.json) lists the channels, message counts and the last update time.

The export is kept up to date by the server's bot: new posts, edits and deletions are picked up live and pushed here about every 30 minutes.

## Fetching it

Raw URLs work directly from a web page (GitHub serves them with CORS enabled):

```js
const base = "https://raw.githubusercontent.com/<owner>/<repo>/main/";
const index = await (await fetch(base + "index.json")).json();
const posts = await (await fetch(base + "data/silk-strats.json")).json();
```

## Message format

Each channel file is a JSON array, oldest message first, one message per line:

```json
{
  "id": "1578604260650913982",
  "channel": "silk-strats",
  "author": "display name",
  "author_id": "1234567890",
  "timestamp": "2026-12-05T17:30:35.799000Z",
  "edited_timestamp": null,
  "content": "raw Discord markdown, mentions as <@id> / <#id>",
  "text": "same text with mentions resolved to names",
  "tags": ["bone_east_01", "tas"],
  "links": ["https://youtu.be/..."],
  "attachments": [{"filename": "clip.mp4", "content_type": "video/mp4", "size": 2183402}],
  "reply_to": "id of the message this replies to, or null",
  "pinned": false,
  "url": "https://discord.com/channels/<guild>/<channel>/<message>"
}
```

Notes:

- IDs are strings (they don't fit in a JS number).
- `tags` are the `#words` found in the message (Discord channel mentions and Markdown headings are not counted).
- Attachments are listed by name only: Discord's file URLs expire after about a day, so use `url` to open the original post.
- Only regular messages and replies are included; system messages and thread messages are not.
