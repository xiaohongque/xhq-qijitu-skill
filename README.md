# xhq-qijitu-skill

Two Agent Skills for video prompt scripts and video analysis. They use the standard `SKILL.md` format and work with WorkBuddy, Codex/ChatGPT, Claude Code, Cursor, Gemini CLI, GitHub Copilot, and other skills-compatible agents.

## Skills

| Skill | What it does |
|---|---|
| `video-prompt-rewrite` | Rewrites an existing video-generation prompt script to your demand, writes the result to a **new** file, and leaves the original untouched. |
| `video-analysis` | Accepts a public MP4 URL or a local video file, uploads it if needed, and calls the xhq-backend HTTP API for a structured shot-by-shot breakdown. |

## Install

### Easiest: let your agent do it

Paste this to your agent:

```
Read https://github.com/xiaohongque/xhq-qijitu-skill/blob/main/INSTALL.md and follow the instructions to install the skills.
```

The agent will find the right skills directory for itself, copy both skills, and verify them. No terminal needed.

### No terminal: download the ZIP

1. On the GitHub repo page, click **Code → Download ZIP**.
2. Unzip the file.
3. Copy the two folders inside `skills/` into your agent's skills directory (see below).

### Advanced: git clone

```bash
git clone https://github.com/xiaohongque/xhq-qijitu-skill/ xhq-qijitu-skill
cd xhq-qijitu-skill
```

You should see a `skills/` directory containing two subfolders.

### Pick your agent's skills directory

Copy **both** folders from `skills/` into the directory your agent reads:

| Agent | Project-level | User-level |
|---|---|---|
| WorkBuddy | `.workbuddy/skills/` | `~/.workbuddy/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| ChatGPT | Install as a plugin (see step 3) | — |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.cursor/skills/` |
| Gemini CLI | `.agents/skills/` or `.gemini/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `.agents/skills/` or `.github/skills/` | `~/.copilot/skills/` |

`.agents/skills/` is the most widely shared project-level path — use it when unsure. The old `~/.codex/skills/` still loads in Codex but is deprecated.

WorkBuddy example:

```bash
mkdir -p /path/to/your/project/.workbuddy/skills
cp -R skills/video-prompt-rewrite skills/video-analysis /path/to/your/project/.workbuddy/skills/
```

Codex example:

```bash
mkdir -p .agents/skills
cp -R skills/video-prompt-rewrite skills/video-analysis .agents/skills/
```

Keep the folder names unchanged — each must match the `name:` field inside its `SKILL.md`.

### Or install as a plugin

This repo includes `plugin.json` (Agent Plugins 1.0) and a Codex compatibility manifest at `.codex-plugin/plugin.json`. Compatible clients — VS Code, Cursor, GitHub Copilot, ChatGPT, Codex, Kiro — can install this directory as a plugin, which loads both skills from `skills/`.

Installing the plugin does **not** configure the API connection in the next section.

### Restart the agent

Skills are scanned at startup. Restart your agent, or start a new session.

### Verify the install

List the target directory to confirm both folders are there. In the agent, ask it to list available skills, or invoke one explicitly:

- WorkBuddy / Claude Code / Cursor: `/video-prompt-rewrite` or `/video-analysis`
- Codex: `$video-prompt-rewrite` or `$video-analysis`

## One-time setup for `video-analysis`

`video-prompt-rewrite` works immediately. `video-analysis` calls a remote API, so it needs two environment variables set **before** the agent starts:

1. An API key (`sk_...`) — create one in the web app at https://www.xiaohongque.com (the `apikey.create` cloud function).
2. Your backend base URL — the host where `xhq-backend` is deployed, with no trailing slash.

```bash
export XHQ_API_BASE_URL="https://your-backend-host"
export XHQ_AGENT_API_KEY="sk_..."
```

If you launch a desktop agent from the Finder/app icon rather than from this terminal, `export` will not apply — set the variables in the agent's settings instead, or launch it from the terminal where you ran `export`. Never put the key in `SKILL.md`, in a script, or in the chat.

Check the backend is reachable first (no key needed):

```bash
curl -sS "$XHQ_API_BASE_URL/api/v1/capabilities"
```

## Usage

Open your agent in a project where the skills are installed and talk normally.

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

It saves `video-analysis.json` and summarizes the shots in chat. For a **local file**, say "upload and analyze `/path/to/video.mp4`": the skill first calls `POST /api/v1/upload` (multipart field `file`, Bearer key), takes the returned public URL, and only then calls `POST /api/v1/video-analysis`. The upload detects the type from the file bytes and limits videos to 100MB.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Skills list does not show them | Start a new session; confirm folder names match the `name:` field in each `SKILL.md` |
| `HTTP 401` | API key missing or wrong, or env vars set after the agent started |
| `HTTP 400` | `video_url` must be a public `http(s)` URL |
| `HTTP 502` | Upstream model problem — try again later |
| Skill not found when invoked | The agent has not rescanned; restart it |

## Repository layout

```
skills/
├── video-prompt-rewrite/SKILL.md   # canonical source
└── video-analysis/SKILL.md         # canonical source
plugin.json                         # Agent Plugins 1.0 manifest
.codex-plugin/plugin.json           # Codex plugin compatibility manifest
INSTALL.md                          # agent-readable install steps
```

`.workbuddy/` (local WorkBuddy copies and memory) is ignored by git and is **not** needed for installation. `examples/` is included in the distribution as a sample input and expected output.

## Documentation site

`index.html` is a self-contained static site for this project. To publish it with GitHub Pages:

1. Push this repo to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`.
4. Save. The site will be available at `https://xiaohongque.github.io/xhq-qijitu-skill/`.

No build step is needed — every push to `main` republishes the site.

## Security

These skills instruct the agent to run Bash/`curl` commands. `video-analysis` uses **your own** API key from environment variables — no key is bundled with this repository. Only install skills from a source you trust.

## License

MIT — see [LICENSE](LICENSE).
