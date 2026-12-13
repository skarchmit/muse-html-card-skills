---
name: firefly-spending
description: Show Firefly III spending as HTML cards in a clean stat-card look: merchant history, category spending, and what was spent this month. Use for "how much did I spend at X", "what did I spend on groceries", "what did I spend this month", and any Firefly spending question.
---

# Firefly spending cards

Merchant history, categories, and monthly spending, all in one consistent
card look. General card rules live in the `html-cards` skill; the visual
style matches the `food-tracking` card.

## Data source

Firefly III through its REST API (`/api/v1`), via whatever connector or
token setup the user has. Prove access with a harmless read (the about
endpoint) before the first data read in a conversation. Never print or
store API tokens.

Counting rules, always:
- Spending = withdrawals only. Transfers are not spending. Credit card
  payments are transfers to the card account, never spending.
- Income is separate from spending; reimbursements are not income.
- State the exact date range on the card. Note pending transactions if
  included. Verify totals from the API response before reporting; never
  estimate a total.
- Numbers with commas, money to cents only when it matters, otherwise
  whole dollars on cards.

## The three cards

### Merchant history ("how much at Costco?")
Header: "MERCHANT · COSTCO". Big number: total spent in the range, with
"spent" label; right side muted: transaction count and average.
Bar: this period vs previous period, or share of category.
Breakdown rows: by month (or by category if one month), name left,
amount bold right, count muted under.
Recent transactions section: date + description left, amount right,
latest 5-8, older collapsed to a monthly total line.
Read box: one line, trend vs previous period, labeled as the agent's read.

### Category spending ("what did I spend on groceries?")
Header: "CATEGORY · GROCERIES". Big number: category total this month;
right side: last month total and percent change.
Bar: this month vs last month.
Top merchants rows: merchant left, amount bold right, share percent muted.
Weekly rows if the month is long. Read box as above.

### Month spending ("what did I spend this month?")
Header: "DECEMBER 2026". Big number: total spent so far; right side:
same point last month or full last month, labeled which.
Bar: spent vs last month total.
Category rows, largest first: category left, amount bold right, share
percent and a thin bar under each. Top 6-8 categories, rest grouped as
"Everything else".
Read box: biggest mover vs last month, one line.

## Style

One HTML card via `widget.create_html_widget`, embed token on its own line
after one short chat line. Theme variables only for neutrals, no emoji
icons.
- Shell: surface, 1px border, 20px radius, 18px padding.
- Header small muted caps, big number 34px, right side muted caps stats.
- Main bar 10px, green #22a35a for under/at pace, red #d64541 when over
  the comparison. Thin breakdown bars 6px, teal #1f8aa0 / gold #c9a227 /
  red #d64541 rotating by row.
- Sections separated by top borders, rows name left / amount bold right,
  detail muted under.
- No fixed height, no inner scroll. Collapse older detail to totals.
- Chat text: one line naming the range and total. Do not repeat the card.

### Merchant history graph
Given a merchant and a period (a year, a month, or a range), show:
- Header "MERCHANT · COSTCO · 2026", big total spent, right side count
  and monthly average.
- Monthly bar graph: 12 vertical rows for a year, January at top (or weekly rows for a
  month): month left, horizontal teal #1f8aa0 bar, value right, peak
  red, current month gold #c9a227. Pure HTML/CSS, no chart library.
  Vertical rows, not columns, columns cut off on phone screens.
- Peak month called out in the read box, plus recent transactions
  (latest 5) under the graph.
- Itemized splits count as lines, not purchases; say so if the count
  looks high. Totals still sum the splits, which is the real spend.

### Account balances card
"How much is in each account", same look, sections: Checking and savings,
Cards, Retirement, Home. Big number: checking plus savings total.
Card balances shown as Firefly shows them; negative credit-card balance
means owed. Never label a card balance with a caveat in the card; if a
balance looks wrong, fix the data first or leave it out, and raise
doubts in chat only. Home section: value, mortgage, equity.

### Spending graph card
Total spending by month for a year, same graph look as merchant history:
header "SPENDING · 2026", big year total, right side monthly average,
12 vertical rows, January at top, month left, horizontal teal bar,
value right, peak month red, current month gold. Vertical, not columns:
columns cut off on his phone screen. Read box names what drove the peak months.
Current month is month to date and labeled so.

### Income graph card
Income by month for a year, vertical rows January at top, green bars,
peak red, current month gold. Use the revenue-account insight endpoint
(paychecks are often uncategorized, category insight misses them).
Exclude home value gains from cash income and say so; paper appreciation
is not money in. Reimbursements are not income. Read box names peak
drivers vs normal paycheck months.

## Story format
Finance cards can follow a story style: one fixed screen per slide,
top-aligned, no inner scrolling, swipe or tap dots to move, big numbers
tight under small labels, minimal text. Color code brought in green,
spent red, saved blue. Annual summary story: opener (year, brought in,
spent, saved), income by month, spending by month, where it went,
accounts, end slide.
- Accounts are separate story slides, not one scroll: Liquid
  (Checking, Savings, Cash, HSA, one line each), Retirement (per
  account), Cards (each card individually, including $0 cards), Home
  (value, mortgage, equity). Each slide gets a colored icon chip and
  a big group total. Cash is its own line, not folded into Savings.
- NEVER put caveat or footnote text in a card. No explanations or
  disclaimers inside cards. If a number is wrong, fix the data first
  or leave it out; discuss doubts in chat.

## Duplicate guard
Firefly can double-count pending transactions: a "Pending: ..." copy
and the final both post, and card payments can appear as both a
withdrawal and a transfer. Before trusting balances, scan recent
transactions for pending duplicates and withdrawal-plus-transfer
pairs of the same amount and date; delete the pending copy and the
withdrawal copy, keep the final and the transfer. Make this a
standing check in the daily review, not a one-off fix.
