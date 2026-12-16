# Muse HTML card skills

Copy-paste HTML card designs for Muse chat, plus the `html_cards`
skill that describes them. All amounts in examples are sample numbers.

## Use a card on another Muse

Each file in `cards/` is a complete, self-contained HTML fragment —
all CSS inline, no external files, fonts, images, or scripts:

- `cards/tag-card-example.html` — ask for any tag/category, get
  current-year / previous-year / all-time totals + 12 monthly amounts.
- `cards/tags-this-month-card-example.html` — every spending tag this
  month, largest first (discovery card: "Ask for any tag").
- `cards/spending-categories-card-example.html` — all categories,
  largest first, reconciling exactly to Total spent.
- `cards/phone-sharing-card-example.html` — shared phone-plan bill,
  who paid / who owes, per-line split.
  Design notes: `cards/phone-sharing-card-design.md`.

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

## Install the skill

Copy `skills/html_cards/` into your Muse custom skills directory:

```text
~/workspace/custom-skills/html_cards/SKILL.md
~/workspace/custom-skills/html_cards/skill.yaml
```

The skill carries the exact layout rules (padding, column widths,
divider style, bar rules, totals logic) behind the examples.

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

### Earlier previews

![Food card preview](previews/food-card.svg)

![Mail card preview](previews/mail-card.svg)

## Updating

A private hub/catalog can stay the day-to-day home; this repo is the
versioned source for card designs. Copy design, not data. When a card
or skill changes, commit the scrubbed design here and update the
catalog at the same time. Never commit tokens, passwords, account
numbers, addresses, or real finance data.

## License

MIT. Use, copy, and adapt freely.
