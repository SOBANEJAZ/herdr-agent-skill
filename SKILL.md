---
name: herdr-control
description: Control other herdr (terminal workspace manager) agents, sessions, and panes from the CLI — list agents, pick a target, submit prompts to them, read their output, wait on states, or spawn isolated non-blocking background runner panes/tabs (e.g. test-runner) for test suites and builds. Use when the user asks to message, prompt, update, or talk to another herdr agent/session/panel ("agent 5", "the antigravity chat", "herdr panel", "tell the other agent to ..."), or to inspect and manage herdr workspaces and runner panes.
---

# herdr-control

herdr is a terminal workspace manager for AI coding agents (`/usr/bin/herdr`, config in `~/.config/herdr/`). Every herdr pane running an AI agent (e.g. opencode, agy) or terminal shell is addressable by CLI over a local socket — no UI access needed.

## 1. List agents

`herdr agent list` prints a single JSON object. Parse it, never eyeball it:

```bash
herdr agent list | python3 -c "import json,sys; d=json.load(sys.stdin)['result']['agents']; [print(a['pane_id'], a['agent_status'], a['display_agent'], a['cwd']) for a in d]"
```

Key fields per agent: `pane_id` (e.g. `w9:pD` — this is the TARGET), `display_agent` (human-readable name), `agent_status` (`idle`/`working`/`blocked`/`done`/`unknown`), `cwd` (which workspace), `focused`, `terminal_title`.

## 2. Pick the target agent

- Match by `display_agent` or `cwd` (workspace) first — names are unique and stable.
- If the user says "agent N in this workspace": filter agents by that workspace's `cwd`, then count them in list order (1-based) to find N.
- Confirm the agent is not `blocked` before prompting — a blocked agent rejects submissions with `agent_blocked`.

## 3. Submit a prompt

```bash
herdr agent prompt <pane_id> '<TEXT>' --wait --until working --timeout 20000
```

- Always use `--wait --until working --timeout <ms>` so you know the prompt was accepted.
- The target agent has NO context of your session — the prompt must be self-contained.

Prompt content recipe:
1. First line: the task ("Do ONLY this: ...") plus any model the user specified (e.g. "use deepseek v4 flash max").
2. Full evaluated state as numbered facts — dates, URLs, commit hashes, decisions, env vars.
3. Guards: which files are off-limits, what must never be committed, gitignored files, pre-existing uncommitted changes to leave alone.
4. "Report back in your final message: <what>" — e.g. a one-line status plus the exact diff/section changed.

## 4. Read results / check state

```bash
herdr agent read <pane_id>            # terminal output of the agent
herdr agent get <pane_id>             # current agent state
herdr agent list                      # all agents + states
herdr agent wait <pane_id> --until idle --timeout <ms>   # block until settled
```

## 5. Background runner panes (non-blocking test and build execution)

Use isolated background runner panes for heavy test suites, compilation steps, or commands blocked by sandbox filesystem restrictions (such as read-only node_modules caches):

### Step 1: Create a runner tab in the target workspace

```bash
herdr tab create --workspace <workspace_id> --cwd <path> --no-focus --label test-runner
```

- Returns JSON containing `tab_id` (e.g. `wD:t7`) and root `pane_id` (e.g. `wD:pB`).
- `--no-focus` creates the tab in the background without stealing user window focus.
- `--label test-runner` labels the tab visibly in the Herdr tab bar.

### Step 2: Run commands in the pane

```bash
herdr pane run <pane_id> "<command>"
```

- Dispatches commands asynchronously to the host shell environment.
- Returns immediately; does not block the agent's turn.

### Step 3: Monitor progress and terminal output

```bash
herdr pane read <pane_id>
```

- Reads current terminal buffer, test counters, and exit codes.
- Inspect between steps without activating GUI desktop windows.
- Optional: wait for a completion token:
  ```bash
  herdr pane wait-output <pane_id> "PASS" --timeout 60000
  ```

### Step 4: Close runner tab after completion

```bash
herdr tab close <tab_id>
```

- Closes the runner tab and terminates background processes cleanly.

## Pitfalls

- `--wait` without a matched settled state and `--timeout` hangs indefinitely — always set `--timeout`.
- `--wait` first requires an observed state change within 5000 ms or it returns `agent_prompt_stalled`; if the agent is already `working`, its in-flight turn may satisfy the wait.
- `agent_blocked` means the agent is stuck — surface it to the user; don't retry blindly.
- Output is JSON — pipe through python3 when a specific field matters.
- If the target agent's repo has a doc it should update (e.g. AGENTS.md), tell it to read the current file first and reconcile with your state, not duplicate or contradict it.
- Always use `--no-focus` when creating runner tabs so the user's active window focus is never interrupted.
- Always close runner tabs (`herdr tab close <tab_id>`) when test or build runs finish to avoid orphaned shell sessions.
