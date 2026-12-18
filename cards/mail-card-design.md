# Mail cards — design

Three separate cards, one job each, same Apple HIG / Apple Health–style
template: indigo envelope mark + "Mail" top-left, item count top-right,
uppercase indigo section label (TODAY · full date / COMING / OUTGOING)
over a hairline, then plain rows with inset hairline dividers. No hub
icon, no source label, no explanatory footer on the card.

Examples (sample data only — every sender, item, date, window, and link
is fake; layout/proportions/animations are the exact live design):

- `mail-today-card-example.html` — arriving today: envelope row that
  expands in place to the carrier scan image, plus packages with a
  delivery window and status pill.
- `mail-coming-card-example.html` — on the way / not shipped yet:
  expected date, window when the carrier gives one, status pill.
- `mail-outgoing-card-example.html` — rare, updates only: one plain row
  per outgoing package, carrier under the label, status pill right.

Row anatomy: bold sender/retailer, muted contents line, small tertiary
carrier line (USPS/UPS/… or "Ordered <date>" before shipping); right
side is the bold date or delivery window, a status pill under it, and a
chevron when the row taps through. Whole row is the tap target.

Generic Package row: when the sender/contents must stay hidden, the
bold label is only "Package" and the carrier only (e.g. UPS) may show
under it — no sender, contents, store, tracking, or order detail. It is
a plain row: not tappable, no chevron, no link; the date/window and
status pill still show.

Status pills: green = Out for delivery, indigo = On the way, neutral =
Not shipped yet. Keep the pill text to the carrier's actual state; never
invent a window or date the carrier has not given.

Rules that matter:

- Today, Coming, and Outgoing are separate cards — never mix days or
  directions on one card. The count top-right matches the rows shown.
- Envelope rows use `details`/`summary`: tap expands the carrier scan
  image in place, chevron rotates. In examples the `img` src points at
  `example.invalid`; live cards embed/link the real scan. Never commit a
  real scan, address, or sender name to this repo.
- Package/order rows link to the carrier tracking or order page. In
  examples links point at `example.invalid`; never show a tracking or
  order number as card text. The generic "Package" row is the
  exception: carrier only (e.g. UPS), no link and no chevron.
- Delivered items clear off the active cards (archive them in the
  underlying tracker); a card with nothing in it is not sent.
- Keep the exact CSS/proportions when copying; replace only the data.
  Small-screen rules (≤380px) and `prefers-reduced-motion` are part of
  the design — keep them.
