# herdr-core (`hc`) Reference

Load this reference when handling agent templates, launch recovery, child-wait semantics, remote machines (`--on`, `hc exec`, `hc file`, `hc put`), `hc keep` recovery, `hc events`, or socket/exit-code diagnostics. Verified against `hc 0.1.22`.

## Contents

1. [Templates and launch-task recovery](#1-templates-and-launch-task-recovery)
2. [Parent-child lifecycle, waiting, and messaging](#2-parent-child-lifecycle-waiting-and-messaging)
3. [Reading output and full-screen history](#3-reading-output-and-full-screen-history)
4. [Remote machines, `exec`, `file`, and `put`](#4-remote-machines-exec-file-and-put)
5. [Persistence, `keep` recovery, and events](#5-persistence-keep-recovery-and-events)
6. [Errors, exit codes, and sandbox diagnostics](#6-errors-exit-codes-and-sandbox-diagnostics)

## 1. Templates and launch-task recovery

Templates live in `~/.config/herdr-core/templates/<name>.md`. Frontmatter sets `name`, `description`, and `command` (including model flags); the Markdown body provides role instructions. List available roles with `hc templates`.

- Template launches combine the template body and your task into the first message and wait up to 60 seconds for agent readiness, retrying startup settle failures under the same safety rules as `hc send`.
- Plain interactive launches work when no template fits, but wait for readiness before sending the first prompt:
  ```bash
  hc run --bg --name helper --cwd "$PWD" claude
  hc wait helper
  hc send helper "Inspect src/x.rs only. No subagents. Report with hc send $HC_TERMINAL_ID when done or stuck."
  ```
- **Check `first_message.sent`** on any launch with a task. If `false`, the task was not sent; `hc get <t>` preserves `first_message: {sent: false, reason}` even after a core restart.
- **Recovering a failed first message**: run `hc read <t>`, clear any trust or startup dialog (for example `hc keys <t> down enter`), confirm readiness, then deliver the task with `hc send <t> "<task>"`.
- **Never blindly resend after a failed `send`**: the message may still have arrived. Read the screen first.
- **Codex constraint**: Always launch Codex with `--no-daemon` (including inside templates), or its commands execute outside `hc`.

## 2. Parent-child lifecycle, waiting, and messaging

Terminals you start inherit `$HC_TERMINAL_ID` as their parent and end when your process ends.

- `--outlive-parent`: keep a child terminal running after your process exits.
- `--no-parent`: detach from parent tracking entirely.
- `--parent <t>`: assign an explicit parent terminal.
- `--no-notify`: suppress exit notes into your input when you already wait explicitly.
- `--rm`: remove the finished terminal automatically once a waiting parent collects its exit code (omit `--rm` if you need `hc read` afterward).

### `hc wait` semantics

- `hc wait --children all`: waits until no child is working (a child that has not reported yet counts as working).
- `hc wait --children any`: returns immediately for unseen child news (turn ended, `blocked`, `error`, or exited), otherwise waits for the next child to stop working or for an incoming message to you (`reason: message`).
- A child launched with a sent task counts as working until its turn advances past delivery, it reports `done`/`blocked`/`error`, or it exits. Startup `idle` does not complete that launch task.
- `reason: message`: the message arrives as your next input (not output to fetch with `hc read`). Process it and call `hc wait` again if other children are still running.
- `reason: timeout` (default 180 s, configurable via `wait_timeout` in `~/.config/herdr-core/config.toml` or `--timeout <S>`): a check-in, not a failure; wait again if work continues.
- `not_started` from `hc send --wait`: the agent did not start a turn; run `hc read <t>` before deciding whether to retry.
- `hc send --if idle|working`: send only when observed status matches exactly.

### Delivery holds and `<hc>` messages

- Sends and parent notes wait up to 60 seconds after a person's last keystroke while a draft is unfinished. Configure `draft_wait = 5` (or `0` for quiet pause only) in `~/.config/herdr-core/config.toml`. Setting `notes = false` disables parent notes and `<hc>` tags on messages.
- Child reports arrive tagged:
  ```text
  <hc from="t7 review">Two bugs in src/x.rs; details in /tmp/findings.md</hc>
  ```
- Ask children to write long results to a file and send only the path.
- If you receive `<hc from="t3 lead" reach="hc send t3 when done or stuck">...</hc>`, report back with `hc send t3 "<result or blocker>"` when done or stuck—do not send empty acknowledgements.

## 3. Reading output and full-screen history

- `hc read --lines 0 <t>`: current visible screen only (safe at any time).
- `hc read --lines N <t>`: visible screen plus `N` lines of scrollback history above it.
- Full-screen apps may be scrolled briefly to read history and restored afterward. While status is `working`, `blocked`, or `error`, history reads return only the visible screen immediately, marked incomplete with `why` set to that status, and send no scroll input.
- In JSON output from `hc get <t>`, `cwd` holds the launch folder and `foreground.cwd` holds the current working folder.
- On Unix, agent status clears when the root interactive shell returns to the foreground. Direct programs and shell wrapper scripts retain status while running.

## 4. Remote machines, `exec`, `file`, and `put`

Local file and shell tools touch only your current machine. Use `hc` for remote commands and file operations.

### Manage saved machines

```bash
hc machine ls
hc machine add vps                                            # SSH target or ~/.ssh/config Host
hc machine add --via 'fly ssh console -a app --pty=false -C' --name app
hc machine add --temp --install sandbox-host                  # short-lived task machine
hc machine login vps                                          # interactive re-auth on needs_login
hc machine update vps                                         # copy local hc and restart remote core
hc machine rm vps                                             # forget machine (terminals stay running)
```

- On Linux with systemd, if lingering is denied and logind has a finite stop delay, `hc machine ls` flags `! stops at logout` (JSON `keeps_running_after_logout: false`). Enabling linger once (`sudo loginctl enable-linger -- <user>`) on that machine fixes it.
- Only add, update, rename, or remove machines when the user asks. Do not run `hc machine login` on the user's behalf when interactive SSH auth is required.

### Run remote commands and edit remote files

Remote paths resolve from that machine's home directory unless `--cwd` is passed. Prefer explicit paths.

```bash
hc run --on vps --cwd /srv/app cargo test                     # returns vps/t3; use full address
hc run --bg --on vps --cwd /srv/app cargo build
hc exec --on vps --cwd /srv/app git diff                      # exact stdout/stderr + exit code
hc exec --on vps -i sh -c 'cat > /tmp/in.txt' < local.txt     # pipe stdin with -i
hc file read --on vps /srv/app/src/x.rs --offset 200 --limit 100
hc file edit --on vps /srv/app/src/x.rs --old 'old text' --new 'new text'
hc file write --on vps /srv/app/src/y.rs < content.txt
hc put vps/t3 ./screenshot.png                                # copy local file beside terminal
```

- `hc exec` runs without a shell or terminal and kills the command and its process tree after 60 s by default (`--timeout <S>`, max 600). Use `hc run` for longer jobs.
- `hc file read` supports 1-based `--offset`, `--limit`, and files up to 8 MB.
- `hc file write` replaces the entire file and creates missing parent folders.
- `hc file edit` requires each `--old` string to match **exactly once**; repeat `--old`/`--new` pairs for atomic all-or-none edits. On `edit_failed`, add surrounding context.

## 5. Persistence, `keep` recovery, and events

- `hc keep <t>` (or `hc run --keep`) replaces a lost terminal program with a fresh shell after unexpected death or host reboot; it never re-runs the original task. Disable with `hc keep <t> --off`.
- Optional settings in `~/.config/herdr-core/config.toml`:
  - `shell = ["zsh"]` overrides the shell for new terminals and keep recovery.
  - `restore_screen = true` renders the lost program's last screen above the replacement shell (`hc read` includes that restored text, so avoid matching stale lines).
- `hc attach [--observe] [--history <N>] <t>` attaches interactively (`Ctrl+\` detaches; `--observe` is read-only).
- `hc events [--terminal <t>] [--children-of <t>] [--label k=v] [--doc <name>]` streams live fact changes as newline-delimited JSON when piped.
- `hc label <t> k=v` sets labels; `hc label <t> k=` removes a label.

## 6. Errors, exit codes, and sandbox diagnostics

Errors print `{error: {kind, message, hint}}` on `stderr`.

| Exit code | Meaning |
| --- | --- |
| `3` | `not_found` — unknown terminal, name, or machine target. |
| `7` | `needs_target` — omitted target where selection is required. |
| `9` | `blocked` — terminal awaits user input; inspect screen instead of passing `--force`. |
| `10` | `status_mismatch` — `--if` guard did not match live status. |
| `11` | `finished` — operation requires a live terminal. |
| `124` | `hc run` wait timed out; the program is still running at the printed address. |

### Safe diagnostics

- Check daemon health with `hc server status --json`.
- **Restricted sandbox caveat**: if the sandbox blocks access to `$HC_TERMINAL_SOCKET` (for example `/run/user/1000/herdr-core/default.sock`), `hc` cannot reach the running host core and may stall ~15 s before exiting with `error: core did not stop or start within 15 s`. Report the socket/sandbox block to the user; never stop, restart, or bypass sandbox boundaries.
- **Registry save failure on `hc run`**: the program may already have started. Check `hc ls --all` before retrying.
- **Updates**: package-managed installs (such as Arch `pacman` packages) must be updated through their package manager, not `hc update`.
- **Environment refresh**: `hc server restart --fresh` (only when explicitly asked, run outside Herdr) refreshes new terminals' environment without ending running programs.
- **API schema**: run `hc schema` for the full JSON Schema of the installed `herdr-core` protocol.
