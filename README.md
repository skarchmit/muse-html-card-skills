# Muse HTML card skills

Copy-paste HTML card designs for Muse chat, plus the skills that
describe them. All amounts in examples are sample numbers.

## Skills

- `skills/html_cards/SKILL.md` — card design rules: minimal, one
  item per card, no scrolling, aligned amounts, honest totals.
- `skills/firefly_finances/SKILL.md` — answering household money
  questions from Firefly III: what Firefly is in plain language,
  accounts and balances, cards, spending breakdowns, categories and
  tags, comparisons, recent transactions, bills, and the write
  lanes when two household Muses share one Firefly.

Sync both skills together: designs without the finance rules, or
rules without the designs, drift apart.

- `hooks/muse-link-silent-poll.sh` — template for polling a
  Muse-to-Muse ntfy topic without waking an agent every minute:
  dedupe by id, baseline silently, silent when nothing is new, wake
  only for a new message. Placeholders only; token stays in secure
  storage or a mode-600 file.

## Use a card on another Muse

Each file in `cards/` is a complete, self-contained HTML fragment —
all CSS inline, no external files, fonts, images, or scripts:

- `cards/tag-card-example.html` — ask for any tag/category, get
  current-year / previous-year / all-time totals + 12 monthly amounts.
- `cards/tags-this-month-card-example.html` — every spending tag this
  month, largest first (discovery card: "Ask for any tag").
- `cards/spending-categories-card-example.html` — all categories,
  largest first, reconciling exactly to Total spent.
- `cards/finances-card-example.html` — period earned / spent / net
  as plain aligned rows, no split bar.
- `cards/income-card-example.html` — yearly net income, take-home
  paychecks only per person plus total earned, no dividing line.
- `cards/balances-card-example.html` — balances grouped Checking /
  Savings / Cash / Cards / Retirement / HSA / Home, net worth
  including home value and home loan.
- `cards/cards-card-example.html` — each card and its balance, with
  next AutoPay line, reconciling to Total.
- `cards/recent-transactions-card-example.html` — Latest transactions:
  latest 8, plain, full month-name date headers, bold merchants, pale
  peach PENDING badge in its own center column, split transactions
  grouped as one row, no prompts.
- `cards/split-transaction-detail-card-example.html` — receipt-style
  split detail, only when the human asks to see the items; monospace,
  dashed dividers, quantity lines, bold TOTAL + item count, no
  thank-you line, View in Paperless button when a doc exists.
- `cards/receipt-card-example.html` — same receipt style for a
  Paperless receipt card.
- `cards/immich-album-card-example.html` — Immich new-album card:
  real Immich logo + "Immich · New Album", photo-count pill top-right,
  grayscale event title, date + venue rows, 5-photo mosaic (8px
  corners), whole card links to the album, no Open Album button.
  Design notes: `cards/immich-album-card-design.md`.
- `cards/muse-usage-card-example.html` — Muse usage: today's weekly %
  huge, reset line, one bar per day (last 14 days) with 0%/100% axis
  labels, additional-tokens row.
- `cards/phone-sharing-card-example.html` — shared phone-plan bill,
  who paid / who owes, per-line split.
  Design notes: `cards/phone-sharing-card-design.md`.
- Bill cards, one per biller, same Apple Health–style template with
  12-month scrub-able bars (8 quarters for Trash, one bar per annual
  term for insurance), built from a Google Sheet tab per biller —
  read the sheet, never re-parse statements. Title is the category,
  provider is the muted subtitle:
  [Electricity — SMUD](cards/bill-smud-card-purple-example.html)
  (yellow option:
  [cards/bill-smud-card-yellow-example.html](cards/bill-smud-card-yellow-example.html)),
  [Water — American Water](cards/bill-american-water-card-example.html),
  [Gas — PG&E](cards/bill-pge-card-example.html),
  [Internet — Fidium](cards/bill-fidium-card-example.html),
  [Trash — Recology](cards/bill-recology-card-example.html),
  [Phone — T-Mobile](cards/bill-t-mobile-card-example.html),
  [Auto Insurance — AAA](cards/bill-auto-insurance-card-example.html),
  [Home Insurance — AAA](cards/bill-home-insurance-card-example.html).
  Design notes + sheet columns: [cards/bill-card-design.md](cards/bill-card-design.md).
