---
name: shared-cards
description: Shared info cards between two Muses via a private ntfy server: publish weekly and monthly spending/calendar cards as JSON to the family-cards topic, and render received cards in chat in the food-card look. Use for the weekly/monthly shared card jobs and any "send this card to both of us" request.
---

# Shared cards 

One Muse publishes card
data, both Muses render the identical HTML card in their own chat.

## Transport

- ntfy topic `family-cards` on your ntfy server. Automation user
  `serge` has read-write (granted Dec 12, 2026). Credentials live on
  your VM in `/home/muse/.ntfy-bills` (never print values).
- Publish: POST JSON to the topic with title `family-card`.
- Poll: GET the topic with `?poll=1&since=<window>` and basic auth.
- ntfy cache is short (about 24h). Cards are also rendered immediately
  in the publisher's chat by the publishing job, so a missed poll loses only
  the second copy, never the data. Re-publish on request.

## Card payload (JSON)

```json
{
  "kind": "weekly-spending | monthly-spending | balances | calendar | custom",
  "title": "WEEK OF DEC 7",
  "big": "$1,234",
  "big_label": "spent",
  "right": ["7 DAYS", "VS $1,100 LAST WEEK"],
  "bar_pct": 62,
  "bar_color": "#22a35a",
  "rows": [{"label": "Groceries", "value": "$320", "note": "26%", "bar_pct": 26, "color": "#1f8aa0"}],
  "read": "One line, labeled Muse read in the render.",
  "range": "Dec 7-13, 2026",
  "published": "2026-12-13T18:00:00-08:00"
}
```

Rules: verified numbers only, exact date range always, withdrawals only
for spending (transfers and card payments are not spending), no account
numbers, balances only on the balances card the owner asked for.

## Render

Same look as `food-tracking` / `firefly-spending`: surface shell, 20px
radius, 18px padding, header muted caps, big number 34px, right stats
muted, 10px main bar, category rows with 6px bars, read box at bottom.
One short chat line before the card. Theme variables for neutrals.

## Schedule (the publishing Muse)

- Weekly: Sundays about 6:00 PM, week spending by category plus the
  coming week's calendar highlights.
- Monthly: 1st about 9:30 AM, previous month spending by category.
- Each run: build payload, post to family-cards, render in the publisher's
  main chat, log to the digest log.

## The receiving Muse (set up once)

1. Install this skill plus `html-cards` from the GitHub collection.
2. Get ntfy read access to `family-cards` (the owner grants the receiving Muse a
   read-only user; credential stored on her side, never in chat).
3. Scheduled poll a few times a day; on a new `family-card` post,
   render it in their chat with the render rules above. Dedupe by
   `published` timestamp.
