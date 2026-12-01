---
name: video-analysis
description: Analyze a publicly accessible video URL via the xhq-backend HTTP API and return a structured shot-by-shot breakdown (summary, full_script, shots). Use when the user provides an MP4 URL such as https://vid-xhq.xiaohongque.com/... and wants the video described, transcribed, or broken into shots.
allowed-tools: Bash, Read, Write, Glob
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

- `video_url` (required) — a public `http(s)` URL to a video file, normally an MP4. Take it from `$ARGUMENTS` or the conversation. If absent, ask the user. Reject anything that is not an `http(s)` URL.
- `model` (optional) — video-capable model name. Only send it when the user explicitly asks; the backend chooses its own default otherwise.
- `mime_type` (optional) — defaults to `video/mp4`.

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
- If the URL is private or local, it will fail — see Notes for the upload path.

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

- Local files must be uploaded first: `POST /api/v1/upload` with Bearer key and multipart field `file`, then pass the returned public URL here.
- Only pass `model` or `mime_type` when requested; otherwise let the backend default apply.
- This skill calls the API — it does not generate or edit videos.
- Remove the temp response file when finished (`rm -f "$RESP"`).
