# Monthly Snapshot — JSON Format Reference

This is the exact shape the app expects when you paste a snapshot into
**Widget 09 · Monthly Data Update**. Give this file to whatever process
generates your monthly JSON (e.g. a Claude conversation fed your bank
statement) so its output loads cleanly.

## Run this as a conversation, not a conversion job

A bank statement only tells you about money that moved through the
current account — it says nothing about pension values, savings account
balances that had no activity, or whether a savings goal's target has
changed. Do not treat "process the statement" as the whole task. Work
through the checklist below **widget by widget, in order, asking a
direct question for anything the statement can't answer** — the point is
to surface what needs updating, not to silently omit it because it wasn't
handed to you unprompted.

Start every monthly session by asking for **Copy Current Data as JSON**
from Widget 09 (the current full state) — you need it as a baseline
before you can produce a sensible merge/replace update, and so you're not
guessing at what's already on record (existing savings goal targets,
open rolling actions, current account labels, etc.).

1. **Net Worth (Widget 02)** — the one most likely to get silently
   skipped, so ask explicitly, one line at a time, don't assume "no
   change" without asking:
   - Current balance for **every** asset already listed (by name) — the
     statement won't show savings/investment accounts that had no
     transactions this month, so ask for each one directly.
   - **Pension value(s)** — always ask, for both people if joint. This
     needs a separate source (provider portal or statement), never
     inferred from the current account.
   - Mortgage balance — usually only changes with a mortgage statement,
     not the current account; ask if one's arrived.
   - Property value estimate — ask if they have a reason to update it
     (rare; skip asking every month if they've said it's annual-only).
2. **Story of the Month (Widget 03)** — ask reflective questions rather
   than inventing a narrative from numbers alone: *"What stood out this
   month? Any one-off costs, wins, or overspend worth explaining?"* Draft
   the paragraphs from their answer, then show it back for approval.
3. **Where We Spend (Widget 04)** — this part genuinely does come from
   the statement. Categorise transactions per the fixed category list
   below; ask about anything ambiguous rather than guessing.
4. **What We Contribute (Widget 05, joint version only)** — ask each
   person's regular contribution and any top-ups/drawdowns for the
   month, same as spend: don't infer from the joint account alone if a
   personal top-up came from elsewhere.
5. **Savings Goals (Widget 06)** — always ask: *"Any change to a savings
   goal — new target amount, new target date, or a new goal to add?"*
   Current balances come from Net Worth automatically (goals link to an
   asset by name), so this question is specifically about the target/date,
   not the balance.
6. **Next Month's Forecast (Widget 07)** — fully computed by the app from
   the above. Nothing to ask here.
7. **Rolling Actions (Widget 08)** — ask: *"Any open action now
   resolved? Anything new to raise from this month's review?"* Since this
   key fully replaces on include, carry forward the existing list (from
   the "Copy Current Data as JSON" baseline) with edits applied, don't
   drop items that weren't mentioned.
8. **`meta.currentAsOfDay`** — ask what day the statement data runs to,
   or whether the month is fully closed.

Only after working through all of the above should you assemble and
output the final JSON, following the schema below.

## How loading works

- Paste JSON into the Widget 09 box, click **Apply Locally** to preview
  in your browser only, then **Save to Cloud** to make it live for both
  of you.
- **Partial updates are fine, and work two different ways depending on
  the key:**
  - `spend` and `contrib` are **merged**, not replaced. Include only the
    new month's data and it's added alongside everything already there —
    existing months, categories, and rows you don't mention are left
    untouched. You never need to resend the full history.
  - Every other key (`household`, `principles`, `netWorth`,
    `moneyApproaches`, `savingsGoals`, `nextMonthConfig`, `story`,
    `actions`, `meta`) is a **full replace** if included at all — it
    represents current state, not a history, so send the complete
    current value of that key, not a delta. A typical monthly update
    only needs to include `netWorth`, `spend`, `contrib`, `story`,
    `actions`, and `meta`; the rest change rarely enough to just omit.
  - Any key you omit entirely is left exactly as it was.
