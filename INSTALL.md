# Install instructions for agents

If a user asks you to install these skills from this repository, follow these steps. You may fetch this file from the repository if you were given its URL.

## What to install

The repository contains a `skills/` directory with two folders:

- `skills/video-prompt-rewrite/`
- `skills/video-analysis/`

Each folder contains a `SKILL.md`. Copy **both** folders — do not rename them, because each folder name must equal the `name:` field in its `SKILL.md`.

## Pick the skills directory for the agent you are running in

| Agent | Project-level | User-level |
|---|---|---|
| WorkBuddy | `.workbuddy/skills/` | `~/.workbuddy/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.cursor/skills/` |
| Gemini CLI | `.agents/skills/` or `.gemini/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `.agents/skills/` or `.github/skills/` | `~/.copilot/skills/` |

If unsure, use `.agents/skills/` — it is the most widely shared project-level path.

## Steps

1. Get the repository files. Download the ZIP from GitHub and unzip it, or clone the repository into a temporary directory if git is available.
2. Create the target skills directory if needed.
3. Copy `skills/video-prompt-rewrite` and `skills/video-analysis` into that directory.
4. Verify both `SKILL.md` files are present and their `name:` fields match the folder names.
5. Tell the user to restart the agent or start a new session — skills are scanned at startup.
6. Tell the user how to invoke them: `/video-prompt-rewrite` and `/video-analysis` in WorkBuddy, Claude Code, and Cursor; `$video-prompt-rewrite` and `$video-analysis` in Codex.

## Optional setup

`video-prompt-rewrite` needs no setup. `video-analysis` calls a remote API and needs two environment variables set before the agent starts:

```
XHQ_API_BASE_URL   # backend base URL, no trailing slash
XHQ_AGENT_API_KEY  # Bearer API key (sk_...)
```

Ask the user whether they want to configure these now. Never write the key into a file or ask the user to paste it into chat.

## Notes

Do not modify the `SKILL.md` contents during installation. Installing the skills does not configure the API connection.
