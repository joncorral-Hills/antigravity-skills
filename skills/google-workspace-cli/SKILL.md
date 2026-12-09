---
name: google-workspace-cli
description: "Connect agents to Google Workspace via official OAuth CLIs (gdrive/gdocs/gsheets/gslides/gcalendar or gwscli), not MCP. Use for install, auth, and Drive/Docs/Sheets/Slides/Calendar."
risk: critical
source: "https://antigravity.google/docs/build-with-google.md; https://developers.google.com/workspace/guides/workspace-cli"
---

# Google Workspace via Official CLIs (Not MCP)

Teach agents how to connect to Google Workspace apps (Drive, Docs, Sheets, Slides, Calendar, and optionally Gmail) using **agent skills + CLI tools + OAuth**. This is the pattern used when Antigravity / Cursor / Claude Code / Codex have the Google Workspace skills installed.

**This is not a Google Workspace MCP server.** There is no MCP namespace to authenticate for these tools. Do not invent MCP config for these CLIs. Do not confuse this skill with the Rube MCP skills (`google-drive-automation`, `googlesheets-automation`, `google-calendar-automation`, `gmail-automation`).

## When to Use This Skill

- User asks to connect, install, or authenticate Google Workspace tools for an agent
- User asks to find/list/download Drive files, or edit Docs / Sheets / Slides by ID
- User asks about calendar events, free/busy, or creating meetings via CLI
- Agent needs the operating procedure for `gdrive` / `gdocs` / `gsheets` / `gslides` / `gcalendar` or unified `gwscli`
- User says the agent has "no Google tools" and skills/CLIs may be missing

## When Not to Use

- Pure Rube/Composio MCP Google workflows already chosen by the user — use those automation skills instead
- Raw REST calls or service-account JSON as the default path (CLIs + user OAuth first)
- Non-Workspace tasks (local files only, GitHub, Slack, etc.)

## Mental Model

```
User asks in plain language
        ↓
Agent loads this skill (and/or per-app skills)
        ↓
Agent runs a CLI in the terminal (gdrive / gdocs / gsheets / gslides / gcalendar / gwscli)
        ↓
CLI talks to Google APIs with the user's OAuth token
```

Important facts:

- The agent does not use raw REST or service-account JSON by default.
- Path A: each product has its own CLI binary and skill. Auth is **per CLI** (logging into `gdrive` does not mean `gdocs` is logged in).
- Path B: unified `gwscli` covers Calendar, Chat, Docs, Drive, Gmail, People, Sheets, Slides, Tasks with `gwscli auth …`.
- The human must complete browser OAuth consent once per CLI (or per `gwscli` auth bundle). The agent starts login and surfaces the URL; the human clicks Approve.

## What Each CLI Is For

| App | Skill / CLI | Use when | Do not use for |
| --- | --- | --- | --- |
| Drive | `gdrive` | Find, list, download, upload, move, share, export, comments on files/folders | Editing Doc/Sheet/Slide **contents** |
| Docs | `gdocs` | Read/create/edit Google Docs by document ID | Sheets, Slides, or Drive file ops |
| Sheets | `gsheets` | Read/write ranges, charts, CSV import by spreadsheet ID | Docs, Slides, or Drive file ops |
| Slides | `gslides` | Read/create/edit decks by presentation ID | Docs, Sheets, or Drive file ops |
| Calendar | `gcalendar` | Events, free/busy, RSVP, focus time, working location | Gmail, Chat, Tasks |
| Gmail | optional plugin / `gwscli` | Inbox search, drafts, send | File or calendar ops |

**ID rule:** Docs/Sheets/Slides commands need the file ID from the URL (`/d/<ID>/`). Use `gdrive` (or `gwscli` Drive search) if the user only gave a name.

## Two Supported Install Paths

**Pick one path and stick to it.** Mixing them in the same session confuses agents.

### Path A — Antigravity official Workspace plugins

Recommended when Antigravity / `agy` is available. Plugins ship skills + launcher scripts that download pinned CLI binaries.

1. Install Antigravity CLI if needed (`agy`).
2. Install plugins:

```bash
agy plugin install gdrive
agy plugin install gdocs
agy plugin install gsheets
agy plugin install gslides
agy plugin install gcalendar
# optional:
# agy plugin install gmail
```

