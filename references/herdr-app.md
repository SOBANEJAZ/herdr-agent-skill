# Herdr Desktop (`herdr-app`) Reference

Load this reference when controlling the Herdr Desktop window, passing complex JSON arguments to `herdr-app do`, arranging panes/tabs/spaces, bridging `hc` terminals into the UI, taking window screenshots, or editing and validating layouts or mods. Verified against `herdr-app 0.1.18`.

## Contents

1. [Architecture boundary and inspection](#1-architecture-boundary-and-inspection)
2. [`herdr-app do` syntax and validation rules](#2-herdr-app-do-syntax-and-validation-rules)
3. [Spaces, tabs, panes, and terminal bridge](#3-spaces-tabs-panes-and-terminal-bridge)
4. [Terminal selection, scrolling, and search](#4-terminal-selection-scrolling-and-search)
5. [Remote spaces](#5-remote-spaces)
6. [Layouts, mods, screenshots, and feedback](#6-layouts-mods-screenshots-and-feedback)

## 1. Architecture boundary and inspection

`herdr-app` drives the open window; `herdr-core` (`hc`) owns the terminals underneath and keeps them alive when the window closes. Your `$HC_TERMINAL_ID` identifies a terminal in `hc`, not a pane ID in `herdr-app`.

```bash
herdr-app ls          # spaces > tabs > terminals, with space/tab/pane/terminal IDs
herdr-app status      # active layout, focus, overlays, zoom, file/mod errors
herdr-app commands    # built-in command list (works even without an open window)
```

- `ls` and `status` talk to the running window (selected by `HERDR_APP_HOME`, default `~/.config/herdr-app`).
- Never launch bare `herdr-app` to inspect state; it opens or raises the window.
- Never stop, signal, or restart the user's app or core.

## 2. `herdr-app do` syntax and validation rules

Pass arguments either as `--key value` flags (JSON strings for arrays/objects) or as one JSON object:

```bash
herdr-app do pane.split --direction right --pane p12
herdr-app do pane.split '{"direction":"right","pane":"p12"}'
herdr-app do tab.new --name "review" --argv '["claude"]' --task "Review src/x.rs" --focus false
```

- Unknown argument names fail and print valid names.
- Target ID arguments (`id`, `pane`, `space`, `target`, `terminal`) must be strings; non-null non-strings fail before current-target defaults apply. `null` behaves as omitted.
- Agent invocations never open missing-argument UI dialogs; pass all required arguments explicitly.
- On success, `do` prints JSON with created IDs (for example `{"pane":"...","terminal":"..."}`). On failure, it prints `{"error":"..."}` and exits `1`.
- Confirm mutations with `herdr-app ls` or `herdr-app status`. A successful launch confirms terminal creation, not program health (nonzero exits within 2 s show an error toast with exit code and last lines).

## 3. Spaces, tabs, panes, and terminal bridge

Use explicit IDs from `herdr-app ls` instead of relying on focus defaults. Give new spaces and tabs descriptive names. Pass `--focus false` unless asked to move the user's view.

| Group | Commands and key arguments |
| --- | --- |
| **Spaces** | `space.new` (`name`, `folder`, `tab`, `argv`, `task`, `machine`, `focus`), `space.rename` (`id`, `name`), `space.close` (`id`, `confirmed`), `space.move` (`id`*, `index`* 1-based), `space.select` (`id` or `index`), `space.next`, `space.prev` |
| **Tabs** | `tab.new` (`name`, `space`, `folder`, `argv`, `task`, `mod`, `props`, `focus`), `tab.rename` (`id`, `name`), `tab.close` (`id`, `confirmed`), `tab.move` (`id`, `index`, `by`), `tab.select` (`id` or `index`), `tab.settle` (`id`), `tab.unsettle` (`id`), `tab.next`, `tab.prev` |
| **Panes** | `pane.split` (`direction`* `"right"\|"down"`, `pane`, `argv`, `mod`, `props`), `pane.close` (`pane`), `pane.rename` (`pane`, `name`), `pane.focus` (`pane`, `terminal`), `pane.go` (`direction`*), `pane.resize` (`direction`*, `pane`, `px` default 40), `pane.swap` (`pane`, `direction` xor `target`), `pane.zoom` (`pane`) |
| **Terminals** | `terminal.open` (`argv`, `folder`, `place` `"tab"\|"right"\|"down"`, `name`), `terminal.keep` (`terminal`*, `place`), `terminal.park` (`terminal`*), `terminal.peek` (`terminal`*), `terminal.show` (`terminal`, `pane`), `terminal.pin` (`terminal`*, `pinned`*), `terminal.kill` (`terminal`*), `terminal.right_click` (`to`* `"program"\|"menu"`, `terminal`) |
| **Agents** | `agent.focus` (`terminal`*), `agent.next`, `agent.prev`, `agent.select` (`index`* 1-based, same order as `agent.next`) |

*(\* = required argument. Check `herdr-app commands` for complete signatures.)*

### Bridging `hc` terminals into the window

- Background `hc` workers without a pane or `herdr.space` label stay hidden. Do not add window labels merely to run a background worker.
- Opt a new `hc` terminal into the window with `--label herdr.space=<space-id>` (plus optional `--label herdr.tab=<tab-id>`; omitting `herdr.tab` creates a new tab in that space).
- Promote an already-running hidden terminal to a pane with `terminal.keep --terminal <t> --place tab|right|down`, inspect it transiently with `terminal.peek --terminal <t>`, or hide it back with `terminal.park --terminal <t>` (which keeps it running and disables core `keep`).
- `pane.swap` takes **either** `direction` or `target` (another pane in the same tab), never both; focus remains on the same pane.
- **Close and kill cascades**: closing a pane, tab, or space ends its terminals and dependent children (keeping `--outlive-parent` children alive). `terminal.kill` follows the sub-agent tree, stopping at branches whose first child has its own pane or `herdr.space` label.

## 4. Terminal selection, scrolling, and search

- `terminal.select_all` (`terminal?`): selects screen and scrollback (or alternate screen only in full-screen apps).
- `terminal.select` (`terminal?`, `at?`: `"cursor"` or `{row, col}` zero-based from oldest history, `mode?`: `"cell"|"word"|"line"`): starts a selection.
- `terminal.adjust_selection` (`terminal?`, `direction`*: `left`, `right`, `up`, `down`, `page_up`, `page_down`, `home`, `end`, `line_start`, `line_end`): extends the moving end; fails without an active selection.
- `terminal.clear_selection` (`terminal?`), `terminal.copy` (copies focused selection).
- `terminal.scroll` (`terminal?`, plus exactly one of `lines`, `pages`, or `to`: `"top"|"bottom"`): scrolls Herdr's view without sending input to the program.
- `terminal.search`: toggles the per-terminal find bar in the focused terminal.
- `terminal.paste` and `terminal.paste_image`: paste clipboard content or images.

## 5. Remote spaces

```bash
herdr-app do space.new --name "remote api" --machine vps --folder /srv/api --focus false
```

- Tabs and splits created inside a remote space stay on that machine.
- Scripted `do` commands default to the local computer when `--machine` is omitted; pass `--machine ''` to force the local computer explicitly.
- If an inherited local folder was deleted, new spaces, tabs, and splits fall back to that machine's home directory. An explicit invalid `--folder` fails.
- Pair remote spaces with `hc run --on vps`, `hc exec --on vps`, and `hc file ... --on vps` for remote execution and file edits.

## 6. Layouts, mods, screenshots, and feedback

Before editing settings, layouts, keys, or mods, read `~/.config/herdr-app/AGENTS.md` (or `$HERDR_APP_HOME/AGENTS.md`) and the generated `.d.ts` files beside it. Never edit those generated files; the app rewrites them on start.

- **Clone shipped assets first**: use `herdr-app do mod.clone --name <mod> [--as <new>]` or `herdr-app do layout.clone --name <layout> [--as <new>]` before editing shipped mods or layouts.
- **Settings**: `terminal_line_height` (0.8–2), `terminal_cell_width` (0.8–2), `terminal_scroll_speed` (0.1–5), and `worktrees.directory` (default `~/.herdr/worktrees`) live in `settings.json`. Herdr Desktop does not read the legacy TUI `config.toml`.
- **Mod layout commands**: `layout.switch`, `layout.set`, `layout.toggle`, `layout.show`, `layout.hide`, `layout.resize`, `layout.select`, `layout.reset`, `mod.open`, `overlay.close`.
- **Mandatory verification after every mod edit**:
  ```bash
  herdr-app check ~/.config/herdr-app/mods/<name>
  herdr-app status
  herdr-app shot /tmp/herdr-mod.png
  ```
  - Guard process side effects inside mod `init()` with `import { checking } from "herdr"; if (checking()) return;`.
  - A broken save keeps the old version running and logs an error in `herdr-app status`; a working window is not proof the edit loaded.
  - Never mark a mod change complete without passing `herdr-app check` and visually inspecting the screenshot from `herdr-app shot`.
- **Window screenshots**: `herdr-app shot [file.png]` renders the app's full-pixel frame (default `herdr-shot.png`) even when covered or minimized, with no OS screen-capture permissions required.
- **Updates and overlays**: package-managed cores update through the package manager; dismiss a core update error overlay with `herdr-app do overlay.close '{"id":"core-update-error"}'`.
- **Feedback and safety**: `herdr-app feedback "<what happened>"` drafts a report for the user to review (never sends silently). Never run pointer or key automation against the user's real display; on Linux app development, use the app's isolated `scripts/sandbox`.
