---
name: food-tracking
description: Daily food tracking with a specific HTML card style: log meals from chat photos/descriptions, estimate calories/protein/carbs/fat, coach briefly on every log, and present the day as a calories-eaten card with macronutrient bars and meal sections. Use for every food log, meal photo, snack, and daily nutrition total.
---

# Food tracking

A food-specific skill so the food card has one specific style every time.
General card rules live in the `html-cards` skill; this skill owns the food
workflow and the exact food card layout.

## Logging workflow

1. The user sends a photo or description in chat. Estimate calories,
   protein, carbs, fat. State the estimate plainly; do not fuss over
   precision.
2. Log to the user's nutrition app of record, if they have one connected.
   Verify by reading the day's entries and totals back before reporting.
3. Meal slots: breakfast, lunch, dinner, snacks.
4. Coach briefly on every log: protein pace vs target, what the next meal
   needs to do. Evidence first, no pep talks. Facts and the agent's read
   labeled separately.
5. Corrections: when the user corrects a log, fix the app entry itself,
   re-read totals, then send a corrected card marked "corrected" in the
   date line.

## Targets

Set calorie and macro targets with the user, and make them add up:
protein and carbs are 4 cal/g, fat is 9 cal/g.

Example for a 3,000 cal goal: protein 200g (800 cal), carbs 325g
(1,300 cal), fat 100g (900 cal). Total exactly 3,000.

Record standing habits the user states (for example a daily coffee or
protein shake) with their macros, and log them when they actually happen,
not all at once in the morning if the user splits them through the day.

## The food card (specific style, do not improvise)

One HTML card via `widget.create_html_widget`, fallback_text
"Today's food log", embed token on its own line after one short chat line.
Theme variables only (`--hatch-widget-*`) for neutral colors, no emoji
icons, numbers with commas.

Layout, top to bottom:
1. Header: "TODAY · SAT DEC 12" small muted caps.
2. Big number eaten (34px) with "eaten", right side muted
   "1,740 LEFT / 3,000 TARGET". Green (#22a35a) progress bar,
   eaten percent of target.
3. MACRONUTRIENTS label, then three columns: Carbs red #d64541,
   Fat gold #c9a227, Protein teal #1f8aa0. Thin 6px bars with a light
   tint track, "162 / 325 g" under each.
4. Meal sections (Breakfast, Lunch, Snacks, Dinner) separated by top
   borders: meal name bold, section kcal big, item rows name left /
   kcal bold right, detail line muted, pending expected items muted
   with "not yet".
5. Coach read box on surface-muted: bold "Coach read:" then 1-2 sentences,
   protein pace and what the next meal must do.

Card shell: surface background, 1px border, 20px radius, 18px padding,
box-sizing border-box, max-width 100%. No fixed height, no inner scroll;
collapse earlier meals to one line if the card gets long.

## Chat text around the card

One short line before the card saying what was logged. Do not repeat the
card's numbers in prose. The coach read lives in the card, not duplicated
in chat.

- Icons: meal sections and macro columns get colored SVG icon chips (sunrise breakfast, sun lunch, cookie snacks, moon dinner; leaf carbs, droplet fat, dumbbell protein). No emoji icons.

- Full background cards : macro columns and meal sections are full tinted-background cards (color at low opacity, 14px radius), not plain rows with dividers.

- Small-phone friendly : design cards for narrow phones first. No wrapping units or numbers: value and target on separate lines, nowrap, min-width:0 on flex children, smaller padding/gaps.
