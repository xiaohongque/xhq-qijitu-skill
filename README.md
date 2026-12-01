# xhq-qijitu-skill

Two Agent Skills for video prompt scripts and video analysis. They work with WorkBuddy, and with any agent that loads Agent Skills from a `skills/` directory.

## Skills

| Skill | What it does |
|---|---|
| `video-prompt-rewrite` | Rewrites an existing video-generation prompt script to your demand, writes the result to a **new** file, and leaves the original untouched. |
| `video-analysis` | Sends a public MP4 URL to the xhq-backend HTTP API and returns a structured shot-by-shot breakdown. |

## Install (WorkBuddy)

### 1. Get the files

Clone this repo and enter it:

```bash
git clone <repo-url> xhq-qijitu-skill
cd xhq-qijitu-skill
```

If you already downloaded the folder, just `cd` into it. You should see a `skills/` directory containing two subfolders.

### 2. Copy the skills into WorkBuddy

For **one project** only — replace `/path/to/your/project` with your project's folder:

```bash
mkdir -p /path/to/your/project/.workbuddy/skills
cp -R skills/video-prompt-rewrite skills/video-analysis /path/to/your/project/.workbuddy/skills/
```

For **all** your projects:

```bash
mkdir -p ~/.workbuddy/skills
cp -R skills/video-prompt-rewrite skills/video-analysis ~/.workbuddy/skills/
```

Keep the folder names unchanged — each must match the `name:` field inside its `SKILL.md`.

### 3. Restart WorkBuddy

Skills are scanned at startup. Close and reopen WorkBuddy, or start a new session.

### 4. Verify the install

In a terminal:

```bash
ls ~/.workbuddy/skills
```

You should see `video-prompt-rewrite` and `video-analysis`. In WorkBuddy, open `/skills` (or ask it to list available skills) and confirm both names appear. If they do not, go back to step 3.

## One-time setup for `video-analysis`

`video-prompt-rewrite` works immediately. `video-analysis` calls a remote API, so it needs two environment variables set **before** WorkBuddy starts:

1. An API key (`sk_...`) — create one in the web app at https://www.xiaohongque.com (the `apikey.create` cloud function).
2. Your backend base URL — the host where `xhq-backend` is deployed, with no trailing slash.

```bash
export XHQ_API_BASE_URL="https://your-backend-host"
export XHQ_AGENT_API_KEY="sk_..."
```

If you launch WorkBuddy from the Finder/app icon rather than from this terminal, `export` will not apply — set the variables in WorkBuddy's settings instead, or launch WorkBuddy from the terminal where you ran `export`. Never put the key in `SKILL.md`, in a script, or in the chat.

Check the backend is reachable first (no key needed):

```bash
curl -sS "$XHQ_API_BASE_URL/api/v1/capabilities"
```

## Usage

Open WorkBuddy in a project where the skills are installed and talk normally.

Want a ready-made file to try? This repo includes `examples/sample_storyboard.md` and its rewritten result `examples/sample_storyboard_rewritten.md`. For example:

```
Rewrite examples/sample_storyboard.md: make it a cinematic night thriller, 12 seconds total, delete the last scene.
```

Or paste your own script — give a script together with the change you want:

```
Rewrite this video script: make it a cinematic night thriller, 12 seconds total.

global:
  style: bright cartoon
  total_duration: 20s
scenes:
  - id: 1
    prompt: "A sunny city street at midday. Mira walks toward a red train station, smiling."
    duration: 20s
    camera: tracking shot
```

The skill writes a new file (for example `script_rewritten.md`) and leaves your input unchanged. For pasted scripts it will ask where to save the result.

Analyze a video:

```
Analyze this video: https://vid-xhq.xiaohongque.com/videos/<userId>/<hash>.mp4
```

It saves `video-analysis.json` and summarizes the shots in chat. For a local file, say "upload and analyze `/path/to/video.mp4`" — the skill uploads it first to get a public URL.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `/skills` does not list them | Start a new session; confirm folder names match the `name:` field in each `SKILL.md` |
| `HTTP 401` | API key missing or wrong, or env vars were set after WorkBuddy started |
| `HTTP 400` | `video_url` must be a public `http(s)` URL |
| `HTTP 502` | Upstream model problem — try again later |
| "Can not find skill" | WorkBuddy has not rescanned; restart it |

## Repository layout

```
skills/
├── video-prompt-rewrite/SKILL.md   # canonical source
└── video-analysis/SKILL.md         # canonical source
```

`.workbuddy/` (local WorkBuddy copies and memory) is ignored by git and is **not** needed for installation. `examples/` is included in the distribution as a sample input and expected output.

## Security

These skills instruct the agent to run Bash/`curl` commands. `video-analysis` uses **your own** API key from environment variables — no key is bundled with this repository. Only install skills from a source you trust.

## License

MIT — see [LICENSE](LICENSE).
