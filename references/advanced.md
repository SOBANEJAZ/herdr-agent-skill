# Herdr Advanced Reference

Load this file only when handling remote `--machine` targets, pane moves, alternate-screen read limits, socket/version errors, or upstream documentation lookups.

## Contents

1. [Saved SSH machines (`--machine`)](#1-saved-ssh-machines---machine)
2. [Pane moves and stale environment variables](#2-pane-moves-and-stale-environment-variables)
3. [Alternate-screen history reads and file fallback](#3-alternate-screen-history-reads-and-file-fallback)
4. [Socket, permission, and version diagnostics](#4-socket-permission-and-version-diagnostics)
5. [Version-pinned CLI and documentation fallback](#5-version-pinned-cli-and-documentation-fallback)

## 1. Saved SSH machines (`--machine`)

IDs (`w1:p1`) and live agent aliases (`reviewer`) are scoped to one Herdr server. Two servers can hold identical pane IDs or agent names. Selecting a machine in the Herdr TUI does not retarget CLI commands in your pane.

To control a saved SSH machine, pass the same global `--machine <label-or-id>` prefix on discovery and every subsequent command:

```bash
herdr machine list --json
herdr --machine "Build machine" agent list
herdr --machine "Build machine" pane list
herdr --machine "Build machine" agent prompt <remote-target> "Report current status." --wait --timeout 120000
```

Key constraints:
- `<label-or-id>` must be an enabled saved profile ID or a unique, case-sensitive label — not an arbitrary SSH hostname.
- Never combine `--machine` with `--session` or `--remote`.
- Discover IDs on the target machine; inherited local `HERDR_*` IDs and `--current` never identify remote panes.
- Remote worktree paths must be absolute, `~`, or start with `~/`. Plugin link paths must be absolute.
- Forwarding requires a running, API-compatible remote server; it never installs, starts, or restarts a server and never falls back to Local.
- A connection failure does not prove a mutation was skipped — inspect remote state before retrying.
- Only add, remove, enable, or disable machine profiles when the user asks. Do not run `herdr machine reconnect` for the user (it requires interactive SSH auth). Use `herdr machine status [<label-or-id>] --json` to diagnose failures.

## 2. Pane moves and stale environment variables

Herdr injects `HERDR_WORKSPACE_ID`, `HERDR_TAB_ID`, and `HERDR_PANE_ID` when a pane process starts. Moving a pane does **not** update those inherited variables inside already-running processes:

- A cross-workspace `herdr pane move` assigns a new workspace-qualified `pane_id`.
- Continue addressing the moved pane with `.result.move_result.pane.pane_id` (or its live agent name). The prior ID is reported at `.result.move_result.previous_pane_id`.
- Herdr retains the old pane ID as an alias for that terminal so `--current` inside the moved process still resolves, but inherited `HERDR_TAB_ID` and `HERDR_WORKSPACE_ID` are stale.
- Always refresh live handles before using tab or workspace IDs after a move:

```bash
herdr pane current --current
```

- A live agent name continues to resolve after a move, but an in-flight `agent wait` ends with `agent_not_running`.

## 3. Alternate-screen history reads and file fallback

Full-screen agents (such as Claude Code and OpenCode) render transcripts in the terminal's alternate screen rather than ordinary host scrollback.

- For an **idle**, recognized agent at the bottom of its transcript, `herdr agent read` (or `herdr pane read`) with `--source recent` or `--source recent-unwrapped` and `--lines N` automatically pages application-owned history and restores the viewport.
- Reads remain passive for `visible`, `detection`, ANSI (`--ansi` / `--format ansi`), manually scrolled panes, direct attachments, output waits, and apps without mouse-wheel reporting.
- An explicit `agent read --lines N` requiring alternate-screen history returns `agent_not_idle` while the agent is `working`, `blocked`, or `unknown`. Wait until `idle`/`done`, or read `--source visible`.
- Not every application or long response can be recovered through scrollback.

**Temporary-file fallback** (use only after a larger `recent-unwrapped` read still misses the completed response — never request file output in the initial prompt):
1. Ask the agent to write its full response as Markdown in a temporary directory and reply only with the file path.
2. Wait for the agent to settle, read the path from its reply, and read that file on the same machine.

## 4. Socket, permission, and version diagnostics

Inspect local client and server health with:

```bash
herdr status --json
```

Common failure modes and safe responses:
- **Socket unreachable or permission denied**: Check `HERDR_SOCKET_PATH` and `herdr status --json`. Inside a restricted sandbox, socket access outside the workspace may be blocked, causing `herdr status` to report `server.running: false` even when the host Herdr server is running. Report the exact error to the user; do not restart servers, change file permissions, or bypass sandbox restrictions.
- **Client/server version or protocol mismatch**: Client and server versions can diverge after an upgrade (`herdr status --json` shows both). Missing methods (such as `agent.explain` on an older server) are not permission to stop or restart the server — report the mismatch and let the user handle the upgrade or handoff.
- **Exit codes**: Server errors and timeouts print JSON on `stderr` and exit with status `1`. Invalid CLI syntax exits with status `2`.
- **Worktree Git trust**: Pass `--trust-repository` only after the user has verified repository ownership; never use it as a routine retry.

## 5. Version-pinned CLI and documentation fallback

Use the installed binary first:
- `herdr --version` — confirm installed release.
- `herdr --skill` — print the release-matched upstream skill baseline.
- `herdr <group>` and `herdr <group> <subcommand> --help` — verify exact flags without executing mutations.
- `herdr api schema --json` — inspect exact socket response fields for the installed protocol.

Official documentation pinned to Herdr `0.9.5` (adjust tag if `herdr --version` differs):
- Stable docs index: `https://herdr.dev/llms.txt`
- Upstream skill: `https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/skills/herdr/SKILL.md`
- CLI reference: `https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/cli-reference.mdx`
- Agent automation: `https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/agent-automation.mdx`
