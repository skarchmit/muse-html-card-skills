# Bill cards — design and data source

One card per biller, same template, Apple Health inspired: white surface,
colored icon + category title top-left with the provider as a smaller muted
subtitle (e.g. "Electricity" / "SMUD", "Water" / "American Water"), small light-gray "Statement ›" text top-right
(no big button, no hub icon), period under the title, large bold amount with
muted status, generous whitespace, pastel bars with the selected bar in the
full accent color, Y-axis min/max labels on the far right (never overlapping
the chart), month labels under the bars.

Examples (sample data only — every amount, usage figure, and document id is
fake; layout/proportions/animations are the exact live design):

- `bill-smud-card-purple-example.html` — Electricity / SMUD, purple (chosen)
- `bill-smud-card-yellow-example.html` — Electricity / SMUD, yellow (option)
- `bill-american-water-card-example.html` — Water / American Water, teal,
  usage / last year / days
- `bill-pge-card-example.html` — Gas / PG&E, flame orange, therms where known
- `bill-fidium-card-example.html` — Internet / Fidium, Wi-Fi blue
- `bill-recology-card-example.html` — Trash / Recology, brown, 8 quarterly
  bars (thicker), delta vs last quarter, per-month equivalent
- `bill-t-mobile-card-example.html` — Phone / T-Mobile, magenta, per-line
  calc plus actual paid per share group
- `bill-auto-insurance-card-example.html` — Auto Insurance / AAA, blue, one
  bar per annual term, per-month equivalent, delta vs prior term
- `bill-home-insurance-card-example.html` — Home Insurance / AAA, sky blue,
  one bar per annual term, per-month equivalent, delta vs prior term

## Source of truth: Google Sheet

The card is built from a Google Sheet, never by re-parsing statements.
One tab per biller (e.g. "Bills - T-Mobile", "Bills - Fidium",
"Bills - SMUD", "Bills - Recology", "Bills - American Water", "Bills - PG&E").
When a bill arrives, parse it once and append/update one row in that tab;
to build the card, read the sheet only.

Common columns: Month/Quarter, Period, Amount, Status, Pay label/date,
Delta vs prev, Paperless doc ID, Statement link, Source/notes. Biller tabs
add their own columns (SMUD: Imported/Generated/Exported/Total used kWh,
where Total used = Imported + Generated − Exported; American Water:
usage/last-year gallons/days; T-Mobile: gross, per-line calc, and actual
paid per share group; PG&E: therms).

Rules that matter:

- Bars are labeled by **statement month**, not payment month, so the
  Statement link opens the matching statement. The pay/AutoPay date is
  shown as text on the card.
- Show the last 12 statement months (8 quarters for Trash, annual terms
  for insurance) even when
  the sheet holds more history.
- A row with no statement shows gray "No statement" with no chevron in the
  same top-right slot, non-tappable. Missing numeric values show dashes in
  the same slots, fixed height, so the card never jumps.
- Tap/drag/scrub the bars to inspect a month: amount, period, pay date,
  delta, detail row, and Statement link all follow the selected bar.
  Selection is sticky.
- **Bars are static HTML** with inline heights/backgrounds. JS only handles
  scrub/selection/recoloring — JS-created bars may not render in chat.
  Bar height = `(amount − yMin) / (yMax − yMin) × 118px`, minimum 14px
  (18px quarterly).
- Keep the bar spring/delta pop animation, but the main amount sets
  instantly — never count it up or down.
- One accent color per biller, consistent across months, so the card is
  recognizable at a glance. Keep the exact CSS/proportions when copying;
  replace only the history data.
- Statement links in the examples point at `example.invalid`; in live use
  they come from the sheet's statement-link column.
