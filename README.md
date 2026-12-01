<p align="center">
  <img src="assets/logo.png" width="160" alt="ghostty-sessions-manager logo: a white ghost holding a status checklist">
</p>

<h1 align="center">ghostty-sessions-manager</h1>

<p align="center">A session sidebar for Ghostty: keep track of many Claude Code and Codex sessions at once.</p>

<p align="center">
  <a href="https://0xkkonrad.github.io/ghostty-sessions-manager/">Landing page</a> ·
  <a href="docs/">Docs</a>
</p>

Runs on Linux (GNOME/Wayland) with [Ghostty](https://ghostty.org) 1.3 and Python 3 (stdlib only);
no root needed.

The centre piece is `sessions`, a 56-column sidebar that treats the **session** (not the tab) as the
unit of account:

```
══ window 1 ════════════════════════════════════════════
 ├1 ⚪ Label Sync Regression                          🧹
 ├2 🚧 Dark mode CSS for the docs
 ├3 ⚪ Shell config split review                  🧹 ?2d
 │ ├─ ▫  codex                                         —
 │ └─ 🟢 Storage migration checklist               🧹 4d
 ├4 🟢 Upload Retry Backoff                          12m
 │ └⑂ 🟢 Profiling cold starts                        1h
 ├5 🟢 Linter Presets Research                     🧹 📌
 ├6 🟢 Stale Lock Cleanup                             🧹
▶└7 🚧 Merge Conflict Resolver
══ window 2 ════════════════════════════════════════════
 └1 🔴 Webpack Build Migration                       40m

══ 📌 pinned ═══════════════════════════════════════════
📌 🟢 Linter Presets Research                         2h
📌    Renderer v3 latency budget                      5d

══ history ═════════════════════════════════════════════
    🟢 Webpack loader explainer                       0d
    🟢 Spinner frame check                            0d
       Retry queue drains too early                  ?3d
       Split resize bug                              ?2d
       Local package registry                        ?1d
       Connection pool tuning plan
══════════════════════════════════════════════════════+7

══ keys ════════════════════════════════════════════════
 ↵ open       r resume     p pin        s snooze
 x done       a active     / filter     ␣ detail
 D show done  m more       ? help       q quit
 c 🧹 5                                                ?
```

The frame is illustrative: the test suite renders a near-identical one from synthetic fixtures, and
`docs/sessions.md` lists where the real output differs from the design mockup.

- `══ 📌 pinned ══`: sessions kept for later (no date, never decays), between the windows and the history,
  newest activity first, age on the right.
- `══ window N ══`, `├N` tab N (= Ghostty `alt+N`), `├─` split, `└⑂` split forked from its parent.
- Left emoji = live status from the Claude Code hook: ⚪ idle, 🚧 working, 🟢 finished (your turn), 🔴 blocked on you.
  Codex rows show `▫`, or 🚧 / 🔴 when the codex TUI's terminal title says so (spinner / `Action Required`).
- Right column = **your intent**, which outlives the tab: blank = active (🟢/🔴 rows show how long
  they have waited), `Nd` = parked, wakes in N days, `?Nd` = unsorted, auto-archived in N days,
  🧹 = still holds a tab, `c` closes it (`🧹 📌` = pinned session whose tab can go).
- `══ history ══`: sessions with no tab anywhere (cap 40, `m` shows all). `0d` + 🟢 = due today.
- `══ keys ══`: the cheatsheet, always at the bottom, keys in bold yellow (hidden under 20 rows or
  53 columns); `?` shows the legend.

Search (`/webpack` then `↵`): the tree, 📌 and history narrow by title while you type; `↵` then greps every
Claude transcript and codex rollout on disk (all-time, ~1 s) and lists the sessions not already on screen
in a `found` section, newest first, with the matching passage from your prompt (else the answer) under
each row whose title does not contain the term. Matches that occur only in tool output, memory or system
reminders do not count. Every key works on found rows: `↵` resumes, `p` pins (the row then shows `📌`).

```
══ found 3 ═════════════════════════════════════════════
    🚧 Sidebar Layout Sketch Variants                 0m
      › …Sidebar shows WIN 2 🟢 Webpack Build Migration…
       open the webpack config and split it per app…  4d
       Dotfiles                                      19d
      › …`webpack.config.js`, `vite.config.ts`, `tsconf…
════════════════════════════════════════════════════════

══ keys ════════════════════════════════════════════════
 ↵ open       r resume     p pin        s snooze
 x done       a active     Esc clear    ␣ detail
 D show done  m more       ? help       q quit
 /webpack                                       c 🧹 0 ?
```

## Shortcuts

Sidebar keys (cursor moves over session rows only):

| key | action |
|---|---|
| `j` / `k`, `↑` / `↓` | move |
| `↵` | open row: focus hint `→ "window title" · alt+N`; closed row: resume in a new tab |
| `r` | resume in a new tab (closed rows; on an open row same as `↵`) |
| `p` | pin / unpin (📌 section above the history, no date, never decays) |
| `s` | snooze = park: days (number, `s` = someday), then a note |
| `c` | close = sweep every visible 🧹 pane (confirms above 3) |
| `x` | done (hidden; `D` shows) |
| `a` | re-activate |
| `/` … `↵`, `Esc` | type: rows narrow by title as you type; `↵` also searches every transcript and codex rollout on disk → `══ found N ══` section; `Esc` clears both |
| `space` | detail pane (7 rows; off when the terminal is under 15 rows) |
| `D` | show done sessions |
| `m` | whole history (cap 40 otherwise) |
| `?` | help overlay |
| `q` | quit |

In a Claude Code session:

| command | action |
|---|---|
| `/pin` | pin / unpin this session (toggle) |
| `/park [days\|s] [note]` | snooze: wake in N days (default 1) or someday |
| `/done` | mark done |
| `/fork-here [down]` | fork this session into a new split |

In a Codex session, `$fork-here [down]` does the same.

## Fork a session

`/fork-here` (Claude) or `$fork-here` (Codex) opens a split next to the current pane, in the same Ghostty
window, running a copy of this session: `claude -r <id> --fork-session` or `codex fork <id>`. The original
keeps going. Both share the history up to the fork, then diverge. The sidebar draws the copy as `└⑂` under
its parent while both sit in one tab; the detail pane names the parent.

- Default is a split to the right; `down` stacks it below.
- The window is the one whose title is this tab's title, else the focused one. It refuses rather than guess;
  switch to the tab and run it again, or force one with `GHOSTTY_SPLIT_WINDOW=<n>` (`ghostty-window-of --list`).
- The new split runs its command through the `~/.bashrc` pickup block (`shell/bashrc-snippet.sh`).
- `codex-fork-split` keeps this pane's `codex` binary and `PATH`, so a split that loads another Node version
  still starts the same codex.

Typing in a parked session re-activates it. A pinned session stays pinned through typing, closing its tab
and resuming it; only `p`, `/pin`, `x` or `/done` change that.

## Layout

| path | what |
|---|---|
| `bin/sessions` | the sidebar + ledger CLI (`tui`, `map`, `log`, `park`, `pin`, `unpin`, `done`, `touch`, `sweep`, `focus`, `resume`, `install`) |
| `bin/ghostty-session` | 20 s snapshots of windows → tabs → splits and what runs in them; restore at login; reopen closed windows |
| `bin/ghostty-split-run`, `bin/ghostty-window-of` | open a split in the right window over D-Bus and run a command in it |
| `bin/claude-fork-split`, `bin/codex-fork-split` | `/fork-here`: fork the current session into a new split |
| `hooks/tab-status.py` | Claude Code hook: status icon + short title in the tab, `.state` files the sidebar reads |
| `skills/` | `/park`, `/pin`, `/done`, `/fork-here` for Claude Code |
| `codex-skills/` | `$fork-here` for Codex |
| `shell/bashrc-snippet.sh` | the `~/.bashrc` block that lets a fresh split pick up its command |
| `tests/run_tests.py` | 118 checks: render, ledger, search, sweep with real processes, pty keys, install idempotency |
| `docs/` | `sessions.md` (operate, reset, limits), `sessions-spec.md` (the agreed design), ghostty-session and tab-status notes |
| `assets/logo.png` | the project logo |
| `site/` | the landing page, deployed to GitHub Pages by `.github/workflows/pages.yml` |

## Install

```
./install.sh            # copies bin/ hooks/ skills/ codex-skills/ into place with dated backups, prints what is left to do
sessions install        # wires the hook line, skills and ghostty-session integration (idempotent)
ghostty-session install # systemd user timer + login restore + Super+Shift+T (once)
```

Then append `shell/bashrc-snippet.sh` to `~/.bashrc` if it is not there yet, and wire
`hooks/tab-status.py` into `~/.claude/settings.json` hooks (see `docs/ghostty-tab-status.md`).
Open the sidebar with `sessions` (left split of the focused window) or `sessions tui` in any pane.

## Tests

```
python3 -I tests/run_tests.py
```

Runs against `bin/` in the repo, builds its fixtures in a temp dir, never touches real state.

## State

`~/.local/state/sessions/events.jsonl` (append-only intent ledger, last event per session wins),
`~/.local/state/sessions/lineage.json`, `~/.cache/sessions/`, `~/.local/state/ghostty-session/`.
Reset the intent of everything by deleting `events.jsonl`.

## Limits

- No programmatic focus of a pane on GNOME/Wayland. Ghostty's `present-surface` needs a surface id
  nothing exposes, so `↵` on an open row shows the window title and the `alt+N` to press.
- Split layouts of tabs you have not displayed since splitting them are a best guess (AT-SPI only
  exposes the visible tab); membership is right, direction may not be.
- Codex names come from the terminal title the codex TUI sets (`<thread name> | <project>`) and from
  `~/.codex/session_index.jsonl`; ids are matched by name, by `codex resume <id>` argv, or by the thread
  created right after the pane started. A codex pane that resumed a thread through the picker in a tab
  that has not been shown since stays `codex —` (no id: never swept, not parkable) until its tab is visible.
