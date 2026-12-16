# Muse HTML card skills

Two agent skills for building in-chat HTML card widgets in Muse:

- **html-cards** (`html-cards/SKILL.md`): general card patterns: stat cards,
  availability Gantts, timelines, status summaries, comparisons, checklists.
- **food-tracking** (`food-tracking/SKILL.md`): a specific daily food log
  card style: calories eaten big, calories left small, a green progress bar,
  macronutrient columns (carbs red, fat gold, protein teal), meal sections,
  and a short coach read.
- **shared-cards** (`shared-cards/SKILL.md`): publish info cards as JSON
  to a private ntfy topic so two Muses render the identical card in each
  person's chat, weekly and monthly.
- **firefly-spending** (`firefly-spending/SKILL.md`): Firefly III spending
  cards in the same look: merchant history, category spending, and monthly
  spending with category breakdowns.

## Install

Copy a skill folder into your Muse custom skills directory:

```text
~/workspace/custom-skills/html-cards/SKILL.md
~/workspace/custom-skills/food-tracking/SKILL.md
~/workspace/custom-skills/firefly-spending/SKILL.md
~/workspace/custom-skills/shared-cards/SKILL.md
```

Then ask Muse to use HTML cards for a food log, timeline, or status summary.

## License

MIT. Use, copy, and adapt freely.

## What the cards look like

![Food card preview](previews/food-card.svg)

![Mail card preview](previews/mail-card.svg)

![Finances card preview](previews/finances-card.svg)

## Current card skills (updated 2026-12-16)

- `skills/html_cards/` — the html_cards skill: minimal, no-scroll HTML
  cards for chat, one item per card. Includes Finances, Spending
  categories, card-account, Tag card, and Tags-this-month designs.
- `cards/tag-card-example.html` — tag card example (sample data):
  ask for any tag/category, get current-year / previous-year /
  all-time totals plus a 12-month amounts table.
- `cards/spending-categories-card-example.html` — all spending
  categories, reconciling exactly to total spent (sample data).
- `cards/phone-sharing-card-design.md` — shared phone-plan bill:
  who paid, who owes, per-line split.

Notion stays the hub/catalog for day-to-day use; this repo is the
versioned source for card designs and skills. A family member's Muse
should copy the design from here and generate cards from its own
finance data — copy design, not data. All amounts in examples are
sample numbers.

Update flow: when a card or skill changes, commit the scrubbed design
here and update the Notion catalog row at the same time. Never commit
tokens, passwords, account numbers, addresses, or real finance data.