Docs: [Build with Google](https://antigravity.google/docs/build-with-google.md), [Plugins](https://antigravity.google/docs/plugins/).

3. Ensure skill folders are visible to the harness:

- Cursor / shared agents: `~/.agents/skills/<name>/` or the harness skill store
- Claude Code: `~/.claude/skills/<name>/`
- Antigravity: plugins under `~/.gemini/config/plugins/` load skills automatically

Each skill directory must contain `SKILL.md` and `scripts/<cli>` (plus `scripts/<cli>.cmd` on Windows).

### Path B — Official Google Workspace CLI (`gwscli`)

Unified binary. Better when Antigravity plugins are not available (for example many cloud agent VMs).

1. Install:

```bash
# macOS / Linux
curl -fsSL https://dl.google.com/workspace-cli/install.sh | bash

# Windows PowerShell
iex ((New-Object Net.WebClient).DownloadString('https://dl.google.com/workspace-cli/install.ps1'))
```

2. Configure OAuth (human completes browser consent; needs a Google Cloud project + **Desktop** OAuth client marked for AI agent use). Quick path:

```bash
# Download client_secret.json from Google Cloud Console (Desktop app + AI agent), then:
gwscli auth setup --oauth_client_file=/path/to/client_secret.json
# Confirm on stdin when prompted (do not run setup headlessly — it blocks on confirmation).

gwscli auth login drive --bundle=readonly   # least-privilege Drive read scopes
# Or: gwscli auth login drive docs sheets slides calendar --bundle=readonly
gwscli auth status
```

Personal-mode shortcut for creating the client: [Google Cloud personal OAuth setup](https://console.cloud.google.com/auth/overview/personal?apis=ws,wsmcp,tasksmcp&clientType=desktop&isAgent=true).

3. Install packaged agent skills into the harness skill folder:

```bash
gwscli skills list
gwscli skills install --dir ~/.agents/skills
# or for Claude Code:
# gwscli skills install --dir ~/.claude/skills
```

4. Start a new agent session so skills are reloaded.

Docs: [Google Workspace CLI](https://developers.google.com/workspace/guides/workspace-cli). Agent install prompt: https://dl.google.com/workspace-cli/INSTALL_PROMPT.md.

## Authentication (Agent Operating Procedure)

Applies to Path A CLIs (`gdrive`, `gdocs`, …). Path B uses `gwscli auth …` with the same browser-consent idea.

### Rules

1. `<cli> auth status` is the **only** reliable login check. Do not search the filesystem for tokens, check env vars, or infer login from another CLI.
2. Never ask the human to run the CLI themselves for routine work. They usually cannot see the agent PATH. The agent runs it.
3. First call in a session for a given CLI: run the skill's launcher script with `auth status` (registers the binary on PATH and downloads it if needed).

### Login sequence (Path A)

```bash
# 1. Register + check (use the skill's script path the first time)
<path/to/skill>/scripts/gdrive auth status

# 2. If not logged in, start login as a background/long-running command
gdrive auth login
# Read the printed authorization URL from the command log.
# Open it in the user's browser (or paste the link to them).
# Stop and wait until they approve.

# 3. Confirm
gdrive auth status   # expect "Logged in"
```

Repeat per CLI the user actually needs (`gdocs`, `gsheets`, `gslides`, `gcalendar`).

Windows PowerShell:

```powershell
& "<path\to\skill>\scripts\gdrive.cmd" auth status
```

### What the human must do

- Click through Google's OAuth consent in a browser that can reach the local callback (usually localhost).
- For Path B / org accounts: create or choose a Google Cloud project, enable required APIs, register a Desktop OAuth client marked for AI agent use, then run `gwscli auth setup` / `auth login` themselves if the agent cannot complete interactive setup.
- Org admins may block project creation or certain scopes. That is an IT policy issue, not an agent bug.

## How the Agent Should Call the Tools

### Command shape (Path A)

Every product CLI splits into:

- `readonly …` — list, search, read, export (safe default)
- `mutate …` — create, edit, delete, share, RSVP

Examples:

```bash
gdrive readonly search --name-contains "Q3 plan"
gdrive readonly export FILE_ID /tmp/doc.md --format md

gdocs readonly read DOCUMENT_ID
gdocs mutate import-md DOCUMENT_ID /tmp/draft.md

gsheets readonly read SPREADSHEET_ID 'Sheet1!A1:D10'
gsheets mutate write SPREADSHEET_ID 'Sheet1!A1' "Value"

gslides readonly read PRESENTATION_ID
gcalendar readonly events --date 2026-04-09 --max 50 --json
gcalendar mutate create --title "Sync" --start 2026-04-09T10:00:00-05:00 --end 2026-04-09T10:30:00-05:00
```

Discover exact flags with `<cli> --help` or `<cli> <namespace> <command> --help`. Prefer `--json` when parsing output.

For Path B, use `gwscli --help` and the product subcommands; same safety defaults apply.

### Tool choice cheat sheet

| User says | Agent does |
| --- | --- |
| "What's in this Drive folder?" | `gdrive readonly ls` / `tree` |
| "Summarize this Doc" | extract ID → `gdocs readonly …` |
| "Update cell B2" | `gsheets mutate write …` |
| "Add a slide" | `gslides mutate add-slide …` |
| "Am I free Thursday?" | `gcalendar readonly events` + `freebusy` |
| "Find the budget sheet then update it" | `gdrive` search → then `gsheets mutate` |

## Safety Defaults (Non-Negotiable)

- Prefer `readonly` unless the user explicitly asked for a change.
- Never trash, delete, empty-trash, publicly share (`--type anyone`), or send calendar invites/emails unless the user clearly asked.
- Calendar writes can email guests. Confirm title, time, and attendees before `mutate create` / `update` / `delete`. Check `readonly freebusy` / `readonly events` first.
- Do not widen sharing to a domain or "anyone with the link" on the agent's initiative.
- Destructive commands often need `--confirm`. Still ask the user first.
- Edits in Docs/Sheets/Slides are live immediately for collaborators. Prefer in-place edits over creating replacement files that break links and comments.

## Example (Copy-Paste Smoke Test)

After install, ask the agent (or run):

```bash
# Path A
gdrive auth status
gdrive readonly search --max 5 --json

# Path B
gwscli auth status
gwscli --help
```

Human checklist:

1. Install Path A plugins or Path B `gwscli` + skills.
2. Confirm skill folders exist where the harness looks (`SKILL.md` present).
3. Open a **new** chat/session after installing skills.
4. Ask: "Check gdrive auth status and log me in if needed."
5. Complete browser consent when the agent pastes a URL.
6. Smoke test: "List the 5 most recent files in my Drive."

If the agent says it has no Google tools: skills are not installed or not loaded. Fix the skill path; do not invent MCP config for these CLIs.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `command not found: gdrive` | Launcher never registered / wrong PATH | Run `<skill>/scripts/gdrive auth status` once from the agent shell |
| Auth URL opens but login fails | Remote/SSH session without localhost callback | Run `auth login` on the local machine, or follow headless auth docs for `gwscli` |
| Logged in for Drive but Docs fails | Separate OAuth per CLI | Run `gdocs auth login` |
| Org blocks consent / project create | Workspace admin policy | Use an allowed Cloud project; ask IT to enable APIs / OAuth client for agents |
| Agent ignores skills | Skills installed after session start | New session; verify harness skill directory |
| Wrong product CLI used | Ambiguous request | Drive for files; product CLI for content |

## Limitations

- Does not ship CLI binaries inside this repository; install Path A plugins or Path B `gwscli`.
- Remote/cloud agents often cannot complete localhost OAuth; human may need a local terminal.
- Per-CLI auth on Path A means multiple consent flows.
- Gmail is optional and may require extra plugin or `gwscli` scopes.
- Not a substitute for the Rube MCP Google automation skills when that stack is already in use.

## Canonical Sources

- Antigravity Build with Google: https://antigravity.google/docs/build-with-google.md
- Antigravity Plugins: https://antigravity.google/docs/plugins/
- Google Workspace CLI: https://developers.google.com/workspace/guides/workspace-cli
- gwscli agent install prompt: https://dl.google.com/workspace-cli/INSTALL_PROMPT.md
