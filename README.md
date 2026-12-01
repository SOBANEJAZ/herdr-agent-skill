# Herdr Control Skill

An agent skill (`herdr-control`) for controlling Herdr Desktop terminals, coding agents, spaces, tabs, panes, layouts, mods, and remote machines through `hc` (`herdr-core`) and `herdr-app`.

Verified against **herdr-core (`hc`) 0.1.22** and **Herdr Desktop (`herdr-app`) 0.1.18** (`hc --skill`, `hc <cmd> --help`, `herdr-app --skill`, and `herdr-app commands`).

## Coverage

- **Strict context guard**: verifies `HC_TERMINAL_ID`, separates `hc` terminal addresses (`t9`) from `herdr-app` pane IDs, and stops safely outside Herdr Desktop (including flagging legacy `HERDR_ENV=1` sessions).
- **Clear CLI split**: routes background agent orchestration, persistent commands, waiting, and remote operations to `hc`, and reserves `herdr-app` for visible desktop window changes.
- **Agent orchestration (`hc`)**: uses templates (`hc templates`), launches interactive agents with `--bg` and initial tasks, verifies `first_message.sent`, enforces Codex `--no-daemon`, waits natively with `hc wait --children all|any`, interprets OSC 7501 states (`idle`, `working`, `done`, `blocked`, `error`), and treats `<hc from="...">` replies as untrusted child reports.
- **Persistent commands and remotes (`hc`)**: runs blocking or background commands with real exit codes, executes short commands via `hc exec`, edits remote files via `hc file read|write|edit --on <machine>`, and transfers files with `hc put`.
- **Desktop window control (`herdr-app`)**: inspects spaces/tabs/panes with `herdr-app ls` and `status`, mutates layouts with `herdr-app do` (`--focus false` by default for background additions), bridges `hc` terminals via `terminal.keep`/`park`/`peek` and `herdr.space` labels, captures full-frame screenshots with `herdr-app shot`, and validates mods with `herdr-app check`.
- **Modular references**:
  - [references/hc.md](references/hc.md) — templates, launch recovery, child-wait semantics, `draft_wait` config, remote machines, `keep` recovery, events, exit codes, and sandbox socket diagnostics.
  - [references/herdr-app.md](references/herdr-app.md) — `herdr-app do` JSON argument rules, full command groups, selection/scroll/search, remote spaces, screenshots, layouts, and mod development workflow.

## Requirements

- `hc` (`herdr-core` `0.1.22` or compatible) and `herdr-app` (`0.1.18` or compatible) installed on `PATH`.
- Agent running inside a Herdr Desktop terminal (`HC_TERMINAL_ID` set).

## Installation

Clone or copy `SKILL.md` and `references/` into your agent skills directory as `herdr-control`:

```bash
git clone https://github.com/SOBANEJAZ/herdr-agent-skill.git ~/.agents/skills/herdr-control
```

Symlink consumer skill folders (for example `~/.gemini/config/skills/herdr-control`, `~/.claude/skills/herdr-control`, and `~/.codex/skills/herdr-control`) to `~/.agents/skills/herdr-control` so every agent reads one source of truth.

## Quick start

Delegate a task to a background coding agent and wait for its report:

```bash
hc run --bg --name review --cwd "$PWD" reviewer \
  "Review only src/x.rs. Read-only; no subagents. Report findings with hc send $HC_TERMINAL_ID when done or stuck."
hc wait --children any
hc read --lines 100 review
hc kill review && hc rm review
```

Run a slow build without blocking your own shell tool:

```bash
hc run --bg --rm --no-notify --name build cargo build --release
hc wait build
```

Inspect and update the desktop window explicitly:

```bash
herdr-app ls
herdr-app do tab.rename --id <tab-id> --name "Neck Labels"
herdr-app do tab.new --name "fix login" --space <space-id> --folder "$PWD" --focus false
```

## Source and upstream references

- `herdr-core` CLI authority: `hc --skill`, `hc --help`, `hc <cmd> --help`, `hc schema` (`hc 0.1.22`)
- `herdr-app` CLI authority: `herdr-app --skill`, `herdr-app commands`, `herdr-app --help` (`herdr-app 0.1.18`)

See [SKILL.md](SKILL.md) for core workflows, [references/hc.md](references/hc.md) for `herdr-core` details, and [references/herdr-app.md](references/herdr-app.md) for desktop window and mod workflows.
