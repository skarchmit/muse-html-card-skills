---
name: food-tracking
description: Sergey's daily food tracking: log meals from chat photos/descriptions into his openNutrition app only, estimate calories/protein/carbs/fat, coach briefly on every log, and present the day as his specific HTML stat card. Use for every food log, meal photo, snack, latte, protein shake, and daily nutrition total.
---

# Food tracking for Sergey

Requested Dec 12, 2026: a food-specific skill so the food card has one
specific style every time. General card rules live in the `html-cards` skill;
this skill owns the food workflow and the exact food card layout.

## Logging workflow

1. Sergey sends a photo or description in chat. Estimate calories, protein,
   carbs, fat. State the estimate plainly; do not fuss over precision.
2. Log to his openNutrition app ONLY (Dec 11, 2026: "Always update my app.
   Don't do it locally anymore"). No Health Dashboard copy, no Google Sheet
   copy. https://food.karch.duckdns.org, LXC 125.
3. Insert route: via his VM to endor, `pct exec 125 -- docker exec
   opennutrition-db-1 psql -U opennutrition -d opennutrition`, table
   `diary_entries` (date, meal_slot, name, amount, unit, nutrients jsonb
   energy/protein/carbohydrate/fat, snapshot jsonb matching existing rows).
   Direct SSH to LXC 125 is refused; use pct exec. Verify by reading the
   day's entries and totals back before reporting.
   Snapshot guard (Dec 13, 2026 incident): an entry Muse inserted with an
   incomplete snapshot broke the app's Today page while other tabs loaded
   fine, in incognito too. Before inserting, read a known-good app-created
   row and copy its full snapshot key structure, filling every key. After
   inserting, read the new row back and compare its snapshot keys against
   that known-good row, not just the totals. A totals-only read-back does
   not prove the Today page will load. If Today fails while other tabs
   work, suspect the newest entry's snapshot first, before restarting
   anything or blaming phone cache.
4. Meal slots: breakfast, lunch, dinner, snacks. Protein shake goes in
   snacks, always after workout, never lunch.
5. Coach briefly on every log: protein pace vs target, what the next meal
   needs to do. Evidence first, no pep talks. Facts and Muse's read labeled
   separately.

## Standing food facts

- Targets: about 3,000 cal/day, 200g protein/day.
- Lattes: 2 every day, double shot, 8 oz Costco whole milk each,
  160 cal / 8g protein / 12g carbs / 8g fat each. Split morning and lunch
  (corrected Dec 12, 2026). Log the morning one automatically; log the
  second when he reports it or at lunch, never both in the morning.
- Simple protein shake: 1 cup milk + 2 scoops protein, about 390 cal,
  56g protein. Heavy shake (2 bananas, 2 scoops, 8 oz milk, 2 tbsp peanut
  butter) about 790 cal, 65.6g protein. Ask which only if unclear.
- Corrections: when he corrects a log, fix the app entry itself (update or
  delete the row, snapshot included), re-read totals, then send a corrected
  card marked "corrected" in the date line.

## The food card (specific style, do not improvise)

One HTML card via `widget.create_html_widget`, fallback_text
"Today's food log", embed token on its own line after one short chat line.
Theme variables only (`--hatch-widget-*`), no hard-coded colors, no emoji
icons, numbers with commas, no em dashes.

Layout, top to bottom:
1. Title row: "Today so far" bold left, "Sat Dec 12" muted right
   (add "· corrected" after a correction).
2. Four stat tiles on surface-muted, equal width: calories, protein,
   carbs, fat. Big bold number (20px), small muted label under.
3. Progress bars: "Protein pace" with "55 / 200g" muted right, accent bar;
   "Calories" with "1,260 / 3,000", accent bar at 65% opacity. Bar width =
   percent of target, capped at 100%.
4. Item rows under a top border: food name left, bold "800 cal · 44g P"
   right. Pending expected items (latte #2, shake) muted with "not yet".
5. No coach read / Muse read box (Sergey Dec 13, 2026: no Muse read on
   any cards). Facts only in the card; the brief coach line goes in chat.

Card shell: surface background, 1px border, 16px radius, 16px padding,
box-sizing border-box, max-width 100%. Tiles and coach box: surface-muted,
12px radius. Bars: 9px height, 99px radius, track surface-muted.

## Chat text around the card

One short line before the card saying what was logged, plus the brief
coach line in chat (never in the card, Dec 13, 2026). Do not repeat the
card's numbers in prose.

## Style update Dec 12, 2026 (supersedes tile layout above)

Sergey picked a screenshot style and approved it with one change: eaten
big, left small. Standard food card is now:
- Header: "TODAY · SAT DEC 12" small muted caps.
- Big number eaten (34px) with "eaten", right side muted "1,740 LEFT /
  3,000 TARGET". Green (#22a35a) progress bar, eaten percent.
- MACRONUTRIENTS: three columns Carbs red #d64541, Fat gold #c9a227,
  Protein teal #1f8aa0, thin 6px bars, "162 / 325 g" under.
- Meal sections (Breakfast, Lunch, Snacks, Dinner) separated by top
  borders: meal name bold, section kcal big, item rows name left /
  kcal bold right, detail line muted, pending items muted "not yet".
- No coach read box (superseded Dec 13, 2026, see above).
- Macro targets that add up to 3,000: protein 200g (800 cal),
  carbs 325g (1,300 cal), fat 100g (900 cal). Total exactly 3,000.

- Icons (Sergey Dec 12, 2026): food card meal sections and macro columns get colored SVG icon chips (sunrise breakfast, sun lunch, cookie snacks, moon dinner; leaf carbs, droplet fat, dumbbell protein). No emoji icons.

- Full background cards (Sergey Dec 12, 2026): macro columns and meal sections are full tinted-background cards (color at low opacity, 14px radius), not plain rows with dividers.

- Small-phone friendly (Sergey Dec 12, 2026): design cards for narrow phones first. No wrapping units or numbers: value and target on separate lines, nowrap, min-width:0 on flex children, smaller padding/gaps.

- ALWAYS send the food card with every log, no exceptions (Sergey Dec 13, 2026: "Why dont you always do it?"). Text-only food log replies are a miss.

## Last 7 days chart (approved Dec 13, 2026, "Love it")

Stacked bars by calories from each macro, never grams stacked (fat 9 cal/g
vs protein/carbs 4 cal/g would distort). Title says so: "FOOD · LAST 7 DAYS
· CALORIES FROM" with Protein / Carbs / Fat legend. Labeled y-axis always
(0 to 3,600 in 900 steps for his targets). Goal bar first, dashed and faded
(3,000 cal: protein 200g, carbs 325g, fat 100g), then one bar per day with
total on top. Three dashed baseline lines across all bars at the macro goal
boundaries (protein top 800, protein+carbs top 2,100, total 3,000): a
segment crossing its line means over that macro. Short nowrap date labels
(12/7 style, "Today" for today), small-phone friendly, no extra text lines
inside the card; protein grams and any read go in chat only.

## Separate simple cards (Sergey Dec 15, 2026, supersedes one combined card)

Sergey wants very simple separate cards, multiple cards per log/ask,
not one combined card:
1. Totals card: calories eaten big, carbs / fat / protein clearly shown
   with targets (3,000 cal, carbs 325g, fat 100g, protein 200g).
2. Meal cards: breakfast, lunch, dinner, snacks each its own card
   (only meals with items, plus dinner "not yet" if asked for full day).
   Item rows name left, kcal + protein right, nowrap.
3. Graph card: 7-day stacked CALORIES FROM chart as its own card,
   labeled y-axis, dashed goal bar first, short dates.
Send about 3 cards per log: totals, meals, graph. Small-phone first,
tinted sections 14px radius, colored SVG icon chips, no emoji,
no filler/footnote/coach box inside cards, coach line in chat only.
ALWAYS send cards with every food log, no exceptions.

## No-scroll cards (Sergey Dec 15, 2026)
Cards must never scroll internally and never clip content. No fixed
height, no max-height, no overflow hidden/auto on card or sections.
Content fits its natural height. If a meal has many items, split
breakfast / lunch / dinner / snacks each into its own card. Totals
own card, graph own card. Keep each card short enough to read whole
on a small phone without scrolling inside it.
