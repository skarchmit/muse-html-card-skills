# Immich album card — design notes

Approved 2026-12-19. Copy `immich-album-card-example.html` exactly — same
layout, proportions, spacing, fonts, and colors; replace data only.
Never rebuild or restyle it.

- Whole card is one link to the album. No "Open Album" button, no footer.
- Original theme surface background (`var(--hatch-widget-surface)`),
  padding 22px, square outer corners. Do not force a white background.
- Header: real Immich logo (official inline SVG in the example) + bold
  14px "Immich" + muted 14px "· New Album" (never "Shared Album").
  Photo-count pill top-right: muted surface, muted 12px/600, image icon,
  real total (e.g. "5 Photos").
- Title 22px/800, grayscale primary, margin-top 20px. Album named for
  the known event ("YYYY <Event>") when calendar/chat context matches
  the photos' date and place; otherwise "YYYY-MM-DD · City". Never
  invent an event.
- Muted 13px metadata: calendar icon + full date; pin icon + venue/place
  (omit the row when unknown, never a placeholder).
- Mosaic margin-top 20px: columns `minmax(0,1.22fr) minmax(0,1fr)
  minmax(0,1fr)`, rows 118px 118px, gap 10px; first photo spans 2 rows,
  next 4 fill the 2x2; `object-fit:cover`; `border-radius:8px` exactly.
  1 photo = one full-width tile; 2-4 = adjusted grid, no empty cells;
  5+ = this 5-tile mosaic, pill shows the real total.
- HIG grayscale hierarchy: title/eyebrow/metadata grayscale; the Immich
  logo is the only color. No colored eyebrow, title, or button.
- Overflow-proof: root `width:100%;max-width:100%;margin:0;
  box-sizing:border-box`, every descendant `box-sizing:border-box;
  min-width:0`, images `max-width:100%`, grid columns always
  `minmax(0,...)` — never bare `1fr`.
- Small text with breathing room; no scrolling; theme-aware.
