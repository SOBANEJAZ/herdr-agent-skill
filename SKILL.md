---
name: herdr-control
description: "Control Herdr terminal workspaces, tabs, panes, and coding agents from the CLI. Use only when the user explicitly mentions Herdr or asks for a Herdr operation: renaming the current tab, pane, or workspace; inspecting layout, panes, tabs, workspaces, or agent state; reading pane or agent logs; running commands in Herdr panes or tabs; starting, messaging, or coordinating other Herdr agents; or targeting saved --machine remotes. Do not invoke Herdr merely because a task involves arbitrary tests, builds, background commands, or delegation. Requires HERDR_ENV=1."
---

# herdr-control

Control the current Herdr session (`herdr` 0.9.5 CLI over its local socket API) without touching the TUI. For known single-step operations, run the command directly instead of enumerating unrelated command groups or listing agents.

## 1. Verify Herdr context

Run this guard before any control command:

```bash
test "${HERDR_ENV:-}" = 1
```

If the check fails, tell the user you are not running inside a Herdr-managed pane and stop. Do not inspect or control a UI-focused Herdr session from outside Herdr.

Inside a Herdr pane, the environment exposes your launch-time handles:

```bash
printf '%s\n' "$HERDR_WORKSPACE_ID" "$HERDR_TAB_ID" "$HERDR_PANE_ID"
```

- Prefer `--current` on pane commands that target the calling pane (`pane current`, `pane layout`, `pane split`).
- Pass explicit IDs (`$HERDR_TAB_ID`, `$HERDR_WORKSPACE_ID`, `$HERDR_PANE_ID`, or IDs parsed from JSON responses). Avoid omitting targets where Herdr falls back to the UI-focused pane or active workspace, which can belong to the user or another client.
- Inherited `HERDR_TAB_ID` and `HERDR_WORKSPACE_ID` can become stale if your pane was moved to another tab or workspace. After a move (or whenever live location matters), refresh with `herdr pane current --current`.

## 2. Common recipes

### Rename the current tab, pane, or workspace

No `agent list` is needed when renaming your own context:

```bash
herdr tab rename "$HERDR_TAB_ID" "Neck Labels"
herdr pane rename "$HERDR_PANE_ID" "Runner"
herdr workspace rename "$HERDR_WORKSPACE_ID" "Project API"
```

If this pane may have moved since startup, read live `tab_id` / `workspace_id` from `herdr pane current --current` first.

### List and disambiguate live agents

Most control commands return JSON. Parse it with `python3` or `jq`:

```bash
herdr agent list | python3 -c "
import json, sys
for a in json.load(sys.stdin)['result']['agents']:
    print(a['pane_id'], a.get('name') or '-', a['agent_status'], a.get('display_agent') or a.get('agent'), a['cwd'])
"
```

Valid `<target>` values for `herdr agent ...` are strictly:
- An explicit `pane_id` currently hosting the agent (for example `w9:pD`), or
- A unique live agent alias (`name`, matching `[a-z][a-z0-9_-]{0,31}`, set via `agent start` or `agent rename`).

`display_agent` is only a display label, not a unique stable target. Bare agent-kind labels (`codex`, `claude`) and `terminal_id` values are rejected. If several agents match a user's description, disambiguate using `name`, `pane_id`, `workspace_id`, `tab_id`, `cwd`, `foreground_cwd`, `terminal_title`, or `agent read --source visible` — or ask the user. Never guess from arbitrary `cwd` matches or 1-based list order.

### Prompt an existing agent and wait

```bash
herdr agent prompt <target> '<PROMPT>' --wait --timeout 120000
```

- Check `herdr agent get <target>` first if state is uncertain. A `blocked` agent rejects prompts with `agent_blocked` without writing input.
- For normal work, `--wait --timeout <ms>` is sufficient: when starting from a non-working state, Herdr waits up to 5000 ms for observed `working` or `blocked` activity, then waits for the first settled state (`idle`, `done`, or `blocked`). Do not pass `--until` just to repeat those defaults.
- Use `--until <status>` (repeatable) only for intentional state-specific workflows:
  - `--until working` confirms the agent started working; it does **not** wait for completion.
  - `--until blocked` waits for an approval or question UI.
