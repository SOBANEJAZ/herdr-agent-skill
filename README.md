# Herdr Control Skill

An agent skill (`herdr-control`) for controlling Herdr workspaces, tabs, panes, and coding agents through the `herdr` CLI.

Verified against **Herdr 0.9.5** (`herdr --skill` and the official `v0.9.5` CLI Reference and Agent Automation docs).

## Coverage

- **Strict context guard**: verifies `HERDR_ENV=1`, uses `HERDR_WORKSPACE_ID`/`HERDR_TAB_ID`/`HERDR_PANE_ID` and `--current`, avoids UI-focused fallbacks, and refreshes live state after pane moves.
- **Direct layout operations**: renames the current tab, pane, or workspace without unnecessary agent listing.
- **Agent coordination**: disambiguates agents by explicit `pane_id` or unique live alias (`name`), submits self-contained prompts with `--wait --timeout`, interprets `idle`/`done`/`working`/`blocked`/`unknown` accurately, and prevents blind duplicate retries.
- **Isolated command runners**: creates background tabs or panes with `--no-focus`, parses returned creation IDs, uses per-run completion markers with `pane wait-output --regex` (or `--match`), verifies actual exit codes, and cleans up only resources created for the task.
- **Advanced reference** ([references/advanced.md](references/advanced.md)): saved SSH `--machine` forwarding, `pane move` handle updates, alternate-screen read limits and file fallback, socket/permission/version diagnostics, and version-pinned documentation links.

## Requirements

- `herdr` `0.9.5` (or compatible) installed on `PATH`.
- Agent running inside a Herdr-managed pane (`HERDR_ENV=1`).

## Installation

Copy or clone this skill directory (`SKILL.md` and `references/`) into your agent skills path as `herdr-control`:

```bash
git clone https://github.com/SOBANEJAZ/herdr-agent-skill.git ~/.agents/skills/herdr-control
```

If your agent environment symlinks `~/.codex/skills/herdr-control` (or another tool's skills folder) to `~/.agents/skills/herdr-control`, keeping `SKILL.md` and `references/` in `~/.agents/skills/herdr-control` updates all linked consumers together.

## Quick start

Rename the current tab directly:

```bash
herdr tab rename "$HERDR_TAB_ID" "Neck Labels"
```

List live agents with stable targets (`pane_id` and `name`):

```bash
herdr agent list
```

Run a command in an isolated background tab with a per-run marker and exit code check:

```bash
tab_json=$(herdr tab create --workspace "$HERDR_WORKSPACE_ID" --cwd "$PWD" --no-focus --label test-runner)
tab_id=$(printf '%s\n' "$tab_json" | python3 -c "import json,sys; print(json.load(sys.stdin)['result']['tab']['tab_id'])")
pane_id=$(printf '%s\n' "$tab_json" | python3 -c "import json,sys; print(json.load(sys.stdin)['result']['root_pane']['pane_id'])")
run_id="run-$(date +%s)-$$"
herdr pane run "$pane_id" 'bun test; rc=$?; printf "\n__HERDR_DONE_'"$run_id"'=%d\n" "$rc"'
herdr pane wait-output "$pane_id" --regex "^__HERDR_DONE_${run_id}=[0-9]+$" --timeout 120000
herdr pane read "$pane_id" --source recent-unwrapped --lines 120
herdr tab close "$tab_id"
```

## Source and upstream references

- Installed CLI baseline: `herdr --skill` and `herdr --help` (Herdr `0.9.5`)
- Docs index: [herdr.dev/llms.txt](https://herdr.dev/llms.txt)
- Upstream skill (`v0.9.5`): [skills/herdr/SKILL.md](https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/skills/herdr/SKILL.md)
- CLI reference (`v0.9.5`): [cli-reference.mdx](https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/cli-reference.mdx)
- Agent automation (`v0.9.5`): [agent-automation.mdx](https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/agent-automation.mdx)

See [SKILL.md](SKILL.md) for full workflows and [references/advanced.md](references/advanced.md) for edge cases.
