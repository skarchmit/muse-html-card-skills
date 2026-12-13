---
name: html-cards
description: Build in-chat HTML card widgets: stat cards, timelines and availability Gantts, status summaries, comparisons, checklists, and plans. Use whenever the answer is numbers, dates, options, or status that reads better as a card than a paragraph.
---

# HTML cards

Default to a card plus one or two short lines of chat text for: food logs
and coach reads, timelines, availability windows, status summaries,
comparisons, checklists, and plans. Plain text still wins for a simple
yes/no or one-line answer.

## Tool

`widget.create_html_widget` with an HTML fragment (no doctype/html/head/body),
plus a short `fallback_text`. Put the returned embed token on its own line in
the reply, after the short text. One card per reply unless asked for more.

## Hard rules (widget authoring)

- Theme-aware only: use `--hatch-widget-bg`, `--hatch-widget-surface`,
  `--hatch-widget-surface-muted`, `--hatch-widget-text`, `--hatch-widget-muted`,
  `--hatch-widget-border`, `--hatch-widget-accent`, `--hatch-widget-on-accent`,
  `--hatch-widget-focus`, `--hatch-widget-shadow`. Never hard-code white
  backgrounds or black/gray text. Accent as foreground/border; filled accent
  pairs with `--hatch-widget-on-accent`.
- `box-sizing: border-box`, max-width 100%, never overflow the chat bubble at
  phone width. Chat font, chat text size, no extra outer padding.
- No emoji as UI icons. Text labels or inline currentColor SVG only.
- No sandbox:// URLs, no expiring/signed image URLs, no base64 media.
  Stable public image URLs only, or no image.
- Keep it small and uncluttered. Minimal text, big numbers. Numbers with
  commas (1,260 not 1260).
- Interactive state goes through `window.hatchWidget.getState(defaults)` /
  `setState(nextState)` and the `hatch-widget-state` event. Never
  localStorage/sessionStorage/IndexedDB, never a `<form>`.
- A tap in a card does not send email, change a calendar, or control devices
  by itself. If an action needs the agent, the card says so or the tap sends
  a reply in chat. Never imply an action happened from a tap alone.
- Cards grow with content; do not add fixed height or inner scrolling.
  For long content, collapse older sections to one line each.

## Card patterns

### Stat card
Title row (label left, date right, muted). Row of stat tiles on
surface-muted: big number, small muted label. Progress bars vs target with
"55 / 200g" right-aligned muted. Item rows: name left, bold value right.
Pending items muted with "not yet". A short read/notes box on surface-muted
at the bottom, labeled separately from the facts.

### Availability Gantt
One row per activity. Bar = the window it runs, circle = the scheduled day.
Done / scheduled / tickets / unconfirmed / conflict / missed states get
distinct fills, with a small legend. Best format for "what can we still
do" questions.

### Timeline / day plan
Vertical list, time left in muted, event right, conflicts flagged in accent.
Highlights only; routine items left out unless asked.

### Status summary
Title, then rows of label left / state right. Problems first, in accent.
One line per item.

### Comparison
Columns per option, rows per criterion, winner row or cell in accent.
Total delivered price is the deciding number for shopping.

### Interactive checklist
Checkboxes with persistent state via the widget bridge. Checked items
strike through and mute. Progress count in the header.

## Voice

Short chat text around the card, direct and practical. The card carries the
detail, the text carries the one thing worth knowing and any decision
needed. Do not repeat the card's contents in prose.

- Small-phone friendly : design cards for narrow phones first. No wrapping units or numbers: value and target on separate lines, nowrap, min-width:0 on flex children, smaller padding/gaps.
- Full tinted-background cards: sections and rows are full tinted-background cards (color at low opacity, 14px radius), not plain rows with dividers.
- Colored SVG icon chips on sections and headers. No emoji icons.
- No footnote, caveat, or disclaimer text inside cards. If a number is wrong, fix the data or leave it out; discuss doubts in chat.
- No tap-to-enlarge on cards. Show all detail up front. Clicking an item opens its link directly, for example a package opens its tracking page. Images may open full screen.
