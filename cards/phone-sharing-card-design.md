# T-Mobile card design 

Layout (from a reference screenshot):

1. Header row: magenta T-Mobile "T" mark (#e20074, bold text glyph, no
   image), title `T-Mobile` with the month as a small muted subheading
   under it (e.g. `December`) — no dash, month never in the title line
    — and a Due pill top-right
   (`📅 Due Jan 3`) ONLY when the due date is verified from the bill
   (Paperless). Never invent it — never copy a due date from a screenshot. Omit the pill if due date unknown.
2. `BILL OVERVIEW` panel (rounded ~18px, surface bg, 1.5px border):
   two big tabular numbers side by side — Total Bill (gross) / Per Line
   (gross/6), labels muted underneath.
3. `LINES & PAYMENTS` panel, same style: one row per person —
   name left, status pill, amount right (tabular-nums, right-aligned,
   accountant-aligned decimals). Inset hairline dividers between rows.
   - Labels: one row per payer/group, using the names they go by.
     No ×2 suffixes.
   - PAID pill: green tint bg, green text. Amount = actually paid/covered
     .
   - OWES pill: amber tint bg, amber/brown text, soft pulse. Amount =
     what they still owe (per-line × their lines, minus any partial
     payment), e.g. Alex OWES $30.00. Never show $0.00 for unpaid.
   - Extra charges: add to that person's owed amount; one small muted
     note line under the panel naming the extra.
4. Fancy animation : header/overview fade-up, rows
   slide in staggered ~80ms, pills pop in, OWES pill soft pulse.
   `@media (prefers-reduced-motion: reduce)` disables all animation.
5. Square outer card corners (panels inside may be rounded), max-height
   520px, no scrolling, theme-aware (`--hatch-widget-*` vars); magenta T
   and green/amber pills stay constant in both themes.

Sample: gross $180.00, 6 lines, $30.00 per line.
Household PAID $60.00 · Parents PAID $60.00 · Grandma PAID $30.00 ·
Alex PAID $30.00 — all paid.
Gross = autopay amount + any employer credit, when the bill is not in hand.