- Always pass `--timeout <ms>`; omitting it allows an indefinite wait.
- Never blindly retry after `timeout` or `agent_prompt_stalled`: the prompt may already have been delivered. Inspect `agent get` and `agent read` first.

**Self-contained prompt recipe** (the target agent has no context from your session):
1. First line: the exact task (`Do ONLY this: ...`) plus any user-requested model, effort, or topology.
2. Full evaluated state as numbered facts: paths, URLs, commit SHAs, decisions, environment details.
3. Explicit guards: off-limits files or directories, secrets never to commit, and pre-existing uncommitted changes to preserve.
4. Expected final report: exact status line, changed paths, or diff summary to return.
5. If the target agent must update existing repo docs (such as `AGENTS.md`), instruct it to read the current file first and reconcile rather than duplicate or contradict it.

### Read output and interpret states

Unlike most Herdr commands, `herdr agent read` and `herdr pane read` print **UTF-8 terminal text directly** to stdout (ANSI stripped by default; add `--format ansi` or `--ansi` when styling matters).

```bash
herdr agent get <target>                                                # JSON state
herdr agent read <target> --source recent-unwrapped --lines 120         # logs and transcripts
herdr agent read <target> --source visible                              # live UI or approval prompt
herdr agent wait <target> --timeout 120000                              # wait for idle/done/blocked
```

| State | Meaning and action |
| --- | --- |
| `idle` | Ready for input and marked seen on the server. |
| `done` | Idle and not yet marked seen on the server. Explicit `pane focus` / `agent focus` marks it seen; `read`, `get`, and `list` do **not**. TUI Done badges are tracked per client. |
| `working` | Active turn in progress. Note: `agy` and `grok` can report `idle` while background tasks or subagents still run. |
| `blocked` | Herdr recognized an approval or question UI (not merely "stuck"). Inspect with `--source visible` and surface it to the user. Never approve or answer blocked dialogs automatically. |
| `unknown` | An agent is present, but Herdr cannot classify it confidently. Never treat `unknown` as proof of completion. |

Choose the read source for the job:
- `recent-unwrapped`: recent output with soft wraps joined (default choice for logs and transcripts; default 80 rows when `--lines` is omitted).
- `visible`: current rendered viewport (best for interactive UIs and approval prompts).
- `recent`: recent output with terminal soft wraps.
- `detection`: plain-text bottom-buffer snapshot used by agent detection.

Alternate-screen rows (such as Claude Code or OpenCode transcripts) do not enter ordinary host scrollback. See [references/advanced.md](references/advanced.md) for alternate-screen history limits and the temporary-file fallback.

### Start a new coding agent

Distinguish launching a coding agent from running a shell command: `agent start` activates an existing interactive shell pane and never creates layout.

Default to a sibling pane in the current tab and `$PWD` unless the user requested a new tab, workspace, or directory. Check pane geometry with `herdr pane layout --pane "$HERDR_PANE_ID"` (split wide panes `right`, tall/narrow panes `down`), keep focus unchanged, and honor the user's requested agent kind, model, and effort:

```bash
split_json=$(herdr pane split --current --direction right --cwd "$PWD" --no-focus)
pane_id=$(printf '%s\n' "$split_json" | python3 -c "import json,sys; print(json.load(sys.stdin)['result']['pane']['pane_id'])")
herdr agent start reviewer --kind codex --pane "$pane_id" -- -m gpt-5.4
```

Run `herdr agent` to verify supported `--kind` values on the installed binary. Pass native agent CLI arguments only after `--`.

### Run a shell command in an isolated pane or tab

Use the pane surface for ordinary commands, test suites, and servers (when the user asked to run them in Herdr). Capture IDs from creation JSON instead of guessing:
- `herdr workspace create ...` → `.result.workspace.workspace_id`, `.result.tab.tab_id`, `.result.root_pane.pane_id`
- `herdr tab create ...` → `.result.tab.tab_id`, `.result.root_pane.pane_id`
- `herdr pane split ...` → `.result.pane.pane_id`

