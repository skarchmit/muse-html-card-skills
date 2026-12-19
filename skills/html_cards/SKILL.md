# HTML Cards

## Use the example code (another Muse)

`cards/*-example.html` in this repo are complete self-contained HTML
fragments: copy one whole as the widget html, keep CSS exactly as-is,
replace only SAMPLE DATA values with live totals you pulled (e.g.
Firefly), recompute bar widths as amount/max*100, verify sums, send
one card per message. Code renders; it does not fetch data — you
still need your own finance connector. Theme vars are
`--hatch-widget-*` with light/dark fallbacks.

## Start minimal

- Start from the title, the one number or action that matters, and any link the user asked for. Add a row only when it changes a decision.

- Put one item on one card. Send separate cards for separate bills, accounts, or decisions instead of bundling them into one large card.

- Cut derived text when the numbers already say it. Skip percent-of-goal and amount-left lines beside a value and its goal unless the user asks for them.

- Leave emojis out unless the user asks for them. Keep styling quiet rather than loud.

- Show each money figure once and label what it is, such as already paid, still due, or paid to someone else. Never repeat a figure inside a total where it can be read as double counted.

## Fit the card to the chat

- Build the card so it never scrolls. Cap the rows shown, then cut, split into a series of cards, or link out for the rest.

- Keep the outer corners square. The chat frame already rounds the card, and extra rounding looks wrong.

- Make times and headline numbers large, bold, and high contrast. Check them against both light and dark backgrounds before sending.

- Align values in clean columns, accountant style: fixed-width date column (72px) and fixed-width right-aligned amount column (110px), `font-variant-numeric: tabular-nums` on dates and amounts . Give list rows visible divider lines that differ from the background, such as rgba(140,140,150,.55). Dividers are inset: shorter than full card width, with side margins (e.g. margin:0 14px on a divider element, or a ::after inset left/right 14px) so they never touch the card's cornered edges. Full-width edge-to-edge dividers look weird against the square outer corners .

- Group dated rows under a bold date header, then list that day's rows beneath it.

- Make buttons look like actual buttons: solid filled background, white bold text, rounded corners (14px), generous padding (13px), full-width block for the main action. Standard style: `background:#3b6ea5; color:#fff; border:none; border-radius:14px; padding:13px; font-weight:600; display:block; width:100%; text-align:center; text-decoration:none`. Never surface-muted / low-contrast button backgrounds — a button the user has to hunt for has failed .

## Show graphs and progress plainly

- Draw graphs edge to edge so the data starts and ends at the card edges, not floating in the middle.

- Label the Y axis minimum and maximum on every graph.

- Give each metric one bar or one visual. Two bars for the same thing only confuse.

- Show a goal only where a real goal exists. Do not invent a target for a metric that has none.

## Check before sending

- Re-read the card as the user will. Remove any row that repeats another row or that the user did not ask for.

- Verify the card height fits without scrolling and that nothing is cut off at the bottom.

- When the user is deciding how a card should look, send one clean sample first and let them react before building the full set.

## Finances card

- Title exactly "Finances"; subtitle is the date range only (e.g. Dec 1–16). No month name repeated in the title, never show the word "Firefly" on the card. Optional hub link top-right, omitted in public examples.
- Plain aligned rows for Earned, Spent, and signed Net (e.g. Net +$1,234.56). No red/green earned-spent split bar, no pie, and no other visual for the pair.
- No "TOP SPENDING" section on the Finances card . Categories go on a separate "Spending categories" card listing ALL categories largest first, each row a single blue inline bar (Tags layout: label | bar | aligned amount, single line) plus accountant-aligned amount (110px, tabular-nums), inset dividers, ending in Total spent that exactly equals Spent.
- Reconcile from transactions, not category insight alone: insight/expense/category omits uncategorized withdrawals. Group all withdrawals in the period by category_name, with null/"(no category)" merged into "Other" , and verify the rows sum to summary Spent before sending. No explanatory footer text on the card — notes go in a separate chat message . Firefly fallback rule "Fallback: no category to Other" (last in rule order) auto-applies Other to new uncategorized withdrawals.
- Square outer corners, max-height 520px, no scrolling. Respect reduced-motion for the bar animations.
- Tight outer padding only (about 14px 16px), margin 0 — no huge margins around the content .
- Spending categories subtitle is the date range only — never "All categories" or similar count text when all rows fit; only label "Top N" when the list is actually truncated .

## Latest transactions card

- Title exactly "Latest transactions". Full month-name bold date
  headers, bold merchant names, muted account line (e.g.
  Checking - Zelle), signed amounts right-aligned (green in),
  inset dividers.
- PENDING is a pale peach badge in its own center column, never a
  small orange badge inline with the merchant name.
- A split transaction is one grouped row: bold merchant, muted
  "N items", group total. Split detail only when the human asks,
  on the split-detail card (merchant title, muted
  date/account/item-count subtitle, bold rows, bold Total matching
  the grouped row).
- Examples: `cards/recent-transactions-card-example.html`,
  `cards/split-transaction-detail-card-example.html`.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a long summary into a short series of focused cards, such as checklist, numbers, rollover, and reflection, when one card would need scrolling.

- Offer a persistent Space instead of cards when the user needs to check things off across the whole day.

## Card account card 