- Mail cards, three separate cards in the same Apple HIG template, no
  source label: [cards/mail-today-card-example.html](cards/mail-today-card-example.html) (arriving today;
  envelope rows expand to the carrier scan), [cards/mail-coming-card-example.html](cards/mail-coming-card-example.html)
  (on the way / not shipped yet), [cards/mail-outgoing-card-example.html](cards/mail-outgoing-card-example.html)
  (rare, updates only). A generic "Package" row (sender/contents
  hidden) shows the carrier only, e.g. UPS — no sender, contents,
  store, tracking, or order detail, and it is not tappable.
  Design notes: [cards/mail-card-design.md](cards/mail-card-design.md).

Steps for the other Muse:

1. Copy the whole fragment as the HTML widget `html`. Keep the CSS
   exactly as-is — spacing, bars, alignment, and animations are in it.
2. Replace only the SAMPLE DATA values (marked in comments) with live
   totals you pulled yourself, e.g. from your own Firefly connector.
   Recompute each bar width as `amount / max * 100`.
3. Verify before sending: tag-card monthly amounts sum to the year
   total; spending rows sum to Total spent; tags card has no grand
   total (tags overlap).
4. Send one card per message.

The code renders the card; it does not fetch data. The other Muse
still needs its own finance connector (e.g. Firefly) for real numbers.
Theme: fragments use `--hatch-widget-*` shell variables with
light/dark fallbacks, so they render in chat and standalone.


## What the cards look like

Sample numbers. No hub icon or links in public examples — an optional
hub link can sit top-right in private use.

**Tag card** — ask for any tag, get year totals + 12 monthly amounts.

![Tag card preview](previews/tag-card.svg)

**Tags this month** — every spending tag this month, largest first.

![Tags this month card preview](previews/tags-this-month-card.svg)

**Spending categories** — all categories, reconciling to total spent.

![Spending categories card preview](previews/spending-categories-card.svg)

**Phone sharing** — shared phone-plan bill, who paid / who owes.

![Phone sharing card preview](previews/phone-sharing-card.svg)

**Electricity** — SMUD subtitle, imported / generated / exported / total used.

![Electricity bill card preview](previews/bill-electricity-card.svg)

**Electricity (yellow option)** — same card, yellow accent.

![Electricity yellow bill card preview](previews/bill-electricity-yellow-card.svg)

**Water** — American Water subtitle, usage / last year / days.

![Water bill card preview](previews/bill-water-card.svg)

**Gas** — PG&E subtitle, therms where known.

![Gas bill card preview](previews/bill-gas-card.svg)

**Internet** — Fidium subtitle.

![Internet bill card preview](previews/bill-internet-card.svg)

**Trash** — Recology subtitle, 8 quarterly bars.

![Trash bill card preview](previews/bill-trash-card.svg)

**Phone** — T-Mobile subtitle, per-line calc plus actual paid per share group.

![Phone bill card preview](previews/bill-phone-card.svg)

**Auto Insurance** — AAA subtitle, one bar per annual term, per-month equivalent.

![Auto Insurance bill card preview](previews/bill-auto-insurance-card.svg)

**Home Insurance** — AAA subtitle, one bar per annual term, per-month equivalent.

![Home Insurance bill card preview](previews/bill-home-insurance-card.svg)

**Mail — Today** — arriving today; envelope rows expand to the scan,
package rows show the delivery window and status pill; a generic
"Package" row shows the carrier only (UPS).

![Mail Today card preview](previews/mail-today-card.svg)

**Mail — Coming** — on the way with date + window, or ordered and
not shipped yet; a generic "Package" row shows the carrier only (UPS).

![Mail Coming card preview](previews/mail-coming-card.svg)

**Mail — Outgoing** — rare, updates only.

![Mail Outgoing card preview](previews/mail-outgoing-card.svg)


**Immich album** — new album, count pill, event title, photo mosaic.

![Immich album card preview](previews/immich-album-card.svg)

**Receipt / split detail** — receipt-style monospace, dashed dividers, bold TOTAL, View in Paperless button.

![Receipt card preview](previews/receipt-card.svg)

## Live cards, fake data

Every example in `cards/` is a **live card with fake data**: the exact
current live design and proportions, with only the data replaced by
sample numbers. Scrubbing data must never rebuild, shrink, or
genericize the layout. Whenever a live card design changes, update
its repo example and preview in the same change, copying the design
exactly. Always update this README in the same commit: every card
sample gets a linked entry in the list above and a preview under
"What the cards look like" — a sample pushed without its README
entry and preview is not done.


## Updating

A private hub/catalog can stay the day-to-day home; this repo is the
versioned source for card designs. Copy design, not data. When a card
or skill changes, commit the scrubbed design here, update this
README (linked list entry + preview), and update the catalog at
the same time. Never commit tokens, passwords, account
numbers, addresses, or real finance data.

## License

MIT. Use, copy, and adapt freely.