`herdr pane run` queues command text plus Enter atomically; success proves **admission only**, not completion or exit status. `herdr pane wait-output` requires `--match <text>` or `--regex <pattern>` and checks existing scrollback immediately, so a generic token like `PASS` can match stale output or the echoed command. Always use a **per-run marker** and capture the **actual exit code**:

```bash
tab_json=$(herdr tab create --workspace "$HERDR_WORKSPACE_ID" --cwd "$PWD" --no-focus --label test-runner)
tab_id=$(printf '%s\n' "$tab_json" | python3 -c "import json,sys; print(json.load(sys.stdin)['result']['tab']['tab_id'])")
pane_id=$(printf '%s\n' "$tab_json" | python3 -c "import json,sys; print(json.load(sys.stdin)['result']['root_pane']['pane_id'])")

run_id="run-$(date +%s)-$$"
herdr pane run "$pane_id" 'bun test; rc=$?; printf "\n__HERDR_DONE_'"$run_id"'=%d\n" "$rc"'
wait_json=$(herdr pane wait-output "$pane_id" --regex "^__HERDR_DONE_${run_id}=[0-9]+$" --timeout 120000)
herdr pane read "$pane_id" --source recent-unwrapped --lines 120
# Verify exit code from wait_json['result']['matched_line'] ends with '=0'
herdr tab close "$tab_id"
```

Because the echoed command contains `%d` and a leading shell prompt, `^__HERDR_DONE_<run_id>=[0-9]+$` matches only the actual printed completion line. Check that the parsed exit code is `0` before reporting success.

## 3. Core model

| Entity | Handle | Role |
| --- | --- | --- |
| Persistent session | `--session <name>` | Independent Herdr server instance (`default` or named). |
| Workspace | `w1` | Top-level project context holding one or more tabs. |
| Tab | `w1:t1` | Terminal layout inside a workspace. |
| Pane | `w1:p1` | Raw terminal/shell; exists with or without a coding agent. |
| Agent alias | `reviewer` | Unique live name for the current agent occupant of a pane; cleared when the agent exits, is released, or is replaced. |

IDs and live agent names are scoped to **one server**. Selecting another machine in the TUI never retargets CLI commands. For saved SSH machines, prefix discovery and every subsequent command with `herdr --machine <label-or-id> ...` and use remote IDs exclusively (never local IDs or `--current`).

## 4. Safety rules

- **No sandbox bypass**: Never use host Herdr panes or tabs to work around sandbox, filesystem, network, or permission restrictions.
- **Keep user focus**: Pass `--no-focus` on background `workspace create`, `tab create`, `pane split`, and `pane move` unless the user asked to focus the new target.
- **Preserve cwd and quoting**: Pass `--cwd "$PWD"` (or the requested path) explicitly and quote prompts, paths, and shell commands safely.
- **Clean up only what you created**: Close only panes, tabs, or workspaces created for the current task. Never close pre-existing user panes or your own running pane. Never add `workspace close --group` merely to bypass `workspace_group_close_required`.
- **Never stop servers to fix errors**: Do not run `herdr server stop`, kill Herdr processes, or alter socket permissions to resolve CLI errors.
- **Do not probe mutating commands**: Run `herdr <group>` or `herdr <group> <subcommand> --help` for syntax. Never run bare `herdr` (opens the TUI) or omit arguments on mutating subcommands like `herdr workspace create` (executes with defaults).

## 5. CLI authority and advanced reference

The installed binary is the authority for syntax (`herdr --version`, `herdr <group>`, `herdr <group> <subcommand> --help`), and `herdr --skill` prints the release-matched upstream skill baseline.

Read [references/advanced.md](references/advanced.md) when you need:
- Saved SSH `--machine` forwarding rules and limitations
- `pane move` ID transitions and stale environment handling
- Alternate-screen history recovery and temporary-file fallback
- Socket, permission, or client/server version diagnostics
- Version-pinned upstream documentation URLs (Herdr 0.9.5)