- Header : card name on the left, "Balance" label + amount on the right — the balance is the headline. Next AutoPay is one small muted line under the name (date + ~amount est.), never a highlighted row. Do not change font sizes from the standard card sizes (title/balance 20px, rows 14px) unless the user asks.
- Next AutoPay: use the card's known AutoPay day and statement-balance date when available; otherwise estimate from the balance on the statement date and label "~$… est. statement balance" until a statement confirms it.

## Tag card 

This is a card type inside the html_cards skill, not a separate skill . The user can ask for any Firefly tag or category ("electricity", "how much did we spend for sushi") and gets one card for it on demand, separate message per tag. Saved example: Sushi card, code at `cards/tag-card-example.html` in this repo, preview in this repo. To share with a family member later: their Muse copies this design and generates the card from their own finance data — copy design, not data.

- Header hierarchy :
  - Line 1: tag name large left (22px bold, title-case), optional hub link top-right, omitted in public examples.
  - Line 2: small muted subtitle = parent category (Electricity → Utilities, Sushi → Eating Out); omit if mixed.
  - Then directly a clean 3-column row, equal columns, small muted uppercase label over amount, vertical dividers between columns, top/bottom hairlines: current year | previous year | all-time (2026 | 2025 | All-time). No big current-month number in the header — the current month is already in the monthly table below, so repeating it is redundant . No other numbers in the header, no repeated labels, never repeat a figure inside a total.
- Monthly amounts list for the year (the core of the card): all 12 months, most recent first (December at top down to January), current month bold. Each row: month name fixed-width, small inline bar scaled to the year's max month, amount accountant-aligned (110px right, tabular-nums). $0 months show "—" muted, never hidden. Compact rows (~22px) with inset dividers rgba(140,140,150,.55) so all 12 fit without scrolling.
- No big line graph. The inline month bars replace it; numbers are the point.
- Recent transactions: drop by default — monthly amounts take priority and 12 rows fill the card. Add at most 3 recent only if height clearly allows without scrolling.
- Tight padding ~14px 16px, square outer corners, max-height 520px, no scrolling, no footer/explanatory text. Optional hub link top-right, omitted in public examples.
- Verify before sending: the 12 monthly amounts sum exactly to the year total; month/all-time reconcile to the same tagged withdrawals; deposits excluded unless tag is income. If obvious same-merchant items lack the tag, list them to the user / retag only obvious ones and say so.

## Tags this month card 

Discovery card so household members know tag cards exist. Monthly after Spending categories, and on ask ("tags this month").

- Title "Tags", month name as subheading, no dash. Optional hub link top-right, omitted in public examples.
- Rows: spending-detail tags only, largest first, max 12. Exclude workflow/import tags: pending, needs-review, surprise, after-christmas, dispute-hold, Data Import *, simplefin, firefly-importer, merchant-only tags.
- Tag name title-case fixed width, small inline bar, amount accountant-aligned (110px right, tabular-nums), inset dividers rgba(140,140,150,.55), compact rows, tight padding ~14px 16px, square corners, max-height 520px, no scrolling.
- No grand total: one item can carry two tags (christmas + ornaments), so a total would double-count.
- One tiny muted line at the bottom: "Ask for any tag". That is the discovery point; no other footer text.
- Verify tag totals from the month's withdrawals; note any tag cut at the 12-row cap in a separate message.

## Live cards, fake data (repo examples, 2026-12-16)

Repo examples (skarchmit/muse-html-card-skills) are live cards with fake
data: exact current live design/proportions, only data replaced with
sample numbers. Never rebuild, shrink, or genericize a layout when
scrubbing it for the repo. Whenever a live card design changes, update
the repo example + preview in the same change, copying the design
exactly (private hub links/icons omitted in public examples is the
only allowed difference).

## Build a receipt / Firefly split-detail card

- Receipt style for Firefly split detail for a specific receipt and for Paperless receipt cards: monospace, centered merchant, date/time muted under it, dashed dividers, quantity lines like "2 x item" with prices right-aligned, subtotal and tax when known, bold TOTAL with item count.
- No "Thank you" line.
- End with a full-width "View in Paperless" button linking to the Paperless document when one exists; omit when there is no doc. Examples use a DOC_ID placeholder.
- Totals reconcile: items sum to subtotal, subtotal + tax = TOTAL, item count matches quantities. Category-sum splits show category lines in the same receipt frame.
- Examples: `cards/receipt-card-example.html`, `cards/split-transaction-detail-card-example.html`.


## HIG hierarchy, overflow, Immich album card (2026-12-19)

- Apple HIG hierarchy on every card: titles, eyebrows, subtitles, counts,
  and metadata grayscale; color reserved for the one main (hero) button
  (`#3b6ea5`, white semibold; smaller pill in a footer row, full width
  only as sole call to action). Never color eyebrow/title and button both.
- Card background is the original theme surface; do not force white.
- Real app logos (official asset, inlined SVG), never approximations.
- Overflow-proof: root `width:100%;max-width:100%;margin:0;
  box-sizing:border-box`, descendants `box-sizing:border-box;min-width:0`,
  images `max-width:100%`, grid columns `minmax(0,1fr)` never bare `1fr`.
- Immich album card: copy `cards/immich-album-card-example.html` exactly,
  data only; see `cards/immich-album-card-design.md`.
