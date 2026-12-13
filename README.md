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