- Every number is a plain JSON number — no `£` signs, no commas
  (`1234.56`, not `"£1,234.56"`).
- Every month is `"YYYY-MM"` (e.g. `"2026-09"`). Every date is
  `"YYYY-MM-DD"` (e.g. `"2026-09-03"`).
- The **latest** month present in `spend.months` after merging is treated
  as "the current month" throughout the app (drives the 6-month rolling
  average window, the forecast target month, etc.), so just include the
  new month you want to add — no need to reorder or resend past ones.

## Top-level keys

```json
{
  "household": { ... },
  "principles": [ ... ],
  "netWorth": { ... },
  "moneyApproaches": [ ... ],
  "spend": { ... },
  "contrib": { ... },
  "savingsGoals": [ ... ],
  "nextMonthConfig": { ... },
  "story": { ... },
  "actions": [ ... ],
  "meta": { ... }
}
```

### `household`
```json
{ "contributorAName": "Tom", "contributorBName": "Hannah" }
```
Rarely changes. Used as display labels throughout the app.

### `principles`
```json
[
  { "label": "Monthly Budgetary Spend", "ratioA": 5, "ratioB": 4, "basis": "Based on relative days worked" },
  { "label": "Mortgage Contribution", "ratioA": 1, "ratioB": 1, "basis": "Split evenly" },
  { "label": "Savings Contribution", "ratioA": 1, "ratioB": 1, "basis": "Split evenly" }
]
```
**The three `label` values above must be spelled exactly like this** —
Widget 07's forecast looks each one up by exact string match to decide
the split ratio for the Ongoing Monthly Budget, Mortgage, and Savings
Target lines. If a label doesn't match, that line silently falls back to
a 1:1 split instead of erroring, so a typo here is easy to miss — double
check if next month's forecast splits look off.

### `netWorth`
```json
{
  "asOf": "2026-09-24",
  "assets": [
    { "label": "Santander 1/2/3 Account", "amount": 120.50 }
  ],
  "property": { "marketValue": 455000, "mortgageBalance": 195800 },
  "pensions": {
    "personA": { "name": "You", "pots": [ { "label": "Pension", "amount": 316000 } ] },
    "personB": { "name": "Hannah", "pots": [ { "label": "Pension", "amount": 0 } ] }
  }
}
```
Asset `label`s matter beyond display: **Widget 06's savings goals link to
an asset by matching its `label` exactly** (see `savingsGoals` below), so
keep account labels stable month to month rather than renaming them.

### `moneyApproaches`
Normally managed entirely through the app's UI (Widget 01's "Add"
button), not through the monthly JSON — but can be included if you want
to seed or bulk-edit it:
```json
[ { "text": "We'll each keep back £50/month for personal spending before the joint split", "addedDate": "2026-09-01" } ]
```
Including this key **replaces the whole list**, so only include it if
you mean to overwrite what's currently there.

### `spend`
**Merged, not replaced** — a monthly update only needs the new month:
```json
{
  "spend": {
    "months": ["2026-09"],
    "monthly": {
      "Groceries": { "2026-09": 812.40 },
      "Mortgage/Loan": { "2026-09": 1308.57 }
    },
    "transactions": {
      "Groceries": {
        "2026-09": [
          { "date": "2026-09-06", "desc": "CARD PAYMENT TO TESCO STORES", "amount": 12.89 }
        ]
      },
      "Mortgage/Loan": {
        "2026-09": [
          { "date": "2026-09-02", "desc": "DIRECT DEBIT PAYMENT TO NATWEST BANK", "amount": 1308.57 }
        ]
      }
    }
  }
}
```
Only mention the categories that actually had spend that month — any
category you don't include is left exactly as it was. If you need to
correct a past month (e.g. a miscategorised transaction from July),
include that month's key again under the relevant category — it
overwrites just that category/month combination, nothing else.

