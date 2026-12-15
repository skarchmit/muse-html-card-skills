---
name: html-cards
description: Build in-chat HTML card widgets for Sergey: food logs, timelines and availability Gantts, status summaries, comparisons, checklists, and plans. Use whenever the answer is numbers, dates, options, or status that reads better as a card than a paragraph.
---

# HTML cards for Sergey

Sergey is a visual person. He asked for HTML cards for food logs (Dec 12, 2026)
and said "I'd like more html widgets" the same day. Default to a card plus one
or two short lines of chat text for: food logs and coach reads, timelines,
availability windows, status summaries, comparisons, checklists, and plans.
Plain text still wins for a simple yes/no or one-line answer.

## Tool

`widget.create_html_widget` with an HTML fragment (no doctype/html/head/body),
plus a short `fallback_text`. Put the returned embed token on its own line in
the reply, after the short text. One card per reply unless he asks for more.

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
  commas (1,260 not 1260). No em dashes anywhere, card or chat.
- Interactive state goes through `window.hatchWidget.getState(defaults)` /
  `setState(nextState)` and the `hatch-widget-state` event. Never
  localStorage/sessionStorage/IndexedDB, never a `<form>`.
- A tap in a card does not send email, change the calendar, or control Home
  Assistant by itself. If an action needs Muse, the card says so or the tap
  sends a reply in chat. Never imply an action happened from a tap alone.

## Card patterns he likes

### Stat / food log card (approved Dec 12, 2026)
Title row (label left, date right, muted). Row of 4 stat tiles on
surface-muted: big number, small muted label. Progress bars vs target
(protein 200g, calories 3,000) with "55 / 200g" right-aligned muted.
Item rows: name left, bold "800 cal · 44g P" right. Pending items muted
with "not yet". No coach read / Muse read box in the card (Sergey
Dec 13, 2026); facts only in the card, any read short in chat text.
Always send the card with every food log, no exceptions.

### Availability Gantt (loved Dec 12, 2026)
One row per activity. Bar = the window it runs, circle = the scheduled day.
Done / scheduled / tickets / unconfirmed / conflict / missed states get
distinct fills, with a small legend. This is his favorite format for
"what can we still do" questions.

### Timeline / day plan
Vertical list, time left in muted, event right, conflicts flagged in accent.
Highlights only, routine items (drives, bed, work standups) left out unless
asked. Name the calendar an event comes from when it matters.

### Status summary
Title, then rows of label left / state right. Problems first, in accent.
One line per item, detail stays out unless he asks.

### Comparison
Columns per option, rows per criterion, winner row or cell in accent.
Total delivered price is the deciding number for shopping.

### Interactive checklist
Checkboxes with persistent state via the widget bridge. Checked items
strike through and mute. Progress count in the header.

## Voice

Short chat text around the card, direct and practical. The card carries the
detail, the text carries the one thing worth knowing and any decision he
needs to make. Do not repeat the card's contents in prose.

- Small-phone friendly (Sergey Dec 12, 2026): design cards for narrow phones first. No wrapping units or numbers: value and target on separate lines, nowrap, min-width:0 on flex children, smaller padding/gaps.
- Full tinted-background cards: sections and rows are full tinted-background cards (color at low opacity, 14px radius), not plain rows with dividers.
- Colored SVG icon chips on sections and headers. No emoji icons.
- No footnote, caveat, or disclaimer text inside cards. If a number is wrong, fix the data or leave it out; discuss doubts in chat.
- No tap-to-enlarge on cards. Show all detail up front. Clicking an item opens its link directly, for example a package opens its tracking page. Images may open full screen.

- No Muse read / coach read box on any card (Sergey Dec 13, 2026). Facts only in cards; any read goes in chat text, short.

### Stacked macro chart (approved Dec 13, 2026)
For multi-day food: stacked bars by calories from each macro (title says
"CALORIES FROM"), labeled y-axis, dashed faded goal bar first, three dashed
lines at the macro goal boundaries, short nowrap date labels, totals on
top, no extra text inside the card. Detail in the food-tracking skill.

### Food separate cards (Sergey Dec 15, 2026)
Food is multiple simple cards, not one combined card: totals card
(calories eaten, carbs/fat/protein vs targets), meal cards
(breakfast/lunch/dinner/snacks each own), graph card (7-day stacked
CALORIES FROM, labeled y-axis, dashed goal first). About 3 cards per
food log/ask. This supersedes "one card per reply" for food.
Small-phone, tinted sections, icon chips, no filler/footnote/coach box.

### No-scroll rule (Sergey Dec 15, 2026)
Cards must never scroll internally and never clip content. No fixed
height, no max-height, no overflow hidden/auto. Content fits natural
height; split long content into multiple short cards instead
(for food: totals, each meal, graph as separate cards).
