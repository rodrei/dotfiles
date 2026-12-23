---
name: side-pane
description: Side pane beside the conversation, in a Herdr split on the right (Herdr TUI or Herdr app). Use it for material the user keeps in view while you talk (a review, plan, comparison, anything longer than a screen), and for options or questions the user answers in the chat.
---

The side pane is a pane to the right of yours that shows one Markdown file at a time, rendered by `glowbox` (glow with code blocks drawn as boxes). The file is the shared reference: name it in the chat, edit it as the conversation changes it, and keep chat replies to what changed. Answers that fit in a few paragraphs stay in the chat.

Two Herdrs can host it, with different commands: the Herdr TUI (`HERDR_ENV=1`) and the Herdr app (`HC_TERMINAL_ID` set). Outside both, write the file the same way and show its content in the chat.

## Files

Each topic gets one Markdown file in `/tmp/side-pane/<tab>/`. Name it after the topic, such as `review-attuned-10125.md`. `<tab>` is this tab's ID:

- TUI: `$HERDR_TAB_ID` with `:` replaced by `-`.
- App: `hc get "$HC_TERMINAL_ID" --json | jq -r '.labels["herdr.tab"]'`.

For options and questions, number them (1, 2, 3) or label them (A, B, C) so the user can answer in the chat by number.

## Show the file

Find this tab's side pane, create it when the tab has none, then show the file. Show it again after every edit or topic change, since glowbox renders once.

### Herdr TUI

The side pane is the pane in this tab labelled `side-pane`: `herdr pane list --workspace "$HERDR_WORKSPACE_ID"` lists each pane's `tab_id` and `label`. Create it without taking the user's focus:

```
herdr pane split --current --direction right --no-focus   # new pane: .result.pane.pane_id
herdr pane rename <pane> side-pane
```

Show the file:

```
herdr pane send-keys <pane> q ctrl+u
herdr pane run <pane> "clear; glowbox <file>"
```

### Herdr app

The side pane is the terminal in this tab labelled `side-pane=1`:

```
hc ls --json --label herdr.tab=<tab> --label side-pane=1   # .terminals[].address
```

Create it by splitting your own pane, then label the new terminal:

```
herdr-app ls | jq -r --arg t "$HC_TERMINAL_ID" '.. | objects | select(.terminal? == $t) | .pane'   # your pane
herdr-app do pane.split --direction right --pane <your pane>   # new terminal: .terminal
hc label <terminal> side-pane=1
```

Show the file:

```
hc keys <terminal> q ctrl+u
hc send <terminal> "clear; glowbox <file>"
```

### Both

`q` quits the pager showing the previous version and `ctrl+u` clears the prompt, so the pair works whether the pane is in the pager or at a prompt.

## Lifetime

The pane stays open across topics. Close it when the user asks: `herdr pane close <pane>` in the TUI, `hc kill <terminal>; hc rm <terminal>` in the app.