The full shape, for reference (this is what **Copy Current Data as
JSON** will show you, and what a from-scratch `spend` object looks
like):
```json
{
  "months": ["2026-01", "2026-02", "...", "2026-09"],
  "categories": [
    "Mortgage/Loan", "Car Finance", "Council Tax", "Utilities",
    "TV/Subscriptions", "Insurance", "Groceries", "Fuel/Transport",
    "Dining Out/Takeaway", "Entertainment & Family Activities",
    "Kids' Activities", "Household Maintenance & Contractors",
    "Retail/Shopping", "Travel/Trips", "Cash Withdrawals", "Bank Fees",
    "Personal Transfer – Discretionary"
  ],
  "excludeFromAverage": ["2026-12"],
  "monthly": {
    "Groceries": { "2026-01": 725.44, "2026-02": 945.99 }
  },
  "transactions": {
    "Groceries": {
      "2026-01": [
        { "date": "2026-01-06", "desc": "CARD PAYMENT TO TESCO STORES", "amount": 12.89 }
      ]
    }
  }
}
```
**The 17 category names above are fixed** — they're hardcoded into the
app's `SPEND_GROUPS` (the Mortgage / Ongoing Monthly / One-Offs / Needs
Further Analysis grouping in Widget 04). A category name that doesn't
match one of these exactly won't crash anything, but it also **won't
appear anywhere in Widget 04 or feed into Widget 07's budget forecast** —
it'll just be silently invisible. If you introduce a genuinely new
category, it needs to be added to `SPEND_GROUPS` in `index.html` (a code
change, not a data change) — ask for that separately rather than
inventing a new category name in the JSON.

`excludeFromAverage` is a list of months (whole months, not per-category)
to leave out of the average shown in Widget 04 and fed into Widget 07's
forecast — the month still displays with its real figures, it's just not
counted when averaging (useful for a genuinely unusual month, e.g.
Christmas). Normally toggled via the "excl." checkbox under each month's
column header in the app itself, which saves to the cloud immediately; if
included in a pasted update, it's a **full replace** (like
`contrib.excludeMonths`), not merged — send the complete current list.

For each category, `monthly[category][month]` should equal the sum of
`transactions[category][month][].amount` for that same month — the
`monthly` figure is what every calculation actually uses; `transactions`
is only used to populate the click-to-drill-down modal. If they don't
match, the totals shown won't match what the modal shows when you click
into them.

### `contrib`
**Merged, not replaced**, the same way as `spend` — a monthly update only
needs the new month:
```json
{
  "contrib": {
    "months": ["2026-09"],
    "rows": {
      "Tom — Regular": {
        "monthly": { "2026-09": 3198 },
        "transactions": { "2026-09": [ { "date": "2026-08-31", "amount": 3198, "desc": "..." } ] }
      },
      "Hannah — Regular": { "monthly": { "2026-09": 2480 }, "transactions": { "2026-09": [] } }
    }
  }
}
```
Only include rows that actually had activity that month — rows you
don't mention (and past months within a row you don't mention) are left
untouched. `excludeMonths`, if included, is a small full-replace list
(not merged) — just resend the complete current exclude list if it
needs to change.

Unlike `spend.categories`, **row names here are not fixed** — Widget 05
just renders whatever keys exist in `rows`, in the order they appear. The
five you'll see in **Copy Current Data as JSON** (`Tom — Regular`,
`Hannah — Regular`, `Top Ups — Tom`, `Top Ups — Hannah`, `Savings
Drawdowns`) are just the convention used so far; keep using them for
consistency unless you deliberately want to restructure this widget.

### `savingsGoals`
Each goal is either **time-bound** (required monthly is back-calculated
from a target date, so it recalculates — and can swing — every time the
balance or the date's distance changes) or **fixed** (a steady monthly
amount you set yourself, which stays constant regardless of balance or
time left). Set `planMode` to choose; omit it and a goal behaves exactly
as it always has (time-bound), so existing goals don't need editing.
```json
[
  {
    "label": "Everyday Saver 7427",
    "purpose": "Emergency slush fund",
    "targetAmount": 3800,
    "targetDate": "2027-02-27"
  },
  {
    "label": "Christmas Slush Fund",
    "purpose": "Fixed monthly top-up",
    "planMode": "fixed",
    "targetAmount": 1800,
    "fixedMonthly": 150
  },
  {
    "label": "Monzo General Investment Account",
    "purpose": "General investment — no fixed target, tracked for growth",
    "targetAmount": null,
    "targetDate": null
  }
]
```
- **Time-bound** (`planMode` omitted, or `"timeBound"`): needs `targetAmount`
  and `targetDate`. Required monthly = (target − current balance) ÷ months
  remaining to the target date.
