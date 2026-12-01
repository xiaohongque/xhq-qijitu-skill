---
name: video-analysis
description: Analyze a video via the xhq-backend HTTP API and return a structured shot-by-shot breakdown (summary, full_script, shots). Accepts a public MP4 URL, or a local video file that is uploaded first. Use when the user provides a video URL or a local video path and wants the video described, transcribed, or broken into shots.
---

# Video Analysis via HTTP API

You analyze videos by calling the backend endpoint `POST /api/v1/video-analysis`. You do not guess or invent the breakdown — everything you report comes from the API response.

## Prerequisites

Two environment variables must be set in the session:

- `XHQ_API_BASE_URL` — backend base URL, e.g. `https://api.xiaohongque.com` (no trailing slash).
- `XHQ_AGENT_API_KEY` — Bearer API key (`sk_...`).

Check presence without printing values:

```bash
printenv XHQ_API_BASE_URL >/dev/null && echo BASE_URL_OK || echo BASE_URL_MISSING
printenv XHQ_AGENT_API_KEY >/dev/null && echo API_KEY_OK || echo API_KEY_MISSING
```

If either is missing, ask the user to set it. Never hardcode a key, never echo it, and never write it into a file or the chat.

## Inputs

- `video_url` **or** `video_path` (one is required) — take it from the user's message. In agents that expose them, `$ARGUMENTS` or `@file` references are also valid sources.
  - A public `http(s)` URL to a video file (normally an MP4) → analyze it directly.
  - A local file path → upload it first (next section), then analyze the returned public URL.
  - If neither is given, ask the user. Reject anything that is neither an `http(s)` URL nor an existing local file.
- `model` (optional) — video-capable model name. Only send it when the user explicitly asks; the backend chooses its own default otherwise.
- `mime_type` (optional) — defaults to `video/mp4`.

## If the input is a local file, upload it first

The analysis endpoint accepts only a public URL, so a local file must be uploaded first. The upload endpoint detects the real media type from the file bytes and enforces a 100MB video limit.

1. Check the path exists:

```bash
test -f "$LOCAL_PATH" && echo FILE_OK || echo FILE_MISSING
```

If missing, ask the user to correct the path.

2. Upload with the Bearer key, using multipart field `file`:

```bash
UP_RESP=$(mktemp)
UP_HTTP=$(curl -sS -o "$UP_RESP" -w '%{http_code}' -X POST \
  "$XHQ_API_BASE_URL/api/v1/upload" \
  -H "Authorization: Bearer $XHQ_AGENT_API_KEY" \
  -F "file=@${LOCAL_PATH}")
printf 'UPLOAD_HTTP=%s\n' "$UP_HTTP"
cat "$UP_RESP"
```

3. Require `UPLOAD_HTTP` to be `200` and `success: true`, then take the hosted URL:

```bash
VIDEO_URL=$(python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["url"])' "$UP_RESP")
rm -f "$UP_RESP"
printf 'VIDEO_URL=%s\n' "$VIDEO_URL"
```

If the response contains `meta`, mention its width/height/duration in the final report. On `413` the file exceeds 100MB; on `400` the content type is unsupported; on `401` the key is invalid. Stop on any failure — never send a local path to the analysis endpoint.

Reference form (do not paste the real key):

```bash
curl -X POST "<BASE_URL>/api/v1/upload" \
  -H "Authorization: Bearer sk_xxxxxxxx" \
  -F "file=@/path/to/video.mp4"
```

Response:

```json
{
  "success": true,
  "url": "https://vid-xhq.xiaohongque.com/videos/<userId>/<seed>.mp4",
  "type": "video",
  "size": 12345678,
  "meta": { "width": 1280, "height": 720, "duration": 30 }
}
```

Then continue to "Call the endpoint" with the returned `VIDEO_URL`.

## Call the endpoint

Build the JSON body with Python so user input is never interpolated into a shell command:

```bash
BODY=$(VIDEO_URL="$VIDEO_URL" MODEL="${MODEL:-}" MIME="${MIME_TYPE:-}" python3 -c '
import json, os
body = {"video_url": os.environ["VIDEO_URL"]}
if os.environ.get("MODEL"):
    body["model"] = os.environ["MODEL"]
if os.environ.get("MIME"):
    body["mime_type"] = os.environ["MIME"]
print(json.dumps(body))
')
```

Then POST with the Bearer key, capturing both status code and body:

```bash
RESP=$(mktemp)
HTTP=$(curl -sS -o "$RESP" -w '%{http_code}' -X POST \
  "$XHQ_API_BASE_URL/api/v1/video-analysis" \
  -H "Authorization: Bearer $XHQ_AGENT_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$BODY")
printf 'HTTP=%s\n' "$HTTP"
cat "$RESP"
```

Reference form (do not paste the real key):

```bash
curl -X POST "<BASE_URL>/api/v1/video-analysis" \
  -H "Authorization: Bearer sk_xxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"video_url":"https://vid-xhq.xiaohongque.com/videos/<userId>/<hash>.mp4"}'
```

## Verify

- Require `HTTP` to be `200` and the parsed JSON to have `success: true` and `shots` as an array.
- On failure, show the `message` field from the response and stop. Do not retry blindly. Common cases: `400` invalid `video_url`, `401` bad API key, `502` upstream model failure.
- Never send a local path or a private URL to the analysis endpoint; upload local files first and use the returned public URL.

## Output

On success, the response has this shape:

```json
{
  "success": true,
  "video_url": "https://vid-xhq.xiaohongque.com/videos/<userId>/<hash>.mp4",
  "summary": "...",
  "full_script": "...",
  "shots": []
}
```

1. Save the full JSON response to a new file: `video-analysis.json` in the current directory. If it already exists, increment (`video-analysis_2.json`, …), or use the path the user specified. Never overwrite an existing file.
2. Report concisely in chat: the video URL, `summary`, the number of shots, and a short list of shots (timestamp + one-line description). Do not dump the entire `full_script` unless the user asks.

## Notes

- Only pass `model` or `mime_type` when requested; otherwise let the backend default apply.
- This skill calls the API — it does not generate or edit videos.
- Remove the temp response file when finished (`rm -f "$RESP"`).
