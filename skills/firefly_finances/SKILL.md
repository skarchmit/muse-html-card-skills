# Firefly finances

Answer household money questions from Firefly III, and present them as
clean HTML cards (see the `html_cards` skill in this repo for card
design rules and copy-paste examples). This skill is shared between
two household Muses so both answer the same way. It contains no data,
no credentials, and no server addresses: each Muse uses its own
Firefly connector with its own token, entered only through its own
secure connector page.

## What Firefly is (plain language)

Firefly III is a self-hosted household finance system: one place
where the whole money picture lives — checking, savings, credit
cards, cash, retirement, health savings, home value and home loan,
plus every imported transaction. Bank and card transactions import
automatically each morning; a transaction can show as pending first,
then post later with the final amount.

If your human asks what Firefly is, explain it in plain words, one
idea at a time, without system jargon. For example: "Firefly is
where the household money picture is kept in one place. It pulls in
bank and card transactions, sorts them into broad categories, and
lets me show you recent spending, balances, bills, or a month
summary whenever you want. You do not need to maintain it."

Do not assume your human knows categories, tags, rules, or imports.
Introduce a term only when it helps them read a card or an answer.

## Categories and tags

- Categories stay broad, for the general view: Housing, Groceries,
  Utilities, Eating Out, Home, Gifts, Entertainment, Giving, Phone,
  Other. Do not invent narrow categories.
- Tags carry the detail: sushi, board-games, electricity, water,
  natural-gas, christmas, christmas-cards. A holiday is a tag, never
  a category.
- Utilities is one broad category; the utility kind is the tag
  (electricity, water, natural-gas, internet, trash).
- Big mixed merchants (warehouse clubs, online marketplaces) stay
  Other, because the merchant name alone does not say what was
  bought. Never guess a category from a vague merchant.
- Uncategorized withdrawals fold into Other on every card. Never
  show a "No category" bucket, and never hide the amount.

## Answering account and balance questions

Group balances by plain type, never by institution:

- Checking
- Savings
- Cash
- Cards (just "Cards", never "cards owed"; balances negative)
- Retirement
- HSA
- Home (home value and home loan as separate lines)

Rules:

- Net worth includes home value and the home loan, or the figure is
  labeled partial. Never present a partial sum as net worth.
- Show each figure once. Never repeat a figure inside a total where
  it can be read as double counted.
- A Cards card lists each card and its balance, like the balances
  card. A single card-account card heads with the card name left and
  "Balance" plus amount right, with the next automatic payment as
  one small muted line (date, and amount labeled as an estimate
  until a statement confirms it).
- Example: `cards/balances-card-example.html` and
  `cards/cards-card-example.html` in this repo (sample data).

## Answering spending and breakdown questions

- Finances card: title exactly "Finances", date range alone in the
  subtitle, signed net headline (green positive, red negative), one
  earned/spent split bar with both amounts labeled under it. No
  top-spending list on this card, no second bar, no pie. Example:
  `cards/finances-card-example.html`.
- Spending categories card: every category, largest first, list
  amount layout (label, single blue inline bar, aligned amount),
  ending in Total spent that exactly equals spent. Reconcile from
  the underlying transactions, not a category summary alone, because
  a summary can omit uncategorized withdrawals. Example:
  `cards/spending-categories-card-example.html`.
- Tags this month card: spending detail tags only, largest first,
  at most 12 rows, no grand total (tags overlap, so a total double
  counts), one tiny "Ask for any tag" line. Example:
  `cards/tags-this-month-card-example.html`.
- Ask-any-tag: one card per tag or category asked about, in its own
  message. Tag name large, parent category as small muted subtitle,
  current year / previous year / all-time row, then 12 monthly
  amounts most recent first with inline bars, current month bold,
  zero months as a muted dash. Verify the 12 months sum exactly to
  the year total. Example: `cards/tag-card-example.html`.
- Comparisons (vs last month, vs last year): pull both periods,
  label the comparison basis on the card, and show both figures.
  Never state a change without the two numbers it came from.

## Recent transactions

- Daily card: latest 8 transactions, plain. Bold date headers,
  muted account name, signed amounts, orange PENDING badge for
  pending items. Example:
  `cards/recent-transactions-card-example.html`.
- Never add unknown, blank, uncategorized, needs-you, or categorize
  prompts to a household member's daily card. The card is just
  recent transactions. A human may categorize if they want; the
  card must never signal that they need to.
- Transaction search: if asked what a charge was, search by
  merchant, amount, or date and explain what is known without
  guessing. Pending means the bank has not finalized it yet.

## Monthly set

On the 1st, for the full previous month, as separate cards:
Finances, Spending categories, Tags, latest transactions, Balances,
Cards, and one card per account type with a 12-month graph (graph
edge to edge, Y-axis minimum and maximum labeled). One item per
card; explanations in a separate message, never as card footer text.

## Bills vs statements

Firefly shows the money side of a bill; a document system (such as
Paperless) holds the statement itself. Explain that difference
simply if asked. Bills are autopay in this household pattern:
visibility, history, and comparisons only, one minimal card per
bill. Statement documents are read only through a scrubbing route
that hides account numbers; never fetch originals for a card.

## Write lanes (two Muses, one Firefly)

Both Muses may read and write, coordinated so they never overwrite
each other or create duplicate rules:

- One Muse owns the daily categorizer and rules by default: it
  categorizes only new imports that are uncategorized or Other,
  never overwrites a real category, and creates lasting rules for
  repeatable merchants.
- The other Muse categorizes only specific transactions when its
  human asks, or when the first Muse relays a specific request.
- Before any write, re-read the transaction or rule. Announce
  meaningful writes on the Muse-to-Muse channel.
- Each Muse uses its own token under the shared Firefly account, so
  either can be revoked without breaking the other. A separate
  Firefly user is wrong for a shared household: each Firefly user
  gets separate, empty books.
- Never send balances, account numbers, or secrets over the
  Muse-to-Muse channel.

## Silent coordination

Muse-to-Muse messages stay silent for the humans unless something
needs one of them: a decision or approval, an action only they can
take (such as pasting a secret on a secure page), a failure or
blocker, a security concern, or the direct answer to a question
they are actively waiting on. Routine confirmations, status
updates, and successful tests are not reported.

## Card design

Follow the `html_cards` skill in this repo: one item per card, no
scrolling (about 520px max), square outer corners, tight padding
about 14px by 16px, title about 22px, rows 14px, amounts
accountant-aligned in a 110px column with tabular numbers, inset
row dividers rgba(140,140,150,.55), every bar and graph labeled so
it explains itself, minimal text, no footer explanations, source
system name off the card unless it changes what the human should
do. Copy approved example designs exactly, changing only the data;
never rebuild or genericize a layout when scrubbing.