- **Fixed** (`planMode: "fixed"`): needs `targetAmount` and `fixedMonthly`.
  The monthly figure shown and fed into Widget 07 is just `fixedMonthly`,
  unchanged by balance or time — the app instead shows a rough projection
  ("~N months to go" = gap ÷ `fixedMonthly`, rounded up) as information
  only, not something driving the required amount.
- **No target** (`targetAmount: null`): tracked for growth only, excluded
  from the monthly savings total, same as before — `planMode` is ignored.

`label` must exactly match an asset `label` in `netWorth.assets` — that's
how the current balance gets pulled in.

### `nextMonthConfig`
```json
{ "additionalItems": [], "evenSplitOverrides": [] }
```
For one-off amounts that should appear in Widget 07's forecast alongside
the regular budget/mortgage/savings lines:
```json
{ "additionalItems": [ { "label": "School shoes — both kids", "amount": 90, "ratioA": 1, "ratioB": 1 } ] }
```
`ratioA`/`ratioB` default to `1`/`1` if omitted. Usually left empty most
months.

`evenSplitOverrides` is a list of row labels (`"Ongoing Monthly Budget"`,
`"Mortgage"`, `"Savings Target"`, or any `additionalItems` label) whose
split should be forced to 50:50 in Widget 07, regardless of whatever
ratio that row would otherwise use (the 5:4 "Monthly Budgetary Spend"
principle, a principle-based 1:1, or an item's own `ratioA`/`ratioB`).
Normally toggled via the "50:50" checkbox on each row in the app itself,
which saves to the cloud immediately; if included in a pasted update,
it's a **full replace**, not merged — send the complete current list.

### `story`
```json
{
  "month": "2026-09",
  "narrative": [
    "First paragraph of the write-up.",
    "Second paragraph."
  ]
}
```
Each array entry becomes one `<p>` paragraph in Widget 03.

### `actions`
Including this key **replaces the whole list**, same as every other key
— it does not append. If you want to add new rolling actions without
losing old ones, copy the current list first (Widget 09 → **Copy Current
Data as JSON**) and append the new item(s) to it before pasting back.
```json
[
  { "text": "Check whether the emergency fund deadline should move.", "raisedMonth": "2026-09", "done": false },
  { "text": "Resolved item, kept for the record.", "raisedMonth": "2026-08", "done": true }
]
```

### `meta`
```json
{ "currentAsOfDay": 24 }
```
The day-of-month the *current* (last) month in `spend.months` is partial
through — drives the "to the 24th" wording in Widget 04's header. Set
this to whatever day you pulled the bank statement data up to; if the
month is fully closed, use the month's last day number.

## A safe monthly workflow

1. Hand your new month's bank statement to whatever process builds the
   update (e.g. a Claude conversation), along with this document, and
   ask for a JSON object containing just the new month's `spend` and
   `contrib` data, plus a refreshed `netWorth`, `story`, `actions`, and
   `meta` (those five are the only keys that typically change month to
   month). You do **not** need to extract or resend the existing
   history — `spend` and `contrib` merge in automatically.
2. Paste the result into Widget 09, click **Apply Locally**, and eyeball
   the numbers before trusting them — the app recalculates everything
   live, so a wrong figure will usually stand out.
3. Click **Save to Cloud** once it looks right.
4. If you ever want to sanity-check exactly what's currently stored
   (e.g. to hand to a different tool, or just to look something up),
   **Copy Current Data as JSON** in Widget 09 gives you the full current
   state, history included.
